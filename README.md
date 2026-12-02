# TranscriptClip MCP Server

Get the transcript of a TikTok, Instagram Reel, YouTube video or Short, X, Facebook or RedNote video from its link, inside Claude, ChatGPT, Claude Code or Cursor.

This is a hosted (remote) MCP server. There is nothing to install or run: add the URL to your client and sign in once.

```
https://transcriptclip.com/api/mcp
```

- **Transport:** Streamable HTTP
- **Sign-in:** OAuth with a [TranscriptClip](https://transcriptclip.com) account (30 free credits on sign-up), or an API key
- **Registry:** listed in the official MCP Registry as `com.transcriptclip/mcp`
- **Setup page:** [transcriptclip.com/mcp](https://transcriptclip.com/mcp)

![Asking Claude for the hook of a TikTok through the TranscriptClip MCP server](assets/claude-tiktok-hook-answer.webp)

## Tools

| Tool | What it does | Cost |
| --- | --- | --- |
| `get_transcript` | Takes a video link (`url`) and returns the transcript in paragraphs, with platform, author, length and spoken language. When the platform shares them, also the creator's caption, title, post date, views, likes, comments, shares, saves and the sound used. Optional `language` (ISO 639-1) and `timestamps` (`true` adds `[01:24]` before each line). | 1 credit per started minute; free if the link is already in your library |
| `list_my_transcripts` | Lists transcripts saved in your account, newest first, 20 a page. Optional `search`, `status` (`done`, `active`, `failed`) and `page`. | Free |
| `get_saved_transcript` | Returns one saved transcript by `id`. Optional `timestamps`. | Free |
| `get_credit_balance` | Credits left on your account. | Free |

Failed requests cost nothing. If a video can't be transcribed, the tool says why in one sentence (private video, too long for your plan, not a video link, out of credits).

## Setup

### Claude (web and desktop)

1. Open **Customize → Connectors**, then **+ Add → Add custom connector**.
2. Name it `TranscriptClip`, paste `https://transcriptclip.com/api/mcp`, press **Continue**, then **Add**.
3. Press **Connect**, sign in to TranscriptClip and press **Allow**.

![Adding TranscriptClip as a custom connector in Claude](assets/claude-add-connector.webp)

### ChatGPT

1. Open **Settings → Apps & Connectors** and turn on developer mode under **Advanced**.
2. Create a connector named `TranscriptClip`, paste `https://transcriptclip.com/api/mcp` and choose **OAuth**.
3. Sign in to TranscriptClip, press **Allow**, then turn the connector on in a new chat.

### Claude Code

```bash
claude mcp add --transport http transcriptclip https://transcriptclip.com/api/mcp
```

Then start Claude Code, type `/mcp`, pick `transcriptclip` and choose **Authenticate**.

### Cursor

Add this to `~/.cursor/mcp.json` (or `.cursor/mcp.json` in a project), then press the login button next to `transcriptclip` in **Cursor Settings → MCP**:

```json
{
  "mcpServers": {
    "transcriptclip": {
      "url": "https://transcriptclip.com/api/mcp"
    }
  }
}
```

### Any client, with an API key

For clients that can't do OAuth, create a key at [transcriptclip.com/settings/apikeys](https://transcriptclip.com/settings/apikeys) and send it as a header ([examples/api-key.json](examples/api-key.json)):

```json
{
  "mcpServers": {
    "transcriptclip": {
      "url": "https://transcriptclip.com/api/mcp",
      "headers": { "Authorization": "Bearer YOUR_API_KEY" }
    }
  }
}
```

## Example prompts

- What's the hook in this TikTok, and how is the script built? `[TikTok link]`
- Summarize this video in five bullets: `[YouTube link]`
- Turn this Reel into a script for `[your product]`: `[Instagram link]`
- Put the opening line of each video into a hook swipe file, grouped by type: `[link 1] [link 2] [link 3]`
- Give me the transcript with timestamps: `[video link]`
- Compare the hooks of the TikToks I transcribed this week. Which got the most views?
- How many TranscriptClip credits do I have left?

## Limits

- Public videos only, up to 10 minutes (30 with a subscription).
- The transcript comes back in the language spoken in the video.
- 1 credit per started minute of video; YouTube videos with the creator's own captions cost 1 credit per started 5 minutes.
- Each connected app can send 10 requests a minute and 200 a day.
- The assistant can fetch transcripts, spend your credits on them and read your saved transcripts. It can't see anything else, and TranscriptClip never sees your chat. Disconnect any time in Settings → API & Connected apps.

Plans and credit packs: [transcriptclip.com/pricing](https://transcriptclip.com/pricing)

## Other ways to use TranscriptClip

- **Website:** paste a link at [transcriptclip.com](https://transcriptclip.com) and download TXT, SRT or VTT
- **REST API:** [transcriptclip.com/transcript-api](https://transcriptclip.com/transcript-api)
- **Chrome extension:** [Chrome Web Store](https://chromewebstore.google.com/detail/ghjpjlabkngenmdgemdegdkbohkmbdcb)

## About this repo

This repo holds the setup docs, client config examples and the [`server.json`](server.json) published to the MCP Registry. The server itself is hosted at transcriptclip.com and is not open source. Questions or problems: open an issue.
