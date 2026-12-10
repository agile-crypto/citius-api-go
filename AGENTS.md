# citius-api-go

## About this repo

<!-- Owned by people. Agents propose changes by pull request (factory-knowledge skill). -->

- **Purpose:** Generated Go code (protobuf messages, gRPC clients and servers, grpc-gateway REST handlers) for the public Citius API `caas.crypto.v1`, published from agile-crypto/api. Go repos import module `github.com/agile-crypto/citius-api-go` instead of compiling the protos themselves.
- **Layout:**
  - `gen/go/types/` - scopes, templates, algorithm, operation and provider property messages.
  - `gen/go/messages/` - request and response messages per operation family.
  - `gen/go/services/` - service messages, gRPC code (`*_grpc.pb.go`) and REST gateway handlers (`*.pb.gw.go`).
  - `gen/go/api.pb.go` - barrel descriptor, package `api`.
  - `.github/workflows/tag-generated-release.yml` - tags a release when a `generated/v*` PR is merged.
  - `go.mod`, `go.sum` - module identity and runtime deps (protobuf, gRPC, grpc-gateway, protovalidate).
- **Build and test:** No Makefile, no tests and no build CI in this repo. The build gate runs in api: `api/.github/workflows/publish-citius-api-go.yml` runs `buf lint` and `buf generate` in `api/proto/`, assembles this module, runs `go mod tidy` and `go build ./...`, and opens a PR here. Local, non-mutating check: `GOWORK=off GOFLAGS=-mod=readonly go build ./...` and `... go vet ./...` (both pass at this commit). Pure Go: no cgo or OpenSSL. Regenerating needs the Buf CLI, in an api checkout.
- **Uses / used by:** Uses no agile-crypto repo. Generated from api. Used by citius-provider-go, citius-core, citius-server and citius-go-sdk.
- **Pitfalls:** (hard rules: see the conventions skill's rules below)
  - Never edit `gen/`: every file is generated ("DO NOT EDIT", `gen/go/services/crypto_service.pb.go:3`). Change `api/proto/` and let the api workflow open a regeneration PR. That workflow deletes `gen/` and rewrites `go.mod` (`api/.github/workflows/publish-citius-api-go.yml:92`, `:98`), so hand edits are lost.
  - The barrel's import path is `github.com/agile-crypto/citius-api-go/gen/go` (package `api`, `gen/go/api.pb.go:9`), not the `.../gen/go/api` named by `api/proto/api.proto:7`. Most consumers import `gen/go/types`, `gen/go/messages` and `gen/go/services`.
  - Tags are created automatically only when a branch named `generated/v*` is merged (`.github/workflows/tag-generated-release.yml:15`). Pushes to api `main` produce `generated/main` PRs, which are not tagged.
  - Consumers pin different versions: citius-core and citius-server `v0.3.0` (`citius-core/go.mod:8`), citius-go-sdk a `v0.3.1` pseudo-version, citius-provider-go `v0.1.0`. A successful build here does not test them; check each consumer after an update.
- **Ask the graph:** The graph is large (4793 nodes, all generated code); prefer `explain` on a symbol over broad queries.
  - `graphify explain "ScopeSpecification"` (lists the requests that embed it, e.g. `CreateKeyRequest`, `EvaluatePolicyRequest`)
  - `graphify explain "RegisterCryptoServiceHandlerServer()"` (REST gateway wiring for `CryptoService`)
  - `graphify query "KeyManagementServiceServer interface and gateway handler registration" --budget 1500`

<!-- factory-console:skills -->
## Project knowledge

- Design goals of Citius-Agent-Project: [citius-plans/DESIGN_GOALS.md](https://github.com/agile-crypto/citius-plans/blob/HEAD/DESIGN_GOALS.md). Read them before you plan, spec or review a change.
- This repo in Citius-Agent-Project: Go messages and gRPC stubs generated from api. Never edited by hand.. Uses `api`. Used by `citius-core`, `citius-go-sdk`, `citius-provider-go`, `citius-server`.
- People own the "About this repo" section of this file, outside these markers: purpose, layout, build and test, pitfalls.
- Find your way with the code graph before grepping: `graphify update .`, then `graphify query "..."` (`code-graph` skill). `graphify-out/` is local: never commit it.
- Learned something that will still be true next month? Propose it by a small docs-only pull request: facts about this repo go in "About this repo" (outside these markers, which the console rewrites), goals and decisions in the design goals file. Agent memory holds only short working notes.

## Skills

People and agents working here use these skills, kept in `.agents/skills/`. The factory console
installs and updates them from the project's catalog by pull request; change them there, not in this repo.

- `agilecrypto-contracts`: Use before planning, changing or reviewing a Citius interface that crosses repositories: public, provider or storage protobufs, generated bindings, SDK and C consumers, gRPC error mapping and golden rules R1–R6.
- `citius-api-go-conventions`: Use before reviewing or updating citius-api-go, the generated Go protobuf, gRPC and gateway module published from api. Preserve public type identity, source-relative paths, runtime compatibility and release provenance.
- `citius-proto-sync`: Synchronize Citius protobuf contracts, generated Go/Python binding releases and consumers after a public API, provider or storage proto change. Use to review generation, publishing order, import paths, compatibility and source/output drift.
- `code-graph`: Use before grepping or reading many files in a repo: build or refresh the repo's graphify knowledge graph and ask it where something is defined, who calls it, what a change affects and how a flow runs; then read only what it points to.
- `factory-knowledge`: Use at the start of every card and whenever you are unsure what a project wants: where the project's design goals, each repo's facts and rules, the card's own history and your notes live, which one wins, and how to change what agents know (by pull request, never by memory).

## Rules

Hard rules for this repo. Each skill's `references/` folder holds the evidence and the exceptions.

### citius-api-go hard rules

Evidence and observed checks are in `.agents/skills/citius-api-go-conventions/references/contracts.md` and `findings.md` under the same references directory.

| ID | Rule | Enforced |
|---|---|---|
| APIGO-1 | Never hand-edit `.pb.go`, `_grpc.pb.go` or `.pb.gw.go`. Change `api/proto/` or its generator and review upstream-generated output. Add no handwritten runtime logic here. | generated headers; review |
| APIGO-2 | Keep module `github.com/agile-crypto/citius-api-go`, the Go directive the upstream workflow writes, and real `gen/go/{types,messages,services}` import paths. Barrel package api is at `gen/go`, not a `gen/go/api` directory. | upstream CI build; review |
| APIGO-3 | Bindings may import protobuf/gRPC/gateway/validation runtimes and generated siblings, never core/server/provider/SDK implementations. | build for cycles; dependency review, no depguard |
| APIGO-4 | Preserve public descriptor identity, field/enum numbers and optional/oneof presence. Require upstream FILE breaking review before approving changed contracts. | explicit upstream Buf breaking/review, not publication CI |
| APIGO-5 | Preserve generated methods, version assertions and gRPC forward-compatibility interfaces. Do not rename generated getters/initialisms or apply handwritten style fixes. | upstream CI build; review |
| APIGO-6 | Treat Buf annotations as metadata only. Require explicit runtime validation downstream; generated marshal/getters/stubs do not validate requests. | consumer validation/tests; review |
| APIGO-7 | Review entire regeneration and source SHA/ref, including go.mod/go.sum and workflow changes. Routine upstream assembly recreates go.mod and runs tidy/build. | upstream CI; provenance/dependency review |
| APIGO-8 | Source main/v* pushes or dispatch create generated/ref PRs. The installed `tag-generated-release.yml` tags only a merged generated/v* branch; do not infer tag success from branch names. | CI (destination release workflow); review |
| R1.6 | Keep proto/domain conversion in core, not this generated module. | review |
| R1.10 | Generated-only upstream publication must commit gen/; this is a source-repo-rule exception. Never stage graphify-out/ or copied source trees. | review |
| R5.5 | Never log key bytes/PINs/credentials or unredacted messages that contain them. Generated String/protojson do not mask secrets. | review |
| R6.6 | Stage explicit paths; no hook bypass or amend; push only when asked. Use actual upstream checks, not nonexistent local make ci. | review |

More rules: `.agents/skills/agilecrypto-contracts/RULES.md`.
<!-- /factory-console:skills -->
