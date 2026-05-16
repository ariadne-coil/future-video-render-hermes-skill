# Future Video Render Hermes Skill

Hermes-specific tap repository for the Future Video Studio render skill.

The skill lives at:

```text
skills/future-video-render/
```

It teaches Hermes to create cinematic AI videos through the hosted Future Video Studio MCP server:

```text
https://mcp.future.video/mcp
```

## Install

Install directly from GitHub:

```bash
hermes skills install ariadne-coil/future-video-render-hermes-skill/skills/future-video-render
```

Or add this repository as a tap:

```bash
hermes skills tap add ariadne-coil/future-video-render-hermes-skill
hermes skills install ariadne-coil/future-video-render-hermes-skill/future-video-render
```

## Configure MCP

Pay-as-you-go mode requires no FVS account key:

```yaml
mcp_servers:
  future_video_studio:
    url: "https://mcp.future.video/mcp"
```

Account mode uses an FVS Agent API key:

```yaml
mcp_servers:
  future_video_studio:
    url: "https://mcp.future.video/mcp"
    headers:
      X-FVS-Agent-Key: "${FVS_AGENT_API_KEY}"
```

Set `FVS_AGENT_API_KEY` outside chat. Account renders spend FVS wallet credits and require explicit user approval before submission.

## Billing Paths

- Account/API-key mode: call `fvs_submit_render` after explicit approval to spend credits.
- Pay-as-you-go mode: call `fvs_create_paid_render_quote`, pay the returned Link URL, then poll with `fvs_get_paid_render_status`.

## Upstream Contribution

This same skill is also prepared for submission to Hermes Agent as an optional skill under:

```text
optional-skills/creative/future-video-render/
```
