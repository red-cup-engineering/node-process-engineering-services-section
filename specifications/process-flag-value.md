# Once-only process flag value

Source owner: NodeProcess `./config`. Receiving need: process boundaries that read their own once-only flags from the same argv `processDataRootConfig` already reads, and until now carried a copied reader because the resolver's was private. This is the resolver's existing flag rule made public, not a second one.

## Requirements

`processFlagValue(args, flag, label)` reads one flag from an argument list of strings. It accepts the spaced form `flag value` and the joined form `flag=value`, the same grammar `processArgumentsWithoutConfigFlags` strips. The value is trimmed. The result is a frozen `{ found, value? }`; `value` is present exactly when `found` is true, and an absent flag is `{ found: false }`, never a refusal.

A second occurrence, in either form or mixed, MUST throw `Error` with the message `${label}: ${flag} must be supplied once`. An empty or blank value MUST throw `Error` with the message `${label}: ${flag} requires a non-empty value`; in the spaced form so does a missing next argument or a next argument that, once trimmed, starts with `--`. A joined value may start with `--`. The argument consumed as a spaced value is not itself read as a flag. `label` names the calling process boundary in both messages and is supplied by the caller.

The function reads only `args`. It does not read `process.argv`, the environment, a config file or cwd, performs no filesystem access, and neither parses nor validates the value beyond trimming. Comma lists, path checks, defaults and environment fallbacks remain the caller's.

## Design and compatibility

Export the resolver's existing private reader under the package's `process*` naming, with its body unchanged, and have `processDataRootConfig` and its config-path selection call that same export with their existing `process data root` and `process config` labels. The resolver's duplicate/empty-flag refusal required by the [process data-root requirements](requirements.md) is therefore this function's, with unchanged messages. `trimmed` stays private.

The public API is additive through the existing `./config` subpath; no export-map entry, dependency or generated artifact is added. Version and dev runner selection belong to the existing coordinated release producer and are not changed by this source proposal. This repository carries no test tree, so no test file is added with it. No receiving record accompanies this proposal; independent receiving, publication and consumer uptake remain separate.
