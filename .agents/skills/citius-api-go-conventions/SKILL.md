---
name: citius-api-go-conventions
description: "Use before reviewing or updating citius-api-go, the generated Go protobuf, gRPC and gateway module published from api. Preserve public type identity, source-relative paths, runtime compatibility and release provenance."
---

# citius-api-go conventions

## Scope

This is a generated contract module, not a Go SDK or a crypto implementation.
Module: `github.com/agile-crypto/citius-api-go`; Go directive: `1.26`.
Sources and generator configuration belong to the separate `api` repository.
There are 41 tracked generated Go files plus `go.mod` and `go.sum`.
No handwritten Go, proto sources, tests, Makefile or destination CI is tracked here.

Snapshot: `05b60d9`, branch `feature/pkcs11-provider`.
Current generated headers record protoc-gen-go v1.36.12 and protoc-gen-go-grpc v1.6.2.
Those header versions are observations, not pins in api's remote-plugin template.

## Layout and dependencies

| Path | Owns | May depend on |
|---|---|---|
| `go.mod`, `go.sum` | Module identity, Go/runtime dependencies | Protovalidate descriptors, protobuf, gRPC, gateway, Google API types |
| `gen/go/types/` | Shared scopes, enums, templates, algorithm and provider property messages | stdlib, protobuf/well-known types, validation descriptors |
| `gen/go/messages/` | Operation-family messages and metadata | `types`, protobuf, validation descriptors |
| `gen/go/services/` | Service/discovery/provider messages, clients, server interfaces and gateway registration | `types`, `messages`, gRPC/gateway/Google annotations |
| `gen/go/api.pb.go` | Barrel descriptor with package name `api` | Other generated packages |
| `graphify-out/` | Local navigation graph, not a contract artifact | Nothing in the published module depends on it |

The barrel's actual import path is `github.com/agile-crypto/citius-api-go/gen/go`.
There is no `gen/go/api` directory, despite the proto go_package option's suffix.
Consumers normally import `gen/go/types`, `gen/go/messages` and `gen/go/services`.
The module never imports core, server, a provider implementation or an SDK.

Core root imports `gen/go/types`; server handlers import messages/services.
Provider bindings import the SAME public types/messages, not copies.
This dependency direction is foundational; do not add conversion or domain helpers here.
Go's generated `ctx`-first/error-last signatures are the wire API, not Boundary repositories.
No local depguard, forbidigo, event/audit pipeline or repository/KMS wrappers exist.

## Before you change code

1. Read `citius-plans/GOLDEN_RULES.md` from the workspace root.
2. Locate the source under `api/proto/` and the generators in `api/proto/buf.gen.yaml`.
3. Change the source or generator, never a `.pb.go`, `_grpc.pb.go` or `.pb.gw.go` by hand.
4. Review the public contract in the upstream api-conventions skill.
5. Trace imports and all consumers of changed types; do not rely only on this module compiling.
6. Keep the directory-specific Go paths and public protobuf namespace `caas.crypto.v1`.
7. Confirm presence/oneof/enum changes and the FILE breaking result upstream.
8. Inspect the regeneration PR's source SHA/ref and generated branch.
9. Compare the complete generated tree, module metadata and installed workflow, not one file.
10. Check whether consumer dependencies use a released tag or an unreleased replacement.

The upstream workflow replaces the complete destination `gen/` tree, reconstructs
go.mod, runs tidy/build and proposes a reviewed `generated/<source-ref>` PR.
Any extra hand-maintained module dependency can be overwritten by that assembly.
The generated-only publication is an explicit exception to R1.10's source-repo rule.
It does not permit manually generated business logic or graph artifacts in commits.

## Before you commit or approve regeneration

| Cwd / command | What it proves |
|---|---|
| api/proto: `buf lint` | Exact upstream publication lint gate |
| api/proto: `buf generate` | Exact generator command; run only in a writable disposable/source checkout |
| Assembled destination: `go mod tidy` then `go build ./...` | Exact upstream publication gate; tidy changes module metadata |
| citius-api-go: `GOWORK=off GOFLAGS=-mod=readonly go build ./...` | Confirmed non-mutating build; passed locally |
| citius-api-go: `GOWORK=off GOFLAGS=-mod=readonly go vet ./...` | Additional confirmed check; passed, not upstream CI |

For dependency inspection, `GOWORK=off GOFLAGS=-mod=readonly go list -f
'{{.ImportPath}} {{.Imports}}' ./...` confirmed four packages and no core/server imports.
There are no package unit tests, lint config, tracked hooks or `make ci` here.
Do not claim a generated build tests runtime validation or cryptographic behavior.
Review/test downstream core/server/SDKs with their own checks after a dependency update.
Generation, tidy, publication and destination tagging outcomes remain unconfirmed.

## Most important rules

1. **APIGO-1:** All executable code here is generated; fix api sources/config instead of output.
2. **APIGO-2:** Preserve module identity and real source-relative package/import paths.
3. **APIGO-3:** Keep this module a dependency leaf below domain/adapter/SDK implementations.
4. **APIGO-4:** Preserve descriptors, field numbers, enum values and presence; review FILE breaking upstream.
5. **APIGO-5:** Keep generated runtime/version assertions and API shape intact.
6. **APIGO-6:** Generated annotations do not execute validation; runtime consumers must call a validator.
7. **APIGO-7:** Review a complete source-SHA-linked regeneration, including tidy's dependency changes.
8. **APIGO-8:** Do not promise automatic tags until the release workflow is actually installed.
9. **R1.6:** Proto/domain conversion belongs in core, not these bindings.
10. **R1.10:** Generated-only publication is scoped; never stage graph artifacts or duplicate public source trees.
11. **R5.5:** Generated messages and String methods are not secret-redacted; do not log private material.
12. **R6.6:** Stage explicit paths, do not bypass hooks/amend, and push only when asked.

## References

- [Compact hard rules](./RULES.md)
- [Contracts, architecture, checks and evidence](./references/contracts.md)
- [Findings and verification limits](./references/findings.md)

