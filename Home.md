# uipath-ai-skills Wiki

Documentation of code structure learnings and design friction observed in the `uipath-core` skill.

## Code Structure

- [Pipeline Architecture](Pipeline-Architecture) — The four-layer pipeline and how the layers chain
- [Generator Dispatch](Generator-Dispatch) — `_REGISTRY`, `_GenEntry`, `_auto_dispatch`
- [Container Generators](Container-Generators) — Leaf vs container, factory pattern, `_ALL_CHILD_KEYS`
- [Namespace Strategy](Namespace-Strategy) — Option B, `sd:` prefix collision, post-processing
- [Scope and IdRef](Scope-and-IdRef) — `ScopeGuid` vs `ScopeIdentifier`, `_IdRefCounter`
- [TextExpression and Boilerplate](TextExpression-and-Boilerplate) — VB.NET expression compilation requirements
- [Type System](Type-System) — `TYPE_MAP_BASE`, type inference, `_VAR_TYPE_LOOKUP`
- [Plugin Architecture](Plugin-Architecture) — Plugin API v1, runtime extension points
- [Compound Emission](Compound-Emission) — Generators that emit multi-element structures

## Asset Lineage and Testing

- [Asset Lineage](Asset-Lineage) — Studio export → stripped → f-strings → snapshots
- [Snapshot Testing](Snapshot-Testing) — What snapshot tests validate and what they don't

## Design Friction

- [Generators as Registry](Friction-Generators-as-Registry) — Attribute knowledge fused with assembly logic
- [xNull Verbosity](Friction-xNull-Verbosity) — Inherited Studio defensive serialization
- [No Version Awareness](Friction-Version-Awareness) — Hardwired to Studio 24.10
- [Structural Knowledge in F-Strings](Friction-Structural-Knowledge) — Child placement, wrapping rules, mandatory boilerplate

## External

- [External Registry and Validation Pipeline](External-Registry-and-Validation) — uips-fixtures catalog, `uipath pack` CI/CD validation
