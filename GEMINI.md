# MiniMax via useapi.net

This extension connects the hosted useapi.net MiniMax MCP server (`useapi-minimax`, 38 tools). The tools make video with Hailuo 3.0 and 3.0 Max, Veo 3.1 and Seedance 2.0, images, songs and speech, clone voices, use video templates and the MiniMax agent, on the user's own MiniMax (Hailuo AI and MiniMax Audio) accounts.

- Endpoint: https://api.useapi.net/v1/minimax/mcp (Streamable HTTP), authorized with the user's useapi.net API token in `USEAPI_TOKEN`.
- Before the tools work, the user needs a useapi.net API token (https://useapi.net/docs/start-here/setup-useapi) and an account connected at https://useapi.net/docs/start-here/setup-minimax.
- If a tool returns 401, ask the user to check `USEAPI_TOKEN` (`gemini extensions config useapi-minimax`). If it says no account is configured, point them to the setup page above.
- Generations spend the credits of the user's MiniMax accounts (video and image credits on Hailuo AI, separate audio credits for music and speech; `minimax_get_features` shows both). Ask before starting paid jobs, and report job status and links when they finish.
- Full tool list and limits: https://useapi.net/docs/api-minimax-v1/mcp

useapi.net is a paid third-party API service ($15/month, covers every useapi.net API), not affiliated with MiniMax.
