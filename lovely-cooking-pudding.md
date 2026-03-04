# Re-authenticate Sentry Plugin

## Context
The Sentry MCP plugin needs fresh authentication. Removing and reinstalling the plugin will trigger a new OAuth/auth flow.

## Steps
1. Remove the Sentry plugin: `claude plugin remove sentry@claude-plugins-official`
2. Reinstall the Sentry plugin: `claude plugin install sentry@claude-plugins-official`

## Verification
- Run `claude plugin list` to confirm the plugin is installed
- Restart the Claude Code session to trigger the auth flow
