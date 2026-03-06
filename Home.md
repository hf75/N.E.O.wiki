# N.E.O. — Native Executable Orchestrator

**AI-powered tool builder** — describe what you need in natural language, and N.E.O. generates, compiles, and runs it in real time.

Think of it as Claude Artifacts or ChatGPT Canvas — but for native .NET desktop apps with a real GUI (WPF or Avalonia), running locally on your machine.

## What is N.E.O.?

N.E.O. is a .NET desktop application that lets you create small, ready-to-use utility programs and tools through natural language prompts. Need a quick file renamer, a JSON viewer, a color picker, or a custom calculator? Just describe it — N.E.O. uses AI (Claude, ChatGPT, Gemini, or local models) to generate C# code, compiles it at runtime using Roslyn, and displays the result in a child process — all in seconds. The apps you create are immediately usable and can be exported as standalone executables.

## Quick Links

- [[Getting Started]] — Install, configure, run
- [[Features Overview]] — All features at a glance
- [[Designer Mode]] — Click-to-edit visual editing
- [[Export and Import]] — Save and share your creations
- [[Settings and Configuration]] — AI providers, frameworks, options
- [[Keyboard Shortcuts]] — All shortcuts in one place
- [[Troubleshooting]] — Common issues and solutions

## How It Works

```
You type a prompt
    → AI generates C# code
        → Roslyn compiles it to a DLL
            → DLL is streamed to a child process
                → Your app appears in real time
```

Each iteration builds on the previous one. Ask for changes, and the AI sends a patch — no full rewrite needed.

## Supported UI Frameworks

| Framework | Platform | Use Case |
|-----------|----------|----------|
| **WPF** (default) | Windows | Native Windows desktop UIs |
| **Avalonia** | Windows, Linux, macOS | Cross-platform desktop UIs |
| **React** (WebView2) | Windows | Web-based UIs with full React ecosystem |

## Supported AI Providers

| Provider | Requires | Key Variable |
|----------|----------|--------------|
| Anthropic Claude | API key | `ANTHROPIC_API_KEY` |
| OpenAI | API key | `OPENAI_API_KEY` |
| Google Gemini | API key | `GEMINI_API_KEY` |
| Ollama | Local server | — |
| LM Studio | Local server | — |

## A Note on This Project

N.E.O. is a hobby project, born out of curiosity about what happens when you combine LLMs with runtime compilation. It is not a polished commercial product — expect rough edges, experimental features, and the occasional surprise. That said, it works, it's fun to play with, and contributions are welcome.
