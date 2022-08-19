# BetterPreview Wiki

Welcome to the BetterPreview documentation.

All players who join with the mod will receive the preview formatting rules on join, allowing the mod to display formatted messages in the preview without sending anything to the server.

Deny the `betterpreview.preview` permission to disable sending the preview formatting rules to specific players.

## Commands

## `/bp`

The main BetterPreview command. Shows the plugin version and lists all commands.

Permission: `betterpreview.info`

## `/bp refresh [player]`

Recalculates the preview formatting rules and sends them to the specified player. If no player is specified, refreshes your preview. Use `/bp refresh *` to refresh all previews.

### Permissions

- `betterpreview.refresh` - Refresh your preview
- `betterpreview.refresh.others` - Refresh other players' previews
- `betterpreview.refresh.all` - Refresh all players' previews
