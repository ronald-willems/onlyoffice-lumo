# Proton Lumo in ONLYOFFICE AI Tools

How to use the [Proton Lumo API](https://proton.me/lumo/api) as the AI model in ONLYOFFICE Desktop Editors, including the agent features that read and edit your document (pivot tables, charts, formulas).

## Why a proxy is needed

The ONLYOFFICE AI plugin runs inside an embedded browser. A browser only lets a page read a response from another server if that server sends CORS headers. The Lumo API does not send them, so ONLYOFFICE reports a connection error when you point it straight at `https://lumo-api.proton.me`.

The fix is a small proxy on your own computer. It forwards every request unchanged to Lumo and adds the missing headers to the response. The proxy stores no API key; ONLYOFFICE sends your key with each request.

```
ONLYOFFICE  ──>  https://localhost:8787  ──>  https://lumo-api.proton.me
                 (Caddy, adds CORS headers)
```

## What you need

- ONLYOFFICE Desktop Editors with the AI plugin
- A Proton plan that includes the Lumo API, and a Lumo API key
- [Caddy](https://caddyserver.com/) 2

Tested on macOS with ONLYOFFICE Desktop Editors 10.0 and Caddy 2.11. The Caddyfile is the same on Linux and Windows, but the steps for those systems are untested.

## Setup

### 1. Install Caddy

macOS, with Homebrew:

```sh
brew install caddy
```

For other systems, see the [Caddy install guide](https://caddyserver.com/docs/install).

### 2. Install the Caddyfile

Copy the [`Caddyfile`](Caddyfile) from this repository to the location your Caddy service reads.

macOS, with Homebrew:

```sh
cp Caddyfile "$(brew --prefix)/etc/Caddyfile"
```

### 3. Start Caddy as a background service

macOS, with Homebrew:

```sh
brew services start caddy
```

### 4. Trust Caddy's local certificate

Caddy creates its own certificate authority for `https://localhost`. ONLYOFFICE only accepts the connection once your system trusts that authority.

Run this **while the service from step 3 is running**, so that the certificate of the running service is the one that gets trusted:

```sh
caddy trust
```

You will be asked for your password.

### 5. Check the proxy

```sh
curl https://localhost:8787/v1/models
```

This must print a JSON list containing `lumo-lite` and `lumo-max`, without a certificate error. If you get a certificate error, repeat step 4.

### 6. Add Lumo in ONLYOFFICE

1. Open a document and go to **AI Tools → Settings**.
2. Under AI models, add a new model.
3. Choose the provider **OpenAI Compatible**.
4. Enter your Lumo API key.
5. Enter the base URL `https://localhost:8787/v1`.
6. Pick a model, for example `lumo-max`, give the profile a name, and add it.
7. Assign the new profile to the chat.

Use the built-in **OpenAI Compatible** provider, not a custom provider script. The built-in provider passes tool calls and their results back and forth correctly, which the agent features depend on.

## If something does not work

| Symptom | Cause and fix |
|---|---|
| Connection error when adding the model | The certificate is not trusted, or Caddy is not running. Run the check in step 5. |
| The chat gives empty answers, or prints text like `<TOOL_CALL>{...}` | ONLYOFFICE tests once, when a profile is created, whether the model supports tools. If the proxy was not working at that moment, the profile is saved as "no tools". Delete the profile and create it again. |
| `A valid Lumo API key is required` | The key is missing, mistyped or revoked. |

## Good to know

- **Cost.** The Lumo API is billed per token. Every request includes the plugin's tool descriptions and the whole chat history, so even a small question uses tens of thousands of tokens. Start a new chat for each task.
- **Access to the proxy.** The proxy is only reachable from your own computer, and it cannot be used without a valid Lumo API key.
- **If Proton adds CORS headers to the Lumo API,** this proxy is no longer needed and you can enter `https://lumo-api.proton.me/v1` directly.
