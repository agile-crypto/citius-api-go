# citius-api-go contracts, architecture and checks

Evidence describes `main`. Tracked tree: generated Go under `gen/go/`, go.mod/go.sum and
the installed release workflow. Sources are the separate api repo; the contract is `caas.crypto.v1`.

## Public surfaces and dependency direction

| Surface | Owns / permitted dependencies | Evidence |
|---|---|---|
| Module | github.com/agile-crypto/citius-api-go; Go directive in go.mod | `citius-api-go/go.mod` |
| `gen/go/types` | Public scope/algorithm/template/provider types; validation descriptors and protobuf only, no domain implementation | `citius-api-go/gen/go/types/common.pb.go`; `api/proto/types/common.proto` |
| `gen/go/messages` | Requests/responses and OperationMetadata; imports types and protobuf runtime | `citius-api-go/gen/go/messages/metadata.pb.go` |
| `gen/go/services` | Seven generated service client/server interfaces, full-method constants, descriptors, gateway registration and local discovery/provider messages | `citius-api-go/gen/go/services/crypto_service_grpc.pb.go`; `api/proto/services/discovery_service.proto` (`ListTemplatesRequest`) |
| Barrel | File_api_proto and descriptor registration; package api lives at module `/gen/go` | `citius-api-go/gen/go/api.pb.go` (`File_api_proto`) |
| Consumer: core root | imports gen/go/types, not local copies; depguard core-is-leaf allows it | `citius-core/types.go`; `citius-core/.golangci.yml` (`depguard.rules.core-is-leaf`) |
| Consumer: server | handlers import generated messages/services | `citius-server/internal/grpc/keymanagement/key_management_handler.go` |
| Consumer: provider bindings | imports the exact public types/messages | `citius-provider-go/gen/provider/key_management.pb.go` |

`go list -f '{{.ImportPath}} {{.Imports}}' ./...` with GOWORK=off and
GOFLAGS=-mod=readonly shows the packages and no core/server/provider/SDK implementation imports.
There is no domain/application/repository layer, local depguard or forbidigo rule.

Boundary mapping: this module supplies the public protobuf layer, while domain
wrappers/conversions and repository/KMS/request factories belong downstream.
Generated getters/version checks are accepted generated conventions, not candidates
for manual style changes. Generated gRPC code recommends Unimplemented server
embedding by value; do not transplant Boundary's historical Unsafe pattern here.
Evidence: `citius-core/scope_specification.go` (`ScopeSpecificationFromProto`);
`citius-api-go/gen/go/services/crypto_service_grpc.pb.go` (`UnimplementedCryptoServiceServer`).

## Rule catalog

| ID | Rule | Evidence | Enforced |
|---|---|---|---|
| APIGO-1 | Generated-only; fix source/config rather than hand-editing output | `citius-api-go/gen/go/api.pb.go`; `api/.github/workflows/publish-citius-api-go.yml` (`name`) | review; generated marker |
| APIGO-2 | Preserve module and source-relative layout; no gen/go/api directory exists | `citius-api-go/go.mod`; `api/proto/buf.gen.yaml` (`plugins["buf.build/protocolbuffers/go"].opt`); `citius-api-go/gen/go/api.pb.go` | upstream build/review |
| APIGO-3 | No imports up into domain/server/SDK/provider implementation layers | `citius-api-go/gen/go/api.pb.go`; `citius-api-go/gen/go/messages/metadata.pb.go`; `citius-plans/GOLDEN_RULES.md` | dependency review; no local depguard |
| APIGO-4 | Preserve wire/generated API identity and presence; review FILE compatibility upstream | `api/proto/buf.yaml` (`breaking.use`); `citius-api-go/gen/go/messages/key_management.pb.go` (`CreateKeyRequest`); `citius-api-go/gen/go/messages/metadata.pb.go` (`OperationMetadata.DigestHash`) | explicit Buf breaking/review |
| APIGO-5 | Do not rename generated getters, methods or version assertions; keep gRPC compatibility contract | `citius-api-go/gen/go/api.pb.go`; `citius-api-go/gen/go/services/crypto_service_grpc.pb.go` | build/review |
| APIGO-6 | Explicit runtime validation is downstream; generated descriptors alone do not check messages | `citius-core/template/loader.go` (`LoadStandardCatalog`); `citius-server/internal/provider/software/reqvalidate.go` (`validateRequest`) | consumer validation/tests |
| APIGO-7 | Review source SHA/ref and whole generated/dependency tree, not a single changed pb.go | `api/.github/workflows/publish-citius-api-go.yml` (`publish.steps["Assemble citius-api-go module tree"].run`, `publish.steps["go mod tidy and build"].run`, `publish.steps["Open PR against citius-api-go"].run`) | upstream CI; review |
| APIGO-8 | Verify a merged generated/v* release; generated/main is not a release tag | `citius-api-go/.github/workflows/tag-generated-release.yml` (`jobs.tag.if`); `api/scripts/templates/tag-citius-api-go-release.yml` (`jobs.tag.if`) | destination release workflow; review |
| R1.6 | Conversion/business semantics belong in core | `citius-plans/GOLDEN_RULES.md`; `citius-core/service/key/key_metadata.go` (`Metadata.ToProto`) | review |
| R1.10 | Destination gen commits are the documented generated-only exception; graph artifacts stay excluded | `citius-plans/GOLDEN_RULES.md`; `api/.github/workflows/publish-citius-api-go.yml` (`publish.steps["Open PR against citius-api-go"].run`) | review |
| R5.5 | No secret message dumps; generated String methods are unredacted | `citius-plans/GOLDEN_RULES.md`; `api/proto/messages/key_management.proto` (`ExportKeyRequest`); `citius-api-go/gen/go/messages/metadata.pb.go` (`AeadOutput.String`) | review |
| R6.6 | Explicit staging/no amend/no bypass/requested push; no local make ci exists | `citius-plans/GOLDEN_RULES.md`; `api/.github/workflows/publish-citius-api-go.yml` (`jobs.publish.steps["go mod tidy and build"]`) | review |

## Runtime and security contracts

Direct requirements (Protovalidate descriptors, gateway, Google annotations, gRPC and
protobuf) and their versions are in `citius-api-go/go.mod`; routine publication re-resolves them with tidy.
Generated headers record the protoc-gen-go and protoc-gen-go-grpc versions, with compiler
version unknown; the `grpc.SupportPackageIsVersion` assertion sets the minimum gRPC runtime.
Evidence: `citius-api-go/gen/go/api.pb.go`;
`citius-api-go/gen/go/services/crypto_service_grpc.pb.go`.

Metadata includes uint32 KeyVersion, typed ProviderOutput, ApiVersion, UserContext
and DigestHash. CryptoErrorCode describes a possible domain detail vocabulary;
generated stubs neither emit those details automatically nor authenticate context.
Unimplemented server methods return standard gRPC codes.Unimplemented; domain
errors/validation/policy/secret handling live in implementations.
Evidence: `citius-api-go/gen/go/messages/metadata.pb.go` (`OperationMetadata`);
`api/proto/types/common.proto` (`CryptoErrorCode`);
`citius-api-go/gen/go/services/crypto_service_grpc.pb.go`.

No crypto is implemented here, so no FIPS/constant-time/KAT claim follows from
generated bindings. Explicit public import/export messages contain secret material;
ordinary responses do not. Never treat generated String/protojson as redaction.

## Exact source publication

1. api main/v* push or dispatch; dry-run defaults true.
2. Checkout api; setup Buf; in api/proto run buf lint then buf generate.
3. Setup Go at the workflow's pinned version; require CITIUS_API_GO_DEPLOY_TOKEN for publication.
4. Dry-run assembles a /tmp module; publishing checks out destination with token.
5. Replace destination gen; copy api/gen/go to gen/go; install the upstream
   tag-generated-release.yml template; recreate minimal go.mod.
6. In assembled destination run go mod tidy and go build ./....
7. Open/update generated/SOURCE_REF PR with full SOURCE_SHA; main is never pushed directly.
8. Once installed, release template tags a merged generated/v* PR's merge commit,
   validates the tag format and refuses to move an existing tag to a different SHA.

Evidence: `api/.github/workflows/publish-citius-api-go.yml` (`on.push`);
`api/.github/workflows/publish-citius-api-go.yml` (`jobs.publish.steps["buf lint"]`);
`api/.github/workflows/publish-citius-api-go.yml` (`jobs.publish.steps["Verify citius-api-go deploy token"]`);
`api/.github/workflows/publish-citius-api-go.yml` (`jobs.publish.steps["Assemble citius-api-go module tree (dry run only)"]`);
`api/.github/workflows/publish-citius-api-go.yml` (`publish.steps["Assemble citius-api-go module tree"].run`);
`api/.github/workflows/publish-citius-api-go.yml` (`jobs.publish.steps["go mod tidy and build"]`);
`api/.github/workflows/publish-citius-api-go.yml` (`publish.steps["Open PR against citius-api-go"].run`);
`api/scripts/templates/tag-citius-api-go-release.yml` (`tag.steps["Tag merged release"].run`).
The destination tracks the installed copy: `citius-api-go/.github/workflows/tag-generated-release.yml`.
It runs on a merged PR in the destination; it is not a PR verification check.

## Checks and limitations

`GOWORK=off GOFLAGS=-mod=readonly go build ./...` and
`GOWORK=off GOFLAGS=-mod=readonly go vet ./...` are the non-mutating local commands from citius-api-go.
The same environment's go list shows package imports.
The upstream gate is tidy/build, not vet/tests; no _test.go files are tracked.
There is no local Makefile, linter, hooks suite or PR build workflow.
Neither upstream publication runs breaking tests or a Go drift/provenance checker.
Generation, tidy and publication outcomes remain unconfirmed.

## Version evidence

List release tags with `git ls-remote --tags` on the destination; a local tag list can be stale.
Consumers do not all require the same api-go version, and provider-go may lag the
latest release. Read each consumer's `go.mod` rather than assuming one version.
A HEAD SHA is not a release tag.
Evidence: `citius-core/go.mod`; `citius-server/go.mod`;
`citius-go-sdk/go.mod`; `citius-provider-go/go.mod`.
The protobuf package stays caas.crypto.v1 and artifact api_version is separate.
Remote tag existence does not prove identical generation from the current api branch.