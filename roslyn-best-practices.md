# Roslyn Incremental Generator — Best Practices

This document records externally-sourced Roslyn incremental-generator best practices (`IIncrementalGenerator` pipeline caching, equatable models, diagnostics-branch separation, `CancellationToken` forwarding).

The Roslyn-pattern sections below illustrate each external best-practice with concrete C# helper patterns (`DiagnosticInfo`, `GeneratorHelpers`, model structs). Project-specific generator inventories and local codegen conventions belong in the adopting repository's own docs.

---

## 2. No `ISymbol` or Roslyn reference type may cross a pipeline stage boundary

### Why Roslyn caches incrementally

The Roslyn incremental pipeline compares the **output of each stage** between
invocations. If the output is the same as last time, downstream stages are skipped
entirely. This is what makes incremental generators fast in the IDE.

For caching to work, every stage output must implement **value equality**.
`ISymbol` and `SyntaxNode` are reference types with reference equality — two
compilation snapshots produce different object instances even when code has not
changed, so Roslyn can never skip any stage that holds them.

### The stage boundary is the transform lambda, not `.Select()`

The critical insight: `ForAttributeWithMetadataName` has three parameters —
predicate, semantic filter, and **transform**. The transform's return value becomes
the *cached intermediate* for that stage. Returning an `ISymbol` there and then
consuming it in a chained `.Select()` still stores the `ISymbol` between the two
stages.

```csharp
// ✅ Correct — extraction runs inside the transform; the stage intermediate is an equatable
//             struct, so Roslyn can skip re-extraction on every keystroke.
var pipeline = context.SyntaxProvider
    .ForAttributeWithMetadataName(
        ATTR_FQN,
        static (node, _) => node is ClassDeclarationSyntax,
        static (ctx, _) => _ExtractModel((INamedTypeSymbol)ctx.TargetSymbol));
        // _ExtractModel returns a readonly struct with only strings/enums/ImmutableArrays

context.RegisterSourceOutput(pipeline, (spc, model) =>
{
    spc.AddSource($"{model.HintName}.g.cs", _GenerateSource(model));
});

// ❌ Wrong — INamedTypeSymbol is the stage-1 intermediate.
//    Roslyn uses EqualityComparer<T>.Default to compare stage outputs; INamedTypeSymbol
//    does not implement IEquatable<T>, so Default falls back to object.Equals() (reference
//    equality). Two compilation snapshots of the same unmodified type produce different
//    ISymbol instances → stage-1 cache always misses → _ExtractModel re-runs on every
//    keystroke, even when nothing changed.
//    Note: RegisterSourceOutput is still properly cached (it compares the ExtractionResult
//    struct by value), so code generation does not re-emit — but the extraction cost IS
//    paid continuously.
var pipeline = context.SyntaxProvider
    .ForAttributeWithMetadataName(
        ATTR_FQN,
        predicate,
        static (ctx, _) => (INamedTypeSymbol)ctx.TargetSymbol)  // ← ISymbol crosses stage boundary
    .Select(static (sym, _) => _ExtractModel(sym));
```

### `Location` and other Roslyn reference types are also forbidden in output models

`Location`, `SyntaxNode`, and `ITypeSymbol` are reference types and must not appear
in the structs that flow through the pipeline, even though `Location` implements
`Equals()`. `Location` holds a reference to a `SyntaxTree`, which means every
re-parse produces a new `Location` object that compares unequal by identity in some
equality paths, and it forces unnecessary retention of the syntax tree in memory.

**Pattern for diagnostic locations:** collect `(Model, Location)` tuples *during*
the extraction method (which runs inside the transform), emit diagnostics from them,
and strip the `Location` before returning the final pure data struct.

```csharp
// ✅ Correct — Location used during extraction, stripped from the output struct
private static ExtractionResult _ExtractModel(INamedTypeSymbol symbol)
{
    var memberInfos = new List<(MemberModel Model, Location Location)>();
    foreach (var m in symbol.GetMembers())
    {
        memberInfos.Add((new MemberModel(m.Name, ...), m.Locations[0]));
    }
    // validate and emit diagnostics using memberInfos[i].Location
    // return only MemberModel (no Location) in the output struct
    return new ExtractionResult(memberInfos.Select(x => x.Model).ToImmutableArray(), ...);
}

// ❌ Wrong — Location stored in the output struct that flows to RegisterSourceOutput
private readonly struct MemberModel
{
    public Location MethodLocation { get; }  // holds SyntaxTree reference → breaks caching
}
```

### Ensure data models implement structural equality

Roslyn uses `EqualityComparer<T>.Default` to compare stage outputs. For `readonly struct`
types this means field-by-field comparison. Ensure every field type is itself equatable:

- Plain value types (`string`, `int`, `bool`, enums) — ✅ fine by default
- `ImmutableArray<T>` where `T` is a plain struct — ✅ fine (element-wise comparison)
- Nested `readonly struct` with only equatable fields — ✅ fine
- Reference types, `List<T>`, mutable collections — ❌ must not appear in output models

For cases where default struct equality is insufficient (e.g., a model with an
`ImmutableArray<T>` that contains complex structs), register a custom comparer:

```csharp
var pipeline = context.SyntaxProvider
    .ForAttributeWithMetadataName(ATTR_FQN, predicate,
        static (ctx, _) => _ExtractModel((INamedTypeSymbol)ctx.TargetSymbol))
    .WithComparer(MyModelEqualityComparer.Instance);
```

### Prefer `ForAttributeWithMetadataName` over `CreateSyntaxProvider`

`ForAttributeWithMetadataName` filters at the attribute-metadata level before any
semantic analysis, eliminating up to **99 % of nodes** from evaluation compared to
`CreateSyntaxProvider` with a manual filter. Always prefer it when the trigger is an
attribute.

### `CreateSyntaxProvider` follows the same stage-boundary rule

Several generators in this codebase trigger on class *name* rather than an attribute
(`SelectorFactoryGenerator`, `FunctionCompositionGenerator`, `CombineReducersGenerator`,
`ActionMatcherGenerator`) and therefore use `CreateSyntaxProvider`. The same rule applies: the
second lambda (the semantic filter / transform) must not return an `ISymbol`.

The idiomatic solution is to extract only the **namespace string** and return it
directly. Use `""` as a sentinel for the global namespace and `null` for "class not
found / filtered out"; `Where(ns => ns != null)` then acts as the filter stage.
`_GenerateSource` uses `!string.IsNullOrEmpty(namespaceName)` so both `""` and `null`
are handled uniformly.

```csharp
// ✅ Correct — only a string (nullable) crosses the stage boundary
var provider = context.SyntaxProvider
    .CreateSyntaxProvider(
        static (node, _) => node is ClassDeclarationSyntax
            { Identifier: { ValueText: TARGET_CLASS_NAME } } cds
            && cds.Modifiers.Any(SyntaxKind.StaticKeyword),
        static (ctx, _) =>
        {
            var sym = (INamedTypeSymbol?)ctx.SemanticModel.GetDeclaredSymbol(ctx.Node);
            if (sym == null || !sym.IsStatic) return null;   // filtered out
            return sym.ContainingNamespace.IsGlobalNamespace
                ? string.Empty                                // "" = global namespace
                : sym.ContainingNamespace.ToDisplayString();  // "A.B.C"
        })
    .Where(static ns => ns != null);

// ❌ Wrong — INamedTypeSymbol returned as intermediate, defeating incremental cache
var provider = context.SyntaxProvider
    .CreateSyntaxProvider(
        predicate,
        static (ctx, _) => (INamedTypeSymbol?)ctx.SemanticModel.GetDeclaredSymbol(ctx.Node))
    .Where(static sym => sym != null)
    .Select(static (sym, _) => sym!.ContainingNamespace.ToDisplayString());
```

---

## 2b. Separate the diagnostics branch from the code-gen branch

`Diagnostic` objects contain a `Location`, which holds a `SyntaxTree` reference.
`SyntaxTree` is reparsed on every keystroke in the IDE, which means every new
`Diagnostic` has a freshly-allocated `Location` with a new `SyntaxTree` instance.
This reference type identity breaks structural equality: an `ExtractionResult` that
stores `ImmutableArray<Diagnostic>` can never compare equal to the previous invocation
(even when the user typed nothing semantically relevant), so **both** pipeline branches
re-run on every keystroke.

The fix has two parts:

### Part 1 — Serialize diagnostics to `DiagnosticInfo` in the extraction stage

Replace `ImmutableArray<Diagnostic>` in model structs with `ImmutableArray<DiagnosticInfo>`.
`DiagnosticInfo` (defined in `GeneratorHelpers.cs`) stores only primitive, value-equatable
fields — descriptor ID string, a `(string Path, int Line, int Col)?` location tuple, and
`ImmutableArray<string>` message args — and reconstructs the full `Diagnostic` only inside
`RegisterSourceOutput`.

```csharp
// ✅ Correct — extraction stage produces DiagnosticInfo, not Diagnostic
diagnostics.Add(DiagnosticInfo.From(
    DiagnosticDescriptors.ReducerMustBeStatic,
    methodSymbol,                // ISymbol — location serialised to (Path, Line, Col)?
    methodSymbol.Name));         // message arg

// For Location obtained from syntax (e.g. attribute application site):
diagnostics.Add(DiagnosticInfo.From(
    DiagnosticDescriptors.SliceMustBePartial,
    classDeclaration.Identifier.GetLocation(),   // Location — same serialisation
    classSymbol.Name));

// ❌ Wrong — Diagnostic holds a SyntaxTree reference; defeats incremental caching
diagnostics.Add(Diagnostic.Create(
    DiagnosticDescriptors.ReducerMustBeStatic,
    GeneratorHelpers.FirstLocation(methodSymbol),
    methodSymbol.Name));
```

`DiagnosticInfo.From` has two overloads (see `GeneratorHelpers.cs`):
- `From(descriptor, ISymbol symbol, params string[] args)` — serialises via `SerializableLocation(symbol)`
- `From(descriptor, Location? location, params string[] args)` — serialises a raw `Location`

### Part 2 — Split `RegisterSourceOutput` into two branches

With `DiagnosticInfo` in the model, the `ExtractionResult` is fully value-equatable.
Still use **two** `RegisterSourceOutput` calls to keep diagnostics and code-gen concerns
separate:

```csharp
// ✅ Correct — split pipeline; DiagnosticInfo is reconstructed only here
context.RegisterSourceOutput(pipeline,
    static (spc, result) =>
    {
        foreach (var d in result.Diagnostics)
            spc.ReportDiagnostic(d.ToDiagnostic());   // ← reconstruct here, not earlier
    });

context.RegisterSourceOutput(
    pipeline.Where(static r => r.Info.HasValue).Select(static (r, _) => r.Info!.Value),
    static (spc, info) =>
        spc.AddSource($"{_GetHintName(info)}.g.cs",
            SourceText.From(_GenerateSource(info), Encoding.UTF8)));

// ❌ Wrong — single branch AND raw Diagnostic in model
context.RegisterSourceOutput(pipeline, static (spc, result) =>
{
    foreach (var d in result.Diagnostics) spc.ReportDiagnostic(d);
    if (result.Info is { } info)
        spc.AddSource($"{_GetHintName(info)}.g.cs", SourceText.From(_GenerateSource(info), Encoding.UTF8));
});
```

### `ExtractionResult` wrappers must implement `IEquatable<T>`

With `ImmutableArray<DiagnosticInfo>` in the struct, true element-wise equality is now
possible. Use `GeneratorHelpers.ArraysEqual` — it compares element-by-element without
LINQ allocation:

```csharp
// ✅ Correct — ExtractionResult with DiagnosticInfo and full structural equality
private readonly struct ExtractionResult : IEquatable<ExtractionResult>
{
    public GenerationModel? Info { get; }
    public ImmutableArray<DiagnosticInfo> Diagnostics { get; }

    public bool Equals(ExtractionResult other)
    {
        return Info.HasValue == other.Info.HasValue
            && (!Info.HasValue || Info.GetValueOrDefault().Equals(other.Info.GetValueOrDefault()))
            && GeneratorHelpers.ArraysEqual(Diagnostics, other.Diagnostics);
    }

    public override bool Equals(object? obj) => obj is ExtractionResult other && Equals(other);

    public override int GetHashCode()
    {
        unchecked
        {
            var hash = 17;
            hash = hash * 31 + (Info?.GetHashCode() ?? 0);
            hash = hash * 31 + Diagnostics.Length;    // Length, not IsEmpty ? 0 : 1
            return hash;
        }
    }
}
```

Use `Diagnostics.Length` (not `Diagnostics.IsEmpty ? 0 : 1`) in `GetHashCode` — two
results with different diagnostic counts now hash differently, reducing false cache hits.

Use `Info?.GetHashCode() ?? 0` and `Info.GetValueOrDefault().Equals(...)` instead of
`Info.Value.*` to avoid CS8629 nullable-value-type warnings on .NET Standard 2.0.

### Warning-severity diagnostics must not block code generation

When a diagnostic's `Severity` is `Warning` (not `Error`), generation should continue and the
warning should be reported alongside the valid model — not used as a reason to return a model-less
result. The pattern `if (diagnostics.Count > 0) return new ExtractionResult(diagnostics)` is
wrong when warnings are present: it blocks the code-gen branch while reporting the warning,
leaving the user with a yellow squiggle AND a hard compile error from the missing generated peer.

The `ExtractionResult` struct needs a third constructor (or a dual overload) that carries both
`Info` and `Diagnostics` simultaneously:

```csharp
// ❌ Wrong — warns on public method AND silently blocks FooEffects generation
if (diagnostics.Count > 0)
    return new ListenerEffectExtractionResult(diagnostics.ToImmutable());

// ✅ Correct — only error-severity aborts; warnings are collected and returned with the model
foreach (var d in diagnostics)
{
    if (d.Severity == DiagnosticSeverity.Error)
        return new ListenerEffectExtractionResult(diagnostics.ToImmutable());
}
return new ListenerEffectExtractionResult(info, diagnostics.ToImmutable()); // dual constructor
```

The dual constructor `ListenerEffectExtractionResult(Info, Diagnostics)` stores both fields.
The diagnostics branch reports all diagnostics; the code-gen branch still proceeds because
`Info.HasValue` is true.

---

## 2c. Guard `CreateSyntaxProvider` name-triggered generators with `.Collect()`

Name-triggered generators (`SelectorFactoryGenerator`, `FunctionCompositionGenerator`,
`CombineReducersGenerator`, `ActionMatcherGenerator`) use `CreateSyntaxProvider`. A `partial class`
can have **multiple syntax declarations** — each one fires the provider independently.
Without `.Collect()`, `AddSource` is called once per declaration with the same hint
name, which is a Roslyn error.

**Additionally**, when the target class can appear in different namespaces across multiple
assemblies, `namespaces[0]` only emits for the first namespace. Use `HashSet` deduplication
and emit one file per distinct namespace with a namespace-disambiguated hint name:

```csharp
// ✅ Correct — one file per distinct namespace; disambiguated hint names
context.RegisterSourceOutput(classProvider.Collect(),
    (spc, namespaces) =>
    {
        var seen = new HashSet<string?>(StringComparer.Ordinal);
        foreach (var ns in namespaces)
        {
            if (!seen.Add(ns)) continue;
            var hintSuffix = string.IsNullOrEmpty(ns)
                ? ""
                : $".{EncodeHintSegment(ns!)}"; // escapes namespace for hint names
            spc.AddSource($"Target{hintSuffix}.g.cs",
                SourceText.From(_GenerateSource(ns), Encoding.UTF8));
        }
    });

// ❌ Wrong — only emits for the first namespace; others silently dropped
context.RegisterSourceOutput(classProvider.Collect(), (spc, namespaces) =>
{
    if (namespaces.IsEmpty) return;
    spc.AddSource("Target.g.cs",
        SourceText.From(_GenerateSource(namespaces[0]), Encoding.UTF8));
});
```

**`static` lambda limitation:** `RegisterSourceOutput` callbacks that use `HashSet<string?>`
or `StringComparer` must NOT be marked `static` when those types are not already in scope,
and the files must have `using System;` and `using System.Collections.Generic;`. Calling an
unqualified static method of the generator class (`_GenerateSource(ns)`) from a non-static
lambda is valid — the non-static capture is the `HashSet` allocation, not a `this` reference.

`ForAttributeWithMetadataName`-based generators are not affected: the framework
deduplicates by target symbol, not by syntax node, so there is at most one emission
per attributed type even when the type has multiple partial declarations.

---

## 3. Avoid LINQ lambda allocations in the extraction hot path

### What "hot path" means

`.Select()` (and `.Where()`) run on **every keystroke** in the IDE, for every
affected source file. A LINQ expression like `.First(ad => ...)` creates a new
delegate object on every call, even when the C# compiler cannot cache the closure
because it captures external state.

### Which LINQ operations allocate

| Pattern | Allocates | Preferred replacement |
|---------|-----------|----------------------|
| `.First(predicate)` / `.FirstOrDefault(predicate)` | closure delegate | `foreach` + `break` |
| `symbol.Locations.FirstOrDefault()` | LINQ dispatch path | `GeneratorHelpers.FirstLocation(symbol)` |
| `.Where(...).ToList()` / `.ToArray()` | delegate + collection | `foreach` + `ImmutableArray.Builder` |
| `.Select(...).ToImmutableArray()` | delegate + builder | `ImmutableArray.CreateBuilder` + `foreach` |
| `.Any(predicate)` | closure delegate | `foreach` + `bool` flag + `break` |
| `.OfType<T>().Where(...).ToDictionary(...)` | multiple delegates + dict | `foreach` + `is T` + manual dict |
| `Enumerable.Range(n, m).Select(i => ...)` | delegate | `for` loop with `StringBuilder` |
| `Parameters.Any()` (on `ImmutableArray<T>`) | delegate | `Parameters.Length > 0` |
| `new List<T>()` for item accumulation | heap object | `ImmutableArray<T>.Builder` (`.CreateBuilder()`) |

### Pattern: attribute lookup without LINQ

```csharp
// ✅ Correct
AttributeData? sliceAttr = null;
foreach (var ad in classSymbol.GetAttributes())
{
    if (ad.AttributeClass?.ToDisplayString() == SliceAttributeFqn)
    {
        sliceAttr = ad;
        break;
    }
}

// ❌ Avoid — allocates a delegate on every keystroke
var sliceAttr = classSymbol.GetAttributes()
    .First(ad => ad.AttributeClass?.ToDisplayString() == SliceAttributeFqn);
```

### Exception: generation phase is fine

LINQ inside `_GenerateSource` (the method that builds the string) is acceptable.
It runs once per compilation, triggered only when Roslyn determines the model
actually changed — not on every keystroke.


---

## 4. Respect `CancellationToken` throughout the pipeline

### Microsoft's official position

The [Incremental Generators Design Document](https://github.com/dotnet/roslyn/blob/main/docs/features/incremental-generators.md)
states:

> "it is critically important that generators respect and respond to the passed-in cancellation
> tokens" — the author should "always forward the provided cancellation token to any Roslyn APIs
> that accept it" and "use `CancellationToken.ThrowIfCancellationRequested()` at regular intervals".
> — *Incremental Generators Design Document, Roslyn* (verbatim fragments verified 2026-06-04)

### Why this matters

When a user types while a generator is mid-execution, Roslyn cancels the current
generator run and starts a new one. A generator that ignores cancellation will block
the IDE until it finishes, causing visible latency.

### Where to forward the token

The `ForAttributeWithMetadataName` transform lambda receives the `CancellationToken`
as its second parameter. Pass it to any Roslyn API that accepts one:

```csharp
// ✅ Correct — CancellationToken forwarded to syntax access
var pipeline = context.SyntaxProvider
    .ForAttributeWithMetadataName(
        ATTR_FQN,
        static (node, _) => node is ClassDeclarationSyntax,
        static (ctx, ct) => _ExtractModel((INamedTypeSymbol)ctx.TargetSymbol, ct));

private static ExtractionResult _ExtractModel(INamedTypeSymbol symbol, CancellationToken ct)
{
    foreach (var syntaxRef in symbol.DeclaringSyntaxReferences)
    {
        // Pass ct to GetSyntax() — triggers cancellation if Roslyn requests it.
        if (syntaxRef.GetSyntax(ct) is ClassDeclarationSyntax cds && ...)
            return true;
    }
    ...
}

// ❌ Wrong — GetSyntax() called without CancellationToken; IDE may stall during fast typing
foreach (var syntaxRef in symbol.DeclaringSyntaxReferences)
{
    if (syntaxRef.GetSyntax() is ClassDeclarationSyntax cds && ...)
```

---

## Reference reading

- [Roslyn Source Generator Cookbook](https://github.com/dotnet/roslyn/blob/main/docs/features/source-generators.cookbook.md) — official Roslyn repo doc.
- [Incremental Generators Design Document](https://github.com/dotnet/roslyn/blob/main/docs/features/incremental-generators.md) — explains the caching model and why equatable models matter.
- [Andrew Lock — Creating a source generator](https://andrewlock.net/series/creating-a-source-generator/) — practical walkthrough with incremental pipeline examples.
