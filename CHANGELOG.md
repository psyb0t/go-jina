# Changelog

All notable changes per release. Versions follow [semver](https://semver.org).

## v0.11.0, 2026-12-30

- Added the Reader API operation `GET /read` (`readDedicatedEntrypoint`) to `jinareader`. New `Client` method `GetRead`, new `ClientWithResponses` method `GetReadWithResponse`, and the new type `GetReadParams` with the request builder and response parser for it.
- The `ClientInterface` and `ClientWithResponsesInterface` interfaces in `jinareader` gained `GetRead` and `GetReadWithResponse`. Custom implementations or mocks of these interfaces must add them.
- Removed the crawler option fields from `GetTargetUrlParams` and `PostTargetUrlParams`, for example `Base`, `Engine`, `Html`, `NoCache`, `Preset`, `Proxy`, `RespondWith` and `KeepLinkDataUrl`, together with their numbered helper types such as `GetTargetUrlParamsEngine1`. `NewGetTargetUrlRequest` no longer sends them. Code that sets these fields must stop.
- Removed `CrawlerOptionsHeaderOnly0x3c` and its numbered member types.
- Removed `Get200JSONResponseBody`, `Get200JSONResponseBody0` and `Get200JSONResponseBody1`. `GetResponse.JSON200` and `GetResponse.GetJSON200` now use an anonymous struct with `Code`, `Data` (`*FormattedPageDto0x30`), `Meta` and `Status`.
- The position-based names oapi-codegen gives anonymous and union types in `jinareader` shifted again. For example `FormattedPageDto0x44` is now `FormattedPageDto0x30`, `AbuseAlleviationError0x30` is now `AbuseAlleviationError0x39` and `AssertionFailureError0x36` is now `AssertionFailureError0x3f`. Their `From`, `Merge` and `As` helpers were renamed the same way. Code that names these generated types directly must update it.
- Added new generated types `PageSelection0x0f`, `OCRPreferences0x25`, `LocalStorageItem0x19`, `LocalStorageOrigin0x1a`, `FancyFile0x0e` and `JinaEmbeddingsAuthDTO0x0b`.
- Added the response field `ReadableMessage` (`*string`, JSON `readableMessage`) to several error types.
- Updated the doc comments for the `content` and `readability` response formats.
- `jinareader` generates from Reader spec version 1.0.15, up from 1.0.13. The `jina` package is unchanged.

## v0.10.1, 2026-12-29

- Added the optional field `KeepLinkDataUrl` (`*PseudoBooleanLoose0x0c`, query and JSON name `keepLinkDataUrl`) to `CrawlerOptions0x28`, `CrawlerOptionsHeaderOnly0x3c`, `GetParams`, `PostParams`, `PostReadParams`, `GetTargetUrlParams` and `PostTargetUrlParams`, and to the `Post`, `PostRead` and `PostTargetUrl` JSON, form data and multipart body types and their request body aliases. It keeps data-urls in links as they are instead of turning them into object-urls, for markdown output only.
- Added the header fields `XKeepLinkDataUrl` (`*string`, header `X-Keep-Link-Data-Url`) to `GetParams`, `PostParams`, `PostReadParams`, `GetTargetUrlParams` and `PostTargetUrlParams`. The matching `NewGetRequest` style builders now send the new query parameter and header.
- Added the constant `Enum0x10Webxtract` ("webxtract") to `jinareader`.
- Added the fields `Readability` and `Webxtract` (both `interface{}`) to `FormattedPageDto0x44`.
- `jinareader` generates from Reader spec version 1.0.13. The `jina` package is unchanged.

## v0.10.0, 2026-12-24

- Added the Reader API operation `GET /security` (`readerSecurityInfo`) to `jinareader`. It returns information for website owners about anonymous access to Reader and keeping a site safe.
- Added the `Client` method `GetSecurity` and the `ClientWithResponses` method `GetSecurityWithResponse`, plus the request builder `NewGetSecurityRequest`, the parser `ParseGetSecurityResponse` and the response type `GetSecurityResponse`.
- The `ClientInterface` and `ClientWithResponsesInterface` interfaces in `jinareader` gained `GetSecurity` and `GetSecurityWithResponse`. Custom implementations or mocks of these interfaces must add them.
- The `jina` package is unchanged.

## v0.9.0, 2026-12-23

- Added Reader API discovery and agent endpoints to `jinareader`: `/llms.txt`, `/llms-full.txt`, `/AGENTS.md`, `/agents.md`, `/SKILL.md`, `/skill.md`, `/mcp` with its `/mcp/` alias, and the `/.well-known/` documents for the agent card, agent JSON, agent skills index, AI catalog, API catalog, MCP JSON, MCP server card, OAuth authorization server and protected resource metadata, and OpenID configuration.
- Added `Client` methods for these operations, for example `GetLlmsTxt`, `HeadLlmsTxt`, `GetMcp`, `PostMcp`, `DeleteMcp`, `GetMcpSlash`, `PostMcpSlash`, `GetWellKnownAgentCardJson` and `GetWellKnownOpenidConfiguration`. Each has a matching `ClientWithResponses` method with the `WithResponse` suffix, plus request builders and `Parse...Response` functions.
- Added body and response types for the new operations, for example `PostMcpSlashJSONRequestBody` and `PostMcpSlashFormdataRequestBody`. The model file `reader/models.gen.go` grew accordingly.
- The `ClientInterface` and `ClientWithResponsesInterface` interfaces in `jinareader` gained all of these methods. Custom implementations or mocks of these interfaces must add them.
- The Reader spec now has both `/mcp` and `/mcp/`, which oapi-codegen would name identically and the package would not compile. The spec rewrite in `scripts/fix-reader-spec.jq` now gives a trailing-slash path that also exists without the slash its own operation IDs, such as `get_mcp_slash`. The `/mcp/` operations are generated as `GetMcpSlash`, `PostMcpSlash` and so on.
- `jinareader` generates from Reader spec version 1.0.5, and `jina` from spec version 2026.12.22.1811.

## v0.8.0, 2026-12-19

- Added the models `EmbeddingsV5RequestModelJinaEmbeddingsV51OmniNano` ("jina-embeddings-v5.1-omni-nano") and `EmbeddingsV5RequestModelJinaEmbeddingsV51OmniSmall` ("jina-embeddings-v5.1-omni-small") to `jina`. `EmbeddingRequest.ValueByDiscriminator` and `EmbeddingsV5RequestModel.Valid` accept both.
- Added the `JSON501` field and `GetJSON501` method to the `jinareader` response types `GetResponse`, `PostResponse`, `GetTargetUrlResponse`, `PostTargetUrlResponse` and `PostReadResponse`. The matching `Parse...Response` functions decode a 501 body into it.
- Added the error type `ServiceFeatureNotConfiguredError0x3a` to `jinareader`.
- Added the fields `LdJson`, `Pageshot`, `ResponseHeaders` and `Screenshot` to the formatted page type in `jinareader`.
- The position-based names oapi-codegen gives anonymous and union types in `jinareader` shifted by one slot. For example `FormattedPageDto0x43` is now `FormattedPageDto0x44`, `CrawlerOptionsHeaderOnly0x3b` is now `CrawlerOptionsHeaderOnly0x3c`, `ResourceNotFoundError0x45` is now `ResourceNotFoundError0x46`, `ServiceNodeResourceDrainError0x3a` is now `ServiceNodeResourceDrainError0x3b` and `OutputServerEventStream0x44` is now `OutputServerEventStream0x45`. Their numbered member aliases and `From`, `Merge` and `As` helpers were renamed the same way. Code that names these generated types directly must update it.

## v0.7.0, 2026-12-11

- Added the `POST /v1/decisions` operation to `jina`. New `Client` methods: `DecisionsV1DecisionsPost` and `DecisionsV1DecisionsPostWithBody`. New `ClientWithResponses` methods: `DecisionsV1DecisionsPostWithResponse` and `DecisionsV1DecisionsPostWithBodyWithResponse`.
- Added the request builders `NewDecisionsV1DecisionsPostRequest` and `NewDecisionsV1DecisionsPostRequestWithBody`, the parser `ParseDecisionsV1DecisionsPostResponse`, and the types `DecisionsV1DecisionsPostJSONRequestBody` and `DecisionsV1DecisionsPostResponse`.
- Added the decision models `DecisionRequest`, `DecisionResponse`, `DecisionUsage` and `DecisionRequestModel` (with the value `DecisionRequestModelJinaDecisionV1`), plus the question types `ChoiceQuestion`, `NoulQuestion` and `ScoreQuestion` and the answer types `ChoiceAnswer`, `NoulAnswer` and `ScoreAnswer`, with their union helper types.
- The `ClientInterface` and `ClientWithResponsesInterface` interfaces in `jina` gained the four matching decisions methods. Custom implementations or mocks of these interfaces must add them.
- `jina` generates from spec version 2026.12.11.0414. The `jinareader` package is unchanged.
- The module requires Go 1.26.12, up from 1.26.11, and the development image uses `golang:1.26.12-trixie`. The setup reference in the agent skill lists Go 1.26.12 as the minimum version. The bump resolves the govulncheck findings in the standard library, including GO-2026-7052 and GO-2026-7051 in `net/http`.

## v0.6.2, 2026-12-05

- Added the `JSON402` field (`*ErrorResponse`) and the `GetJSON402` method to the `jina` response types `CreateBatchJobV1BatchEmbeddingsPostResponse`, `CancelBatchJobV1BatchBatchIdDeleteResponse`, `GetBatchStatusV1BatchBatchIdGetResponse`, `DownloadBatchErrorsV1BatchBatchIdErrorsGetResponse`, `DownloadBatchOutputV1BatchBatchIdOutputGetResponse` and `ListBatchJobsV1BatchesGetResponse`.
- Added the same `JSON402` field and `GetJSON402` method to `ChatCompletionsV1ChatCompletionsPostResponse`, `EmbeddingsV1EmbeddingsPostResponse`, `ListModelsV1ModelsGetResponse`, `GetModelV1ModelsModelIdGetResponse` and `RerankV1RerankPostResponse`.
- The matching `Parse...Response` functions now decode a JSON body with HTTP status 402 into `JSON402`. Callers can read the 402 error body from these responses.
- `jina` generates from spec version 2026.12.02.0452. The `jinareader` package is unchanged.

## v0.6.1, 2026-11-20

- The module requires Go 1.26.11, up from 1.26.10, and the development image uses `golang:1.26.11-trixie`. Go 1.26.11 fixes GO-2026-6859 in `net/http`, which govulncheck reports for packages that make HTTP requests.
- The setup reference in the agent skill lists Go 1.26.11 as the minimum version.
- The generated `jina` and `jinareader` packages are unchanged. The exported API has no changes.

## v0.6.0, 2026-11-05

- Added the `POST /read` operation (`PostRead`, the read dedicated entrypoint) to `jinareader`.
- Added the `Client` methods `PostRead`, `PostReadWithBody` and `PostReadWithFormdataBody`, and the `ClientWithResponses` methods `PostReadWithResponse`, `PostReadWithBodyWithResponse` and `PostReadWithFormdataBodyWithResponse`.
- Added the request builders `NewPostReadRequest`, `NewPostReadRequestWithBody` and `NewPostReadRequestWithFormdataBody`, and the parser `ParsePostReadResponse`.
- Added the request body types `PostReadJSONBody`, `PostReadFormdataBody` and `PostReadMultipartBody`, the aliases `PostReadJSONRequestBody` and `PostReadFormdataRequestBody`, and the error response types `PostRead400JSONResponseBody` to `PostRead422JSONResponseBody`.
- The `ClientInterface` and `ClientWithResponsesInterface` interfaces in `jinareader` gained the matching `PostRead` methods. Custom implementations or mocks of these interfaces must add them.

## v0.5.0, 2026-11-03

- The Echo body types in `jinareader` changed from type aliases to defined types: `PostEchoJSONBody`, `PutEchoJSONBody`, `PatchEchoJSONBody`, their `MultipartBody` equivalents and the same types for `PostEchoRest`, `PutEchoRest` and `PatchEchoRest`. Each was `= interface{}` and is now `interface{}` as its own type.
- The matching `JSONRequestBody` and `MultipartRequestBody` types, such as `PostEchoJSONRequestBody` and `PatchEchoRestMultipartRequestBody`, are now defined types instead of aliases. The `FormdataBody` and `FormdataRequestBody` types are unchanged.
- The `PostEcho`, `PutEcho`, `PatchEcho`, `PostEchoRest`, `PutEchoRest` and `PatchEchoRest` methods, their `WithResponse` variants, the `NewXxxEchoRequest` builders and both client interfaces take these new types. Code that assigns an `interface{}` value directly still compiles. Code that relies on the types being identical to each other or to `interface{}` must convert.
- The Reader spec rewrite in `scripts/fix-reader-spec.jq` now also replaces a single-`$ref` `allOf` wrapper in `anyOf` members with the bare `$ref`, as it already did for `oneOf`. This keeps oapi-codegen from emitting per-member alias types that the gitleaks `generic-api-key` rule flags.
- `jinareader` generates from Jina Reader API spec version 0.5.0+6943abb, up from 0.5.0+9e23d86. The `jina` package and its spec version are unchanged.

## v0.4.3, 2026-10-30

- Added the `FinalUrl` field (`*string`, JSON `finalUrl`) to `FormattedPageDto0x43` in `jinareader`.
- The documented default of the `Base` field changed from 'initial' to 'final' in `CrawlerOptions0x28`, `CrawlerOptionsHeaderOnly0x3b` and the `Post` and `PostTargetUrl` JSON, form data and multipart body types. Only the doc comments changed, the Go types are the same.
- `jinareader` generates from Jina Reader API spec version 0.5.0+9e23d86.

## v0.4.2, 2026-10-28

- Updated Semgrep in the development image to 1.182.1 and refreshed its locked dependencies. certifi 2026.10.23 drops the emSign root CAs whose intermediate keys were compromised (GHSA-6q48-6c7w-9gw2).
- Dependabot no longer opens pull requests for `mcp` or the OpenTelemetry packages in `requirements-semgrep.txt`. Semgrep pins their versions itself, so bumping one of them on its own cannot install.
- Updated kin-openapi, which the code generator uses, from 0.142.0 to 0.149.0. The newer version fixes several panics on malformed specs reported in GitHub security advisories.
- The security scan merges its two gitleaks runs into one SARIF run. GitHub code scanning rejects a report with two runs from the same tool, so no scan results had been uploaded.

## v0.4.1, 2026-10-27

- The development image is based on Debian (`golang:1.26.10-trixie`) instead of Alpine. Alpine keeps only the latest build of each package, so the exact pins broke the image build whenever a package was updated. System packages now come from the snapshot.debian.org date the base image was built from, which keeps them fixed for a given base image digest. jq 1.8.2, shellcheck 0.11.0 and shfmt 3.13.1 keep their versions, and Semgrep runs in its own virtual environment.

## v0.4.0, 2026-10-24

- Added Reader API endpoints `GET /bot` and `GET /.well-known/http-message-signatures-directory` to `jinareader`: `Client.GetBot`, `Client.GetWellKnownHttpMessageSignaturesDirectory`, the `WithResponse` variants on `ClientWithResponses`, `NewGetBotRequest`, `NewGetWellKnownHttpMessageSignaturesDirectoryRequest`, `ParseGetBotResponse`, `ParseGetWellKnownHttpMessageSignaturesDirectoryResponse` and the response types `GetBotResponse` and `GetWellKnownHttpMessageSignaturesDirectoryResponse`.
- Added the `WebBotAuth` field to `GetParams`, `GetTargetUrlParams`, `PostParams`, `PostTargetUrlParams` and the `Post` and `PostTargetUrl` JSON, form data and multipart body types.
- `RobotsTxt` on those same params and body types changed from `*string` to a union type, for example `*PostJSONBody_RobotsTxt`. Code that sets `RobotsTxt` to a `*string` must change.
- `ClientInterface` and `ClientWithResponsesInterface` gained `GetBot`, `GetWellKnownHttpMessageSignaturesDirectory` and their `WithResponse` equivalents. Code that implements either interface, such as a mock, must add them.
- The position-based names oapi-codegen gives anonymous and union types in `jinareader` shifted again. Types such as `Cookie0x17`, `CrawlerOptions0x27` and `FormattedPageDto0x42` were renamed one slot up (for example `Cookie0x18`, `CrawlerOptions0x28`), and the numbered member aliases and `From`, `Merge` and `As` helpers on them were removed or renamed. Code that names these generated types directly must update it.
- The Reader spec rewrite in `scripts/fix-reader-spec.jq` now replaces a `oneOf` member that wraps a single `$ref` in `allOf` with the bare `$ref`. This stops oapi-codegen from emitting a per-member alias for each such property, such as `PostParamsWebBotAuth0`.
- `jinareader` generates from Jina Reader API spec version 0.5.0+2e3f8b4, up from 0.5.0+b2f8a45. The `jina` package and its spec version are unchanged.

## v0.3.0, 2026-10-22

- Added the Reader API's `/echo/{rest}` endpoint to `jinareader` for the `GET`, `POST`, `PUT`, `PATCH` and `DELETE` methods, and the matching `/echo` endpoint without the path parameter.
- Added client methods on `Client`: `GetEcho`, `PostEcho`, `PutEcho`, `PatchEcho`, `DeleteEcho`, `GetEchoRest`, `PostEchoRest`, `PutEchoRest`, `PatchEchoRest` and `DeleteEchoRest`, plus `WithBody` and `WithFormdataBody` variants for the `POST`, `PUT` and `PATCH` ones.
- Added the same methods with a `WithResponse` suffix on `ClientWithResponses`, for example `GetEchoRestWithResponse`, and the response types `GetEchoResponse`, `PostEchoResponse`, `PutEchoResponse`, `PatchEchoResponse`, `DeleteEchoResponse` and their `EchoRest` equivalents.
- Added request builders `NewGetEchoRequest`, `NewPostEchoRequest`, `NewPutEchoRestRequest` and the other `NewXxxEchoRequest` and `NewXxxEchoRestRequest` functions, and parsers such as `ParseGetEchoResponse` and `ParsePostEchoRestResponse`.
- Added request body types such as `PostEchoJSONBody`, `PostEchoFormdataBody`, `PostEchoMultipartBody` and `PostEchoRestJSONRequestBody`, with equivalents for `PUT` and `PATCH`.
- `ClientInterface` and `ClientWithResponsesInterface` gained the new methods. Code that implements either interface, such as a mock, must add them. Code that only calls `Client` or `ClientWithResponses` is unaffected.
- `jinareader` generates from Jina Reader API spec version 0.5.0+b2f8a45. The `jina` package and its spec version are unchanged.

## v0.2.2, 2026-10-21

- The module requires Go 1.26.10, up from 1.26.9, and the development image uses it. Go 1.26.10 fixes GO-2026-6809 in `crypto/x509`, which govulncheck reports for every package that makes HTTPS requests, so the v0.2.1 release pipeline failed its security scan and v0.2.1 was never published.
- Includes the v0.2.1 changes: the spec rewrite handles the Reader API's `/echo/{rest}` endpoint, and the issue-mirror pull is staggered.
- Generated from the same spec versions as v0.2.0.

## v0.2.1, 2026-10-21

- Regeneration no longer fails on the Reader API's new `/echo/{rest}` endpoint. Its request bodies declare an empty `allOf`, which made oapi-codegen panic, and its `rest` path parameter has no schema. The spec rewrite now drops empty `allOf` arrays and gives schemaless parameters `type: string`. The generated packages are unchanged in this release; the next regeneration picks up the endpoint.
- The scheduled issue-mirror pull runs at a staggered time instead of a shared minute.
- Generated from the same spec versions as v0.2.0.

## v0.2.0, 2026-10-19

- In `jinareader`, `Page` on `GetParams`, `GetTargetUrlParams`, `PostParams`, `PostTargetUrlParams`, `PostJSONBody`, `PostFormdataBody`, `PostMultipartBody` and their `PostTargetUrl...` equivalents changed from `*float64` to `*PageSelection0x0f`. `PageSelection0x0f` takes a page number, a string range such as "1,3,5-7", or a list of numbers and ranges, matching the Reader API's page selection syntax. Code that sets `Page` to a `*float64` must change to build a `PageSelection0x0f` instead.
- Adding that page selection type shifted the position-based names oapi-codegen gives every other generated anonymous and union type in `jinareader`. Most of the package's other exported identifiers were renamed one slot up, for example `Cookie0x16` is now `Cookie0x17`, `Enum0x14` is now `Enum0x15`, and `FormattedPageDto0x41` is now `FormattedPageDto0x42`. Code that names one of these generated types directly must update it; code that only calls the client methods and reads named fields is unaffected.
- `jinareader` now generates from Jina Reader API spec version 0.5.0+eaf3e28, up from 0.5.0+a72eff0. The `jina` package and its spec version are unchanged.

## v0.1.2, 2026-10-17

- Documentation only. The agent skill explains how to look up every endpoint, parameter and model with `go doc` or on pkg.go.dev, and declares its license.
- The skill no longer lists the API credentials under OpenClaw's `requires.env`, which kept OpenClaw from loading it until they were set. It requires only `go`; the credentials are still documented as what your program reads.
- The README points to the full API reference, and the examples in the README and the skill were checked against the current code.

## v0.1.1, 2026-10-17

- Documentation only. The README and `AGENTS.md` describe the daily regeneration workflow: what it checks, how it fixes failing checks, how it picks the next version and which paths a fix may not touch.

## v0.1.0, 2026-10-16

- Added `jina`, a REST client generated with oapi-codegen from Jina AI's OpenAPI document at api.jina.ai (Jina Search Foundation API, spec version 2026.10.13.1624, OpenAPI 3.1.0). It covers all 10 paths: embeddings, reranking, models, chat completions and batch embedding jobs.
- Added `jinareader` in `reader/`, a REST client generated from the Reader API's OpenAPI document at r.jina.ai (Jina Reader API, spec version 0.5.0+a72eff0, OpenAPI 3.0.0). It covers all 3 paths: the service index and URL reads with the URL in a JSON body (`/`), URL reads with the URL in the path, and the short-lived files a read can produce (`/ephemeral/{encodedFid}`).
- Number fields are `float64` instead of oapi-codegen's default `float32`.
- `make generate` downloads the current specs, rewrites the parts oapi-codegen cannot generate (null branches in `anyOf`, a duplicate enum type name, union request bodies that would encode as `{}`, a `url` parameter that shadows `net/url`, and untyped parameters and maps), and regenerates both clients. The specs are not committed.
- Added the `go-jina` agent skill. Install it with `claude plugin install go-jina@psyb0t` (Claude Code), `codex plugin add go-jina@psyb0t` (Codex) or `openclaw skills install @psyb0t/go-jina` (ClawHub).
