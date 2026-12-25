<p align="center">
  <a href="https://pattterns.app"><img src="media/hero.gif" alt="Pattterns: seamless, animated backgrounds you can paste anywhere" width="760"></a>
</p>

<h1 align="center">Pattterns</h1>

<p align="center">
  Background patterns that move, loop and follow your cursor.<br>
  Make one in your browser, then paste the code anywhere.
</p>

<p align="center">
  <a href="https://pattterns.app"><b>pattterns.app</b></a> ·
  <a href="https://pattterns.app/editor">Open the editor</a> ·
  <a href="https://pattterns.app/mcp-guide">Use it from your AI</a>
</p>

---

## What it is

Pattterns is a pattern editor that runs in your browser. Pick one of 24 patterns, start from one of 160+ ready-made styles, and change anything: colours, size, speed, how it reacts to the cursor. Then take it with you:

- **Code** for your site: an HTML snippet, a React component or pure CSS. No libraries.
- **Images and video**: PNG, seamless tiles, MP4 and GIF.
- **Mockups**: see it on a landing page, a phone, a poster or a tote bag before you use it.

<img src="media/mockups.gif" alt="Patterns from Pattterns on a website, a poster, a tote bag, a phone and more" width="760">

It's free to use, with no account needed. No watermark, and fine for commercial work.

## The patterns

<img src="media/patterns.png" alt="All 24 Pattterns patterns, from Dot Grid and Halftone to Streams and Leather" width="760">

| Free | | | |
|---|---|---|---|
| Dot Grid | ASCII | Halftone | Wave Mesh |
| Dither | Cross Grid | Ridges | Truchet |
| Weave | Contours | Grain | Stripes |
| Tunnel | Ripples | | |

**Pro:** Dunes, Streams, Curtain, Warp, Sparkle, Rain, Goo Grid, Leather, Lattice and Signals.

Every pattern tiles seamlessly except Tunnel, Dunes, Warp, Curtain, Streams, Sparkle and Rain, which are made to fill one frame.

## Try one

A faint graph-paper grid, as pure CSS. Add the class to any element:

```css
.pattterns-crosses {
  position: relative;
  isolation: isolate;
  background: #f3efe6;
}
.pattterns-crosses::before {
  content: "";
  position: absolute;
  inset: 0;
  z-index: -1;
  pointer-events: none;
  background: #cbbfa6;
  -webkit-mask: url("data:image/svg+xml,%3Csvg%20xmlns%3D'http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg'%20width%3D'22'%20height%3D'22'%3E%3Cpath%20d%3D'M0%2011H22M11%200V22'%20stroke%3D'black'%20stroke-width%3D'1.1'%20fill%3D'none'%2F%3E%3C%2Fsvg%3E") 0 0 / 22px 22px;
  mask: url("data:image/svg+xml,%3Csvg%20xmlns%3D'http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg'%20width%3D'22'%20height%3D'22'%3E%3Cpath%20d%3D'M0%2011H22M11%200V22'%20stroke%3D'black'%20stroke-width%3D'1.1'%20fill%3D'none'%2F%3E%3C%2Fsvg%3E") 0 0 / 22px 22px;
}
```

[Open this look in the editor →](https://pattterns.app/editor#look=eyJwYXR0ZXJuIjoiY3Jvc3MtZ3JpZCIsInN0eWxlIjoiZ3JhcGgtcGFwZXIifQ)

Want it animated and reacting to the cursor? Open a look, click **Code** and copy the HTML or React version:

- [Grape Wave · Dot Grid](https://pattterns.app/editor#look=eyJwYXR0ZXJuIjoiZG90LWdyaWQiLCJzdHlsZSI6ImdyYXBlLXdhdmUiLCJmcmFtZSI6IjE2OjkifQ): violet dots that ripple and grow under the cursor. Good for a dark hero.
- [Graph Paper · Cross Grid](https://pattterns.app/editor#look=eyJwYXR0ZXJuIjoiY3Jvc3MtZ3JpZCIsInN0eWxlIjoiZ3JhcGgtcGFwZXIifQ): the grid above, with crosses that grow as you move.

## Use it from your AI (MCP)

With Pro, you can ask Claude, ChatGPT, Cursor or any app that speaks MCP for a background in plain words. You get the code back, with a link to fine-tune it in the editor.

Every app uses the same address:

```
https://pattterns.app/mcp
```

You sign in to your Pattterns account the first time. There's no key to copy.

<details>
<summary><b>Claude Code</b></summary>

```bash
claude mcp add --transport http -s user pattterns https://pattterns.app/mcp
```

Start a new session, run `/mcp`, pick `pattterns` and choose **Authenticate**.
</details>

<details>
<summary><b>Claude (web and desktop)</b></summary>

Open **Settings › Connectors**, choose **Add custom connector**, name it `Pattterns` and paste the address as the URL. Click **Connect** and sign in.
</details>

<details>
<summary><b>ChatGPT</b></summary>

Open **Settings › Apps & Connectors** and turn on **Developer mode** under Advanced settings. Choose **Create**, name it `Pattterns`, paste the address as the MCP server URL and set authentication to **OAuth**. Developer mode depends on your ChatGPT plan.
</details>

<details>
<summary><b>Cursor</b></summary>

Add this to `~/.cursor/mcp.json`, then click **Needs login** next to Pattterns:

```json
{
  "mcpServers": {
    "pattterns": { "url": "https://pattterns.app/mcp" }
  }
}
```
</details>

<details>
<summary><b>VS Code</b></summary>

Add this to `.vscode/mcp.json`, start the server and sign in when VS Code asks:

```json
{
  "servers": {
    "pattterns": { "type": "http", "url": "https://pattterns.app/mcp" }
  }
}
```
</details>

<details>
<summary><b>Codex</b></summary>

Add this to `~/.codex/config.toml`, then run `codex mcp login pattterns`:

```toml
[mcp_servers.pattterns]
url = "https://pattterns.app/mcp"
```
</details>

<details>
<summary><b>Windsurf and other apps</b></summary>

Any app that can add a remote MCP server (streamable HTTP) works. If it can't sign in, open the editor, click **MCP**, pick your app and choose **Get an address with a key**. Full guide: [pattterns.app/mcp-guide](https://pattterns.app/mcp-guide).
</details>

**Prompts to try**

> Use Pattterns to make an animated background for my landing page hero in our brand violet #7c4dff on near-black. Slow and subtle, and it should react to the cursor.

> With Pattterns, make a seamless background for the pricing section: thin grid lines in slate, very quiet. CSS only, please.

> Something playful for our 404 page from Pattterns: ASCII characters in terminal green that scramble under the cursor.

## Pricing

- **Free:** 14 patterns, code and CSS, HD images, tiles, HD video and GIFs up to 900px.
- **Pro:** the 10 Pro patterns, 4K and 8K images, SVG, 4K video, 1200px GIFs, the MCP and no sponsors. $8 a month, or $69 once for life.

Launch prices until 15 January: **$5 a month** or **$49 for life**. [See plans →](https://pattterns.app/#pricing)

## Questions and ideas

Found a bug or want a pattern? [Open an issue](../../issues). I read every one.

---

<p align="center"><a href="https://pattterns.app">pattterns.app</a></p>
