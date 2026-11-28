# AGENTS.md

Guidance for AI coding agents working in this repository.

## Project

`@zerobounce/mcp` is a Model Context Protocol server for the ZeroBounce email validation API,
written in TypeScript on `@modelcontextprotocol/sdk` and the official
`@zerobounce/zero-bounce-sdk`. It runs over two transports:

- **stdio** (default): one user, API key from `--api-key` or `ZEROBOUNCE_API_KEY`. Without a key it
  still starts and lists tools and prompts (directories probe servers that way); tool calls error.
- **Streamable HTTP** (`--http` or `MCP_TRANSPORT=http`): stateless `POST /mcp` plus `GET /health`.
  Every request carries its caller's key in `X-ZeroBounce-Api-Key` or `Authorization: Bearer`.

## Layout

- `src/index.ts`: CLI parsing, the MCP server, and both transports.
- `src/zerobounce-client.ts`: wrapper around the ZeroBounce SDK, one instance per API key.
- `src/tools/`: one file per tool or tool family, registered in `src/tools/index.ts`.
- `src/prompts.ts`: MCP prompts (templates that name existing tools); `test/cli.test.ts` covers them.
- `src/security/`: input validation for bulk uploads and callback URLs.
- `test-mcp.js`: stdio test against the live API.
- `test-http.js` and `test/fake-zerobounce-api.mjs`: offline HTTP test against a fake API.
- `test/cursor-plugin.test.mjs`: Cursor Marketplace layout (manifest, `mcp.json`, skill).
- `.cursor-plugin/marketplace.json` and `plugins/zerobounce/`: Cursor marketplace plugin (hosted MCP URL); see `docs/CURSOR_MARKETPLACE.md`.
- `gemini-extension.json`, `GEMINI.md` and `skills/`: Gemini CLI extension (hosted MCP URL, its
  context file, its skills); `test/gemini-extension.test.mjs` checks them. `GEMINI.md` is the
  extension's context for ZeroBounce users, not guidance for working on this repo.
- `skills/` is a copy of `plugins/zerobounce/skills/` (Gemini reads skills from the extension
  root, Cursor from the plugin). Edit the plugin's skills, then
  `rm -rf skills && cp -R plugins/zerobounce/skills skills`; the test fails while they differ.
- `dist/index.js`: committed esbuild bundle (see below).

## Commands

```bash
npm ci
npm run typecheck   # esbuild does not typecheck, so run this separately
npm run lint
npm run build
npm test            # four offline suites: test-http.js (fake API), test/client-key, test/cli, test/redaction; no key needed
npm run test:live   # stdio test against the live API (test-mcp.js); TEST_KEY by default
```

**Do not run the live tests with an invalid or placeholder API key.** ZeroBounce
sits behind Cloudflare, which answers a request carrying a bogus key (`TEST_KEY`
and the like) with a 403 `error code: 1020` "Access denied" page instead of the
API's own `api_key is invalid` JSON. The suite then fails on the block rather
than testing anything, and the failures look like SDK bugs when they are not.
Pass a real key:

```bash
npm run test:live -- --api-key="$ZEROBOUNCE_API_KEY"
```

**Use real values for the live tests, not just a real key.** A placeholder
`file_id` trips the same block: `GET /v2/deletefile?file_id=x` answers
`403 error code: 1020`, which reads like the endpoint being blocked. It is not.
Upload a file first and use the `file_id` that `sendfile` returns, and the same
endpoint answers `200` with ordinary JSON. Verified with plain `curl`:

| request | result |
| --- | --- |
| `deletefile` with `file_id=x` | `403 error code: 1020` |
| `deletefile` with a real `file_id` | `200 {"success":false,"message":"File cannot be found."}` |

Two test-input failures are not regressions either: `Find Email (by company)`
fails on `"firstName" is required`, and the bulk send-file cases fail because
the fixture CSV is rejected. A CSV of `email` plus one address per line, sent
with `email_address_column=1` and `has_header_row=true`, is accepted.

The Warmup client needs its own key (`ZEROBOUNCE_WARMUP_API_KEY`, against
`warmup-api.zerobounce.net`); the main `ZEROBOUNCE_API_KEY` is not valid there
and trips the same block.

CI has no real key, so it runs with `TEST_KEY` and the live stdio test fails on
the Cloudflare block. Give the workflow a real key as a secret, or keep the live
test out of CI -- the offline `test-http.js` is the part that gates meaningfully.

## Conventions

- **Only endpoints documented at https://www.zerobounce.net/docs/.** Do not add a tool for an
  endpoint that the public docs do not describe, even if the SDK or the server has it. Integration
  pages count: the S3 bulk API is documented at
  https://www.zerobounce.net/docs/api-integrations/amazon-s3-bulk-api.
- **Rebuild and commit `dist/index.js`** with every source change, and in the release commit. The
  repository ships the bundle, and `npm test` fails when the committed bundle's version differs
  from the committed `package.json`. `@zerobounce/zero-bounce-sdk` is bundled into it, so it is a
  devDependency; `dist/index.js` must never import it at run time.
- **Tool argument helpers take a value, not the args object.** Write `requireString(args.email, 'email')`,
  never `requireString(args, 'email')`. The wrong form compiles but rejects every call.
- **A set argument of the wrong type is an error, never dropped.** `optionalString`, `optionalNumber`
  and `optionalBoolean` treat only `null` and `undefined` (and, for strings and numbers, `''`) as
  not set; `requireStringArray` checks every item.
- **Tools that call an SDK method** list it in `sdkMethods`. The SDK is bundled (devDependency,
  5.0.0), so every method exists in a release; `getAllTools()` still hides a tool whose method is
  missing from the bundle, so a bad SDK bump never advertises broken tools. After bumping the
  SDK, rebuild `dist/index.js` and check `tools/list`.
- **Never share API keys or server state across HTTP requests.** `handleMcpRequest` creates a
  fresh server and client per request, and HTTP mode deliberately ignores `ZEROBOUNCE_API_KEY`.
- **HTTP binds to `127.0.0.1` by default.** Hosted deployments opt in with `--host 0.0.0.0`.
- **Don't hard-code the server version.** `npm run build` injects `package.json`'s version as
  `__PACKAGE_VERSION__`, which the server reports in `serverInfo`.
- Bulk tool column indexes are 0-based for MCP callers; `ZeroBounceClient` converts them to the
  SDK's 1-based indexes. Treat column `0` as a real value (`!= null`, not truthiness).
- **A new secret-bearing tool argument (password, token, username) must be collected for the final
  masking pass** (`collectArgSecrets` / `withSecrets`), so every tool result, success or error, is
  masked with it. Add a test that the value does not come back in any result.
- Add new tools to `TOOL_ARGS` (and `SDK_GATED` if gated) in `test-http.js`, which fails if a
  listed tool has no valid-argument case.
- Match the surrounding style: Prettier (`npm run format`) and ESLint configs are in the repo.

## Changelog

`CHANGELOG.md` follows [Keep a Changelog 1.1.0](https://keepachangelog.com/en/1.1.0/), and the
project adheres to [Semantic Versioning 2.0.0](https://semver.org/spec/v2.0.0.html).

- Add every user-visible change to the `## [Unreleased]` section in the same commit as the change.
- Group entries under these headings, in this order, omitting empty ones: `Added`, `Changed`,
  `Deprecated`, `Removed`, `Fixed`, `Security`.
- Write for people using the server: name the tool, flag, or setting, and say what changed.
  Leave out internal refactors, CI-only changes, and fixes to code that was never released.
- Pick the version by SemVer. While the major version is `0`, a breaking change (a removed or
  renamed tool or argument, or a changed default such as the HTTP bind host) bumps the minor
  version (`0.y.0`). New features also bump the minor version. Fixes alone bump the patch version (`0.y.z`).

## Releasing

1. Move the `[Unreleased]` entries under `## [x.y.z] - YYYY-MM-DD`, leave an empty
   `[Unreleased]` section, and update the compare links at the bottom of `CHANGELOG.md`.
2. Set the same version in `package.json`, `package-lock.json`, and both `version` fields of
   `server.json`. The publish workflow fails if they differ from the tag.
3. Rebuild `dist/index.js`, run the commands above, and commit.
4. Tag `vx.y.z` and run the publish workflow with that tag. Publishing to npm and pushing tags
   need a maintainer's explicit approval.
   The workflow tests the tag, packs it once and publishes that tarball (no rebuild); tick
   `skip_npm` to make only the GitHub release. The MCP Registry (`server.json`) is not published by
   the workflow.
5. Once the version is on npm, run the **Publish to MCP Registry** workflow
   (`.github/workflows/mcp-registry.yml`) with the same tag. It publishes the tag's `server.json`
   using the workflow's GitHub OIDC token: `io.github.zerobounce/*` names are refused to anyone
   but an org Owner from a laptop. A registry version cannot be changed once published.
6. Publish the version to the LobeHub Marketplace (listing `zerobounce-zerobounce-mcp`) from
   `lhm.plugin.json`, using the LobeHub Market CLI (`npx -y @lobehub/market-cli`, command `lhm`):
   - Regenerate the manifest from the built server, so the tools, prompts and resources match:
     `lhm plugin init --force --stdio "node dist/index.js --api-key=placeholder --warmup-api-key=placeholder"`.
     The placeholder keys only make the server start and advertise all 75 tools (the 25 Warmup
     tools need a Warmup key); no API call is made.
   - `init` takes the name from `package.json` (`zerobounce-mcp`): set `"name"` back to
     `ZeroBounce MCP Server` before publishing, or the listing is renamed. It also leaves out
     `"cloudEndpoint": "https://mcp.zerobounce.net/mcp"`: add it back, or the listing loses its
     hosted (HTTP) install option and shows the npm install only.
   - `lhm login`, then `lhm plugin update`. Only the LobeHub account that owns the listing can
     update it; it was claimed with `lhm github connect` and `lhm plugin claim zerobounce-zerobounce-mcp`
     (needs push access to this repository). Publishing needs a maintainer's explicit approval.
   - Check `https://market.lobehub.com/api/v1/plugins/zerobounce-zerobounce-mcp`: `version` is
     the new one. The lobehub.com page can show the previous version for a while.
