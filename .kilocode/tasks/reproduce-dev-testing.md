# Complete Guide: Building and Testing Wave Terminal Dev Mode with `ai:apikeyheader` Feature

## Overview

This guide recreates a development build of Wave Terminal with a custom `ai:apikeyheader` config field that allows enterprise LLM gateways (like Apigee-fronted proxies) to use custom auth headers (e.g., `x-api-key`) instead of the hardcoded `Authorization: Bearer <token>`.

## Prerequisites

- macOS (arm64) with Homebrew
- Go 1.21+ (install via `brew install go` — binary at `/opt/homebrew/opt/go/libexec/bin/go`)
- Node.js v26+ and npm (install via `brew install node` or use existing)
- The Wave Terminal source repo at `/Users/jesse.sanford/workspaces/waveterm` (cloned from `wavetermdev/waveterm`)

## Step 1: Apply the `ai:apikeyheader` Code Changes

### 1a. Modify auth header logic in `pkg/aiusechat/openaichat/openaichat-convertmessage.go`

In the `buildChatHTTPRequest` function, add a conditional branch for the custom header:

```go
// In buildChatHTTPRequest, replace the auth header section with:
if provider == uctypes.AIProvider_Azure || provider == uctypes.AIProvider_AzureLegacy {
    req.Header.Set("api-key", apiKey)
} else if opts.APIKeyHeader != "" {
    req.Header.Set(opts.APIKeyHeader, apiKey)
} else {
    req.Header.Set("Authorization", "Bearer " + apiKey)
}
```

### 1b. Apply the same logic in `pkg/aiusechat/openai/openai-convertmessage.go`

In `buildOpenAIHTTPRequest`, add the same three-way conditional (Azure → `api-key`, custom header → named header, default → `Authorization: Bearer`).

### 1c. Add `APIKeyHeader` field to structs

**In `pkg/aiusechat/uctypes/uctypes.go`** (`AIOptsType` struct):
```go
APIKeyHeader string `json:"ai:apikeyheader" mapstructure:"ai:apikeyheader"`
```

**In `pkg/wconfig/settingsconfig.go`** (`AIModeConfigType` struct):
```go
APIKeyHeader string `json:"ai:apikeyheader" mapstructure:"ai:apikeyheader"`
```

### 1d. Map the field in `pkg/aiusechat/usechat.go`

In `getWaveAISettings`, add:
```go
opts.APIKeyHeader = modeCfg.APIKeyHeader
```

### 1e. Update schema and TypeScript types

- `schema/waveai.json`: Add `"ai:apikeyheader": {"type": "string"}` to the WaveAIModeConfigs schema
- `frontend/types/gotos.d.ts`: Add `apikeyheader?: string;` to the TypeScript interface

### 1f. Run formatting and tests

```bash
export PATH="/opt/homebrew/opt/go/libexec/bin:$PATH"
cd /Users/jesse.sanford/workspaces/waveterm
gofmt -w pkg/aiusechat/uctypes/uctypes.go pkg/aiusechat/usechat.go pkg/wconfig/settingsconfig.go
go vet ./pkg/aiusechat/... ./pkg/wconfig/...
go test ./pkg/aiusechat/... -v -run "AuthHeader"
go build ./pkg/aiusechat/... ./pkg/wconfig/...
```

## Step 2: Build the Go Server Binary

```bash
export PATH="/opt/homebrew/opt/go/libexec/bin:$PATH"
cd /Users/jesse.sanford/workspaces/waveterm
mkdir -p dist/bin
# Build with version 0.14.5 to match wsh binary naming convention
go build -tags "osusergo,sqlite_omit_load_extension" \
  -ldflags "-X main.BuildTime=$(date -u +%Y%m%d%H%M) -X main.WaveVersion=0.14.5" \
  -o dist/bin/wavesrv.arm64 \
  cmd/server/main-server.go
```

**Critical**: The version string (`-X main.WaveVersion=0.14.5`) MUST match the installed wsh binary version. The backend looks for `wsh-<version>-darwin.arm64` in `dist/bin/`.

## Step 3: Ensure wsh Binaries Are Available

Copy the wsh binary from the installed app or an existing dev data dir:

```bash
# From the installed app (version 0.14.5):
cp "/Applications/Wave.app/Contents/Resources/dist/bin/wsh-0.14.5-darwin.arm64" dist/bin/
# Or from the dev data dir (if previously run):
cp "~/Library/Application Support/waveterm-dev/bin/wsh-0.14.5-darwin.arm64" dist/bin/ 2>/dev/null || true
```

If the wsh binary isn't available, wavesrv will try to auto-download it, which may fail in dev mode. Having it pre-placed ensures smooth operation.

## Step 4: Set Up Node.js Dependencies and Fix Electron

This is a common failure point — `npm install` may not properly install Electron due to npm's `--ignore-scripts` default in newer versions:

```bash
cd /Users/jesse.sanford/workspaces/waveterm
# Enable scripts in .npmrc so electron's postinstall runs
echo "ignore-scripts=false" > .npmrc
npm install 2>&1

# If Electron is still broken (binary missing or EPIPE errors), manually install:
if ! npx electron --version 2>/dev/null; then
  rm -rf node_modules/electron/dist
  node -e "
  const { downloadArtifact } = require('@electron/get');
  downloadArtifact({
    version: '41.1.0',
    platform: 'darwin',
    arch: 'arm64',
    artifactName: 'electron'
  }).then(p => {
    const fs = require('fs');
    const { execSync } = require('child_process');
    fs.mkdirSync('node_modules/electron/dist', { recursive: true });
    execSync('unzip -q ' + p + ' -d node_modules/electron/dist');
    // Create path.txt so electron package can find its binary
    fs.writeFileSync('node_modules/electron/path.txt', 'Electron.app/Contents/MacOS/Electron');
    console.log('Electron installed successfully');
  }).catch(e => console.error(e));
  "
fi
```

## Step 5: Configure Dev Mode Settings

Copy existing config from the production installation to the dev config directory:

```bash
mkdir -p ~/.config/waveterm-dev/
cp ~/.config/waveterm/settings.json ~/.config/waveterm-dev/settings.json
cp ~/.config/waveterm/waveai.json ~/.config/waveterm-dev/waveai.json
```

Optionally add a test mode to `~/.config/waveterm-dev/waveai.json` with `ai:apikeyheader`:

```json
{
  "sdc-openai-xapikey": {
    "display:name": "SDC OpenAI (x-api-key)",
    "display:order": 10,
    "display:icon": "key",
    "display:description": "Siemens SDC Gateway via OpenAI-compatible API with x-api-key header",
    "ai:apitype": "openai-chat",
    "ai:provider": "custom",
    "ai:model": "gpt-4.1",
    "ai:endpoint": "https://llm.sdc.siemens.cloud/v1/chat/completions",
    "ai:apitoken": "$ENV:ANTHROPIC_API_KEY",
    "ai:apikeyheader": "x-api-key",
    "ai:capabilities": ["tools", "images", "pdfs"]
  }
}
```

## Step 6: Launch the Dev Server

```bash
cd /Users/jesse.sanford/workspaces/waveterm && \
WAVETERM_WSHFORCEUPDATE=1 \
WAVETERM_NOCONFIRMQUIT=1 \
WCLOUD_PING_ENDPOINT="https://ping-dev.waveterm.dev/central" \
WCLOUD_ENDPOINT="https://api-dev.waveterm.dev/central" \
WCLOUD_WS_ENDPOINT="wss://wsapi-dev.waveterm.dev" \
npx electron-vite dev 2>&1 & \
sleep 20 && \
echo "--- Checking processes ---" && \
ps aux | grep -E 'Electron\.app/Contents/MacOS/Electron' | grep -v grep | head -3
```

### Environment Variables

| Variable | Value | Purpose |
|---|---|---|
| `WAVETERM_WSHFORCEUPDATE` | `1` | Forces wsh binary update, prevents prompts |
| `WAVETERM_NOCONFIRMQUIT` | `1` | Skips quit confirmation |
| `WCLOUD_PING_ENDPOINT` | `https://ping-dev.waveterm.dev/central` | Dev telemetry ping |
| `WCLOUD_ENDPOINT` | `https://api-dev.waveterm.dev/central` | Dev cloud API |
| `WCLOUD_WS_ENDPOINT` | `wss://wsapi-dev.waveterm.dev` | Dev WebSocket |

### Dev Mode Path Resolution

- **WAVETERM_APP_PATH** (set by electron-vite): `/Users/jesse.sanford/workspaces/waveterm/dist`
- **Go binary location** (wavesrv): `dist/bin/wavesrv.arm64`
- **wsh binary lookup**: `dist/bin/wsh-0.14.5-darwin.arm64` (auto-copied to data dir)
- **Config dir**: `~/.config/waveterm-dev/`
- **Data dir**: `~/Library/Application Support/waveterm-dev/`

## Step 7: Verify and Test

1. Watch the wavesrv log:
   ```bash
   tail -f "/Users/jesse.sanford/Library/Application Support/waveterm-dev/waveapp.log"
   ```
2. Look for successful startup messages (version, config watcher init, wsh binary copy)
3. Open the AI panel in the running app
4. Select the mode with `ai:apikeyheader: "x-api-key"`
5. Send a test message and verify the custom header is used (check the gateway logs or use a test endpoint like `https://httpbin.org/anything`)

## Key Files Reference

| File | Purpose |
|---|---|
| `pkg/aiusechat/openaichat/openaichat-convertmessage.go` | `buildChatHTTPRequest` — auth header logic for Chat API |
| `pkg/aiusechat/openai/openai-convertmessage.go` | `buildOpenAIHTTPRequest` — auth header logic for Responses API |
| `pkg/aiusechat/uctypes/uctypes.go` | `AIOptsType` struct — add `APIKeyHeader` field |
| `pkg/wconfig/settingsconfig.go` | `AIModeConfigType` struct — add `APIKeyHeader` field |
| `pkg/aiusechat/usechat.go` | `getWaveAISettings` — map `APIKeyHeader` from config to opts |
| `schema/waveai.json` | JSON schema — add `ai:apikeyheader` property |
| `frontend/types/gotos.d.ts` | TypeScript types — add `apikeyheader?` field |
| `docs/docs/waveai-modes.mdx` | Documentation — add field reference and examples |