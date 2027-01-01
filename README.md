# HyperSeven Design

Page layout, drawing and photo editing in one app and one document, for Windows and macOS. The same document opens from the command line and an MCP server, on Windows, macOS and Linux, so an AI agent can build a poster or a book that you go on editing by hand.

**[Product page](https://hypersevenlabs.com/en/design)** · **[Download](https://github.com/dongyoun/hyperseven-design/releases/latest)** · **[Guide for AI agents](https://hypersevenlabs.com/design/agents.md)** · [日本語](https://hypersevenlabs.com/ja/design) · [한국어](https://hypersevenlabs.com/ko/design)

![A brochure open in HyperSeven Design](images/pages.webp)

- Books and brochures: master pages, threaded text, footnotes, contents and index, cross-references, tables, charts, data merge
- Drawing: pen and brushes, pathfinder, blends, envelopes, perspective grid, symbols, image trace
- Photos: layers and masks, adjustment layers, healing, camera RAW (on macOS)
- Print: PDF/X with bleed and crop marks, and a check of resolution, fonts and overset text before you send it
- AI: changes arrive as proposals in the open document. Look at the result first, then accept or decline

## Files

| File | For |
|---|---|
| `HyperSeven-Design-<version>.dmg` | macOS 12 or later, Apple silicon and Intel |
| `HyperSeven-Design-<version>.zip` | The same Mac app. The app's own updates and the AI guide use this one |
| `HyperSeven-Design-<version>-win-x64.exe` | Windows 10 and 11, x64. Installs without administrator rights |
| `HyperSeven-Design-<version>-win-x64.zip` | The same Windows app, runs without installing |
| `hyperseven-design-<version>-linux-x64.tar.gz` | Linux x86-64. Command line and MCP server, no app window |
| `hyperseven-design-<version>-linux-arm64.tar.gz` | Linux arm64. Command line and MCP server, no app window |
| `SHA256SUMS.txt` | Checksums |

The interface is in English, Japanese and Korean. If “Windows protected your PC” appears, choose More info > Run anyway. Opening HEIC, AVIF and camera RAW files, subject selection, reading text in pictures and spell checking work on macOS.

## For AI agents

The app contains a command line that also serves MCP over standard input and output.

```bash
# macOS
claude mcp add --scope user hyperseven-design "--" "/Applications/HyperSeven Design.app/Contents/MacOS/hyperseven-design" mcp
# Linux (Node.js 18 or later)
claude mcp add --scope user hyperseven-design "--" npx -y hyperseven-design mcp
```

```powershell
# Windows, in PowerShell
claude mcp add --scope user hyperseven-design "--" "$env:LOCALAPPDATA\Programs\HyperSeven Design\hyperseven-design.exe" mcp
```

```json
{ "mcpServers": { "hyperseven-design": {
  "command": "/Applications/HyperSeven Design.app/Contents/MacOS/hyperseven-design", "args": ["mcp"] } } }
```

End with `mcp --app` to work in the document you have open. On Linux without Node.js, unpack the archive and use the path of `hyperseven-design`. Installation, a first poster and the rules are in the [guide](https://hypersevenlabs.com/design/agents.md).

## Terms and notices

This repository holds the releases, not the source. Use of the app follows the [terms](https://hypersevenlabs.com/en/terms); what the app sends is in the [privacy policy](https://hypersevenlabs.com/en/privacy). Third-party licenses are listed in the app and in the Linux archives.

본 제품은 한글과컴퓨터의 한글 문서 파일(.hwp) 공개 문서를 참고하여 개발하였습니다.

File formats and product names belong to their owners. HyperSeven Labs is not affiliated with them.

Problems and ideas: [Issues](https://github.com/dongyoun/hyperseven-design/issues) or hypersevenlabs@gmail.com

© 2026–2027 HyperSeven Labs
