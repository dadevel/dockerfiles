# Claude

Open current workdir in Claude Code.

~~~ bash
claude setup-token
export CLAUDE_CODE_OAUTH_TOKEN=...
podman run -it --rm --name "claude-$(basename "$PWD")" --hostname "claude-$(basename "$PWD")" -e CLAUDE_CODE_OAUTH_TOKEN --userns keep-id -v .:/workspace ghcr.io/dadevel/claude
~~~

> [!note]
> Authentication via `CLAUDE_CODE_OAUTH_TOKEN` doesn't support remote control.
