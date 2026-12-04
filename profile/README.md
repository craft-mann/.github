<p align="center">
  <a href="https://www.craftmann.app">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/mark-on-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="./assets/mark-on-light.svg">
      <img alt="CraftMann — Well-made tools for people who make things." src="./assets/mark-on-dark.svg" width="128px">
    </picture>
  </a>
</p>

<p align="center">
  <a href="https://www.craftmann.app"><b>craftmann.app</b></a> ·
  <a href="#-the-apps">Apps</a> ·
  <a href="#-how-we-build">How we build</a> ·
  <a href="#-contributing">Contributing</a> ·
  <a href="#-security">Security</a>
</p>

---

**CraftMann** is an independent software studio that builds focused desktop apps. Each app does one job and does it properly. Each one is free and open source, keeps your files on your machine, and can be driven by you or by your AI agents through MCP and a CLI.

**CaptureMann** and **WiseMann** are out now, and more tools are on the workbench.

## 🧰 The apps

<table>
  <tr>
    <td width="96" align="center" valign="top">
      <a href="https://www.craftmann.app/capturemann"><img src="./assets/capturemann-light.svg" width="72" height="72" alt="CaptureMann icon"></a>
    </td>
    <td valign="top">
      <h3><a href="https://www.craftmann.app/capturemann">CaptureMann</a></h3>
      <p><b>Capture anything. Ship it anywhere.</b><br>
      Screenshots, screen recordings and audio recordings at your display's native resolution, with a webcam bubble, an editor, and local AI for transcripts, captions, speaker labels and meeting minutes that stay on your computer. Save to a local folder or Google Drive, publish to YouTube, or let your AI agents do it all over 90 MCP tools and a matching CLI.</p>
      <p>
        <img alt="Status" src="https://img.shields.io/badge/status-v0.3.9-3DD68C?style=flat-square&labelColor=161619">
        <img alt="Platforms" src="https://img.shields.io/badge/platforms-macOS%20%7C%20Windows%20%7C%20Linux-EDEDEF?style=flat-square&labelColor=161619">
        <img alt="License" src="https://img.shields.io/badge/license-Apache--2.0-F0B43C?style=flat-square&labelColor=161619">
        <img alt="MCP" src="https://img.shields.io/badge/MCP-ready-5B8CFF?style=flat-square&labelColor=161619">
        <img alt="CLI" src="https://img.shields.io/badge/CLI-ready-5B8CFF?style=flat-square&labelColor=161619">
      </p>
      <p>
        <a href="https://www.craftmann.app/capturemann/download"><b>Download</b></a> ·
        <a href="https://github.com/craft-mann/capturemann/releases/latest"><b>Releases</b></a> ·
        <a href="https://github.com/craft-mann/capturemann">Source</a> ·
        <a href="https://www.craftmann.app/capturemann">Project Site</a> ·
        <a href="https://github.com/craft-mann/capturemann/issues">Issues</a>
      </p>
      <p><sub>One app for <b>macOS 13+</b> (Apple Silicon and Intel; signed and notarized), <b>Windows 11</b> (x64; the files are not signed yet, so SmartScreen warns) and <b>Linux</b> (Ubuntu 24.04+, x86_64 and aarch64).</sub></p>
    </td>
  </tr>
  <tr>
    <td width="96" align="center" valign="top">
      <a href="https://www.craftmann.app/wisemann/"><img src="./assets/wisemann.svg" width="72" height="72" alt="WiseMann icon"></a>
    </td>
    <td valign="top">
      <h3><a href="https://www.craftmann.app/wisemann/">WiseMann</a></h3>
      <p><b>Ask your documents. Every answer shows its source.</b><br>
      Reads the folders on your Mac, such as contracts, policies and minutes, and answers in plain words with the page each answer came from, or says "not found". Ask from anywhere with ⌥ Space, compare clauses side by side, export with citations, and work in English or Tiếng Việt using a local AI model. PDF, Word, Excel, PowerPoint, Markdown, text, HTML and email files stay on your computer, and AI agents can use it through MCP and a CLI.</p>
      <p>
        <img alt="Status" src="https://img.shields.io/badge/status-v0.2.0-3DD68C?style=flat-square&labelColor=161619">
        <img alt="Platforms" src="https://img.shields.io/badge/platforms-macOS-EDEDEF?style=flat-square&labelColor=161619">
        <img alt="License" src="https://img.shields.io/badge/license-Apache--2.0-F0B43C?style=flat-square&labelColor=161619">
        <img alt="MCP" src="https://img.shields.io/badge/MCP-ready-5B8CFF?style=flat-square&labelColor=161619">
        <img alt="CLI" src="https://img.shields.io/badge/CLI-ready-5B8CFF?style=flat-square&labelColor=161619">
      </p>
      <p>
        <a href="https://github.com/craft-mann/wisemann/releases/tag/v0.2.0"><b>Download</b></a> ·
        <a href="https://github.com/craft-mann/wisemann/releases/latest"><b>Releases</b></a> ·
        <a href="https://github.com/craft-mann/wisemann">Source</a> ·
        <a href="https://www.craftmann.app/wisemann/">Project Site</a> ·
        <a href="https://github.com/craft-mann/wisemann/issues">Issues</a>
      </p>
      <p><sub>For <b>Mac with Apple silicon</b>, <b>macOS 14+</b>. Signed and notarized. Works offline after a one-time model download. Also via Homebrew: <code>brew install --cask craft-mann/tap/wisemann</code>.</sub></p>
    </td>
  </tr>
  <tr>
    <td width="96" align="center" valign="top">🔜</td>
    <td valign="top">
      <h3>Next app: on the workbench</h3>
      <p>Have a tool you wish existed? <a href="https://github.com/craft-mann/capturemann/issues">Tell us</a>. Watch this org or follow <a href="https://www.craftmann.app">craftmann.app</a> to hear when it ships.</p>
    </td>
  </tr>
</table>

## 🪵 How we build

| | Principle | What it means |
|---|---|---|
| **1** | **One job, done properly** | Each app solves one problem end to end instead of doing everything halfway. |
| **2** | **Your files, your machine** | Local first. The cloud is somewhere you choose to send things, not where they live. |
| **3** | **Made for humans and agents** | A good interface for you, and an MCP server and CLI for your AI agents and scripts. |
| **4** | **Free, no strings** | No account, no watermark, no subscription. |
| **5** | **Built in the open** | Source you can read, fork and improve, under Apache-2.0. |

## 🤖 Agent-ready by design

Every CraftMann app exposes its features as **MCP tools** and **CLI commands**, so you can run them yourself, script them, or let an AI assistant use them for you. Apps ask before doing anything sensitive, such as saving to the cloud or publishing.

Example: connect CaptureMann to an MCP-compatible client.

```json
{
  "mcpServers": {
    "capturemann": {
      "command": "/Applications/CaptureMann.app/Contents/MacOS/capturemann",
      "args": ["mcp"]
    }
  }
}
```

Then ask your agent something like *"Record a 30-second demo of the settings page and upload it unlisted."* See each app's README for its full tool list.

## 🤝 Contributing

Contributions are welcome: bug reports, feature ideas, docs, translations and code.

1. **Find something to work on.** Browse open issues in the app's repo, or open a new one to discuss an idea before writing code.
2. **Read the guide.** Each repo has a `CONTRIBUTING.md` with build steps and conventions.
3. **Open a pull request.** Keep it focused, describe the *why*, and link the issue.

New here? Look for issues labelled `good first issue`.

## 🔒 Security

Please **don't** report security vulnerabilities in public issues. Use GitHub's [private vulnerability reporting](https://docs.github.com/en/code-security/how-tos/report-and-fix-vulnerabilities/report-privately) on the affected repository (**Security → Report a vulnerability**). Ordinary bugs and hardening ideas that are safe to discuss in public go in a normal GitHub issue. We'll acknowledge your report and keep you updated while we fix it.

## 🎨 Brand

The CraftMann mark is the **Tool Rack M**: three bars like tools hanging on a workshop rack. Each app has its own symbol and color on a shared dark icon tile. If you're writing about CraftMann or one of its apps, please use the official assets rather than recreating them: [brand kit](https://github.com/craft-mann/.github/tree/main/profile/assets) · [craftmann.app](https://www.craftmann.app).

## 📬 Stay in touch

- 🌐 Website: [craftmann.app](https://www.craftmann.app)
- 🐙 GitHub: watch the repos you care about for release notifications
- 🤗 Hugging Face: [huggingface.co/craftmann](https://huggingface.co/craftmann), model files for CaptureMann's local AI
- 💼 Contact: [LinkedIn, CraftMann](https://www.linkedin.com/company/craftmann)

---

<p align="center">
  <sub>Made with care by CraftMann · Apps are open source under their own licenses (CaptureMann and WiseMann: Apache-2.0)</sub>
</p>
