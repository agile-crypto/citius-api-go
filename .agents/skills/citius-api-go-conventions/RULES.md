# citius-api-go hard rules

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