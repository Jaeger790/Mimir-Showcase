# Mimir

**A local AI assistant built in Rust, with Qwen running on a 32 GB mini PC.**

I’m [Brad Rott](https://github.com/Jaeger790). I wanted an assistant that could work on my files and run tests without keeping my gaming PC on all day. Mimir runs its primary model on a small desktop computer. When I need a second opinion, I can bring a GPU workstation online.

![Mimir's Rust desktop exchanges requests and results with Qwen on a local mini PC. A GPU workstation can provide optional advice. The desktop executes tools.](assets/architecture.svg)

[See the test results](engineering-notes.md) · [Try a five-minute exercise](field-test/README.md)

## What happens when I ask for a script?

> Create a script that counts the lines in a text file. Run it on a sample and tell me where you saved it.

In early testing, I could sometimes get further by mentioning the workspace. I wondered whether the wording mattered. When I compared the requests under the same permissions, both received the same tools. In a fresh chat, **neither had file tools**.

That changed how I designed the desktop. The development build opens a visible working folder for fresh chats and shows which tools are available. Qwen can request an action, the desktop checks permission and runs it, and I can inspect the file, output and exit status. If a test fails, the result goes back to the model so it can propose a repair.

In a controlled check, **12 of 12** combinations of wording, context size and web settings produced a recorded write that matched the file on disk. The test supplied the model’s decisions. Measuring how often Qwen independently chooses the right action is the next experiment.

## How I run it

| Component | Role |
| --- | --- |
| Rust desktop · Linux and Windows | Holds the conversation, applies project permissions and records file changes and command results. |
| Dell mini PC · 32 GB RAM | Runs a quantized **Qwen3.6-35B-A3B** locally on the CPU. The model can answer directly, request tools or ask for advice. |
| Optional GPU workstation | Can review an implementation or suggest a test. The desktop retains control of file changes and commands. |

The same tools support interactive chat and longer objectives. Each objective has its own permissions and work history. The working folder sets the starting location for commands. Programs run with the desktop user’s permissions and can reach the network or other files.

## Try the idea with your own assistant

[Download a tiny inventory dataset and compare two prompts](field-test/README.md). The exercise checks whether an assistant can save a report, update it when the input changes and back up its answer with a file you can inspect. You can use any assistant with file tools.

**Project status** · Independent project in active development. This repository contains public documentation and evaluation materials. The Mimir application and its source code are private.
