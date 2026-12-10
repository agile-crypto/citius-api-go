# citius-api-go contracts, architecture and checks

Snapshot: `05b60d9`. Tracked tree: 41 generated Go files and go.mod/go.sum.
Sources are the separate api repo; the contract is `caas.crypto.v1`.

## Public surfaces and dependency direction

| Surface | Owns / permitted dependencies | Evidence |
|---|---|---|
| Module | github.com/agile-crypto/citius-api-go; Go 1.26 | `citius-api-go/go.mod:1`; `citius-api-go/go.mod:3` |
| `gen/go/types` | Public scope/algorithm/template/provider types; validation descriptors and protobuf only, no domain implementation | `citius-api-go/gen/go/types/common.pb.go:9`; `api/proto/types/common.proto:7` |
| `gen/go/messages` | Requests/responses and OperationMetadata; imports types and protobuf runtime | `citius-api-go/gen/go/messages/metadata.pb.go:9`; `citius-api-go/gen/go/messages/metadata.pb.go:12` |
| `gen/go/services` | Seven generated service client/server interfaces, full-method constants, descriptors, gateway registration and local discovery/provider messages | `citius-api-go/gen/go/services/crypto_service_grpc.pb.go:25`; `api/proto/services/discovery_service.proto:84` |
| Barrel | File_api_proto and descriptor registration; package api lives at module `/gen/go` | `citius-api-go/gen/go/api.pb.go:9`; `citius-api-go/gen/go/api.pb.go:28` |
| Consumer: core root | imports gen/go/types, not local copies; depguard core-is-leaf allows it | `citius-core/types.go:6`; `citius-core/.golangci.yml:30` |
| Consumer: server | handlers import generated messages/services | `citius-server/internal/grpc/keymanagement/key_management_handler.go:7` |
| Consumer: provider bindings | imports the exact public types/messages | `citius-provider-go/gen/provider/key_management.pb.go:11` |

Confirmed `go list -f '{{.ImportPath}} {{.Imports}}' ./...` with GOWORK=off and
GOFLAGS=-mod=readonly: four packages, no core/server/provider/SDK implementation imports.
There is no domain/application/repository layer, local depguard or forbidigo rule.

Boundary mapping: this module supplies the public protobuf layer, while domain
wrappers/conversions and repository/KMS/request factories belong downstream.
Generated getters/version checks are accepted generated conventions, not candidates
for manual style changes. Generated gRPC code recommends Unimplemented server
embedding by value; do not transplant Boundary's historical Unsafe pattern here.
Evidence: `citius-server/Boundary-Patterns/Boundary (HashiCorp)/Overview design patterns.md:7`;
`citius-core/scope_specification.go:164`;
`citius-api-go/gen/go/services/crypto_service_grpc.pb.go:209`.

## Rule catalog

| ID | Rule | Evidence (path:line) | Enforced |
|---|---|---|---|
| APIGO-1 | Generated-only; fix source/config rather than hand-editing output | `citius-api-go/gen/go/api.pb.go:3`; `api/.github/workflows/publish-citius-api-go.yml:3` | review; generated marker |
| APIGO-2 | Preserve module and source-relative layout; no gen/go/api directory exists | `citius-api-go/go.mod:1`; `api/proto/buf.gen.yaml:6`; `citius-api-go/gen/go/api.pb.go:9` | upstream build/review |
| APIGO-3 | No imports up into domain/server/SDK/provider implementation layers | `citius-api-go/gen/go/api.pb.go:11`; `citius-api-go/gen/go/messages/metadata.pb.go:11`; `citius-plans/GOLDEN_RULES.md:16` | dependency review; no local depguard |
| APIGO-4 | Preserve wire/generated API identity and presence; review FILE compatibility upstream | `api/proto/buf.yaml:7`; `citius-api-go/gen/go/messages/key_management.pb.go:224`; `citius-api-go/gen/go/messages/metadata.pb.go:678` | explicit Buf breaking/review |
| APIGO-5 | Do not rename generated getters, methods or version assertions; keep gRPC compatibility contract | `citius-api-go/gen/go/api.pb.go:22`; `citius-api-go/gen/go/services/crypto_service_grpc.pb.go:22`; `citius-api-go/gen/go/services/crypto_service_grpc.pb.go:39` | build/review |
| APIGO-6 | Explicit runtime validation is downstream; generated descriptors alone do not check messages | `citius-core/template/loader.go:56`; `citius-core/template/loader.go:62`; `citius-server/internal/provider/software/reqvalidate.go:48` | consumer validation/tests |
| APIGO-7 | Review source SHA/ref and whole generated/dependency tree, not a single changed pb.go | `api/.github/workflows/publish-citius-api-go.yml:92`; `api/.github/workflows/publish-citius-api-go.yml:108`; `api/.github/workflows/publish-citius-api-go.yml:129` | upstream CI; review |
| APIGO-8 | Verify template installation and merged generated/v* release; generated/main is not a release tag | `api/.github/workflows/publish-citius-api-go.yml:96`; `api/scripts/templates/tag-citius-api-go-release.yml:14` | template CI if installed; review |
| R1.6 | Conversion/business semantics belong in core | `citius-plans/GOLDEN_RULES.md:21`; `citius-core/service/key_metadata.go:71` | review |
| R1.10 | Destination gen commits are the documented generated-only exception; graph artifacts stay excluded | `citius-plans/GOLDEN_RULES.md:25`; `api/.github/workflows/publish-citius-api-go.yml:124` | review |
| R5.5 | No secret message dumps; generated String methods are unredacted | `citius-plans/GOLDEN_RULES.md:70`; `api/proto/messages/key_management.proto:334`; `citius-api-go/gen/go/messages/metadata.pb.go:67` | review |
| R6.6 | Explicit staging/no amend/no bypass/requested push; no local make ci exists | `citius-plans/GOLDEN_RULES.md:81`; `api/.github/workflows/publish-citius-api-go.yml:104` | review |

## Runtime and security contracts

Current direct requirements: Protovalidate descriptors, gateway v2.30.0, Google
annotations, grpc v1.83.2 and protobuf v1.36.12; see `citius-api-go/go.mod:5`.
Headers record protoc-gen-go v1.36.12 and protoc-gen-go-grpc v1.6.2, with compiler
version unknown; the gRPC assertion requires runtime v1.64.0 or later.
Evidence: `citius-api-go/gen/go/api.pb.go:5`;
`citius-api-go/gen/go/services/crypto_service_grpc.pb.go:5`;
`citius-api-go/gen/go/services/crypto_service_grpc.pb.go:19`.

Metadata includes uint32 KeyVersion, typed ProviderOutput, ApiVersion, UserContext
and DigestHash. CryptoErrorCode describes a possible domain detail vocabulary;
generated stubs neither emit those details automatically nor authenticate context.
Unimplemented server methods return standard gRPC codes.Unimplemented; domain
errors/validation/policy/secret handling live in implementations.
Evidence: `citius-api-go/gen/go/messages/metadata.pb.go:635`;
`api/proto/types/common.proto:786`;
`citius-api-go/gen/go/services/crypto_service_grpc.pb.go:214`.

No crypto is implemented here, so no FIPS/constant-time/KAT claim follows from
generated bindings. Explicit public import/export messages contain secret material;
ordinary responses do not. Never treat generated String/protojson as redaction.

## Exact source publication

1. api main/v* push or dispatch; dry-run defaults true.
2. Checkout api; setup Buf; in api/proto run buf lint then buf generate.
3. Setup Go 1.26; require CITIUS_API_GO_DEPLOY_TOKEN for publication.
4. Dry-run assembles a /tmp module; publishing checks out destination with token.
5. Replace destination gen; copy api/gen/go to gen/go; install the upstream
   tag-generated-release.yml template; recreate minimal go.mod.
6. In assembled destination run go mod tidy and go build ./....
7. Open/update generated/SOURCE_REF PR with full SOURCE_SHA; main is never pushed directly.
8. Once installed, release template tags a merged generated/v* PR's merge commit,
   validates the tag format and refuses to move an existing tag to a different SHA.

Evidence: `api/.github/workflows/publish-citius-api-go.yml:11`;
`api/.github/workflows/publish-citius-api-go.yml:37`;
`api/.github/workflows/publish-citius-api-go.yml:50`;
`api/.github/workflows/publish-citius-api-go.yml:60`;
`api/.github/workflows/publish-citius-api-go.yml:92`;
`api/.github/workflows/publish-citius-api-go.yml:104`;
`api/.github/workflows/publish-citius-api-go.yml:120`;
`api/scripts/templates/tag-citius-api-go-release.yml:31`.
The destination checkout currently lacks the tag workflow; do not describe its
future installation as current local enforcement.

## Checks and limitations

Confirmed non-mutating local commands from citius-api-go:
`GOWORK=off GOFLAGS=-mod=readonly go build ./...` and
`GOWORK=off GOFLAGS=-mod=readonly go vet ./...` both passed.
The same environment's go list confirmed package imports.
The upstream gate is tidy/build, not vet/tests; zero _test.go files are tracked.
There is no local Makefile, linter, hooks suite or PR build workflow.
Neither upstream publication runs breaking tests or a Go drift/provenance checker.
Generation, tidy and publication outcomes remain unconfirmed.

## Version evidence

Local checkout tags list only v0.1.0. Read-only remote `git ls-remote --tags`
confirmed destination v0.1.0, v0.2.0 and v0.3.0.
Core/server pin v0.3.0; Go SDK/provider-go still require v0.1.0, with provider-go
overriding its API dependency to a sibling checkout. A HEAD SHA is not a release tag.
Evidence: `citius-core/go.mod:8`; `citius-server/go.mod:8`;
`citius-go-sdk/go.mod:6`; `citius-provider-go/go.mod:7`; `citius-provider-go/go.mod:23`.
The protobuf package stays caas.crypto.v1 and artifact api_version is separate.
Remote tag existence does not prove identical generation from the current api branch.