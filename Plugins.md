# Plugins

Claude Code marketplace plugins, installed via `claude plugin install` on first container start. Persisted on the agent's home volume so installation is one-time.

Plugin names use the `plugin-name@marketplace` format. Plugins can be temporarily disabled without uninstalling.

## Marketplaces

Plugins come from marketplaces. The `claude-plugins-official` marketplace is always available, but third-party marketplaces must be registered first. Add marketplace sources (`owner/repo`, git URLs, or URLs to `marketplace.json`) in the Marketplaces tab — they are registered via `claude plugin marketplace add` before plugin installation.
