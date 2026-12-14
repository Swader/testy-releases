# Testy McTestface for Mac

Testy is a native Mac app for chatting with local and hosted AI models. You can compare answers in a room or give an agent a project to work on.

**Apple silicon (M1 or newer) · macOS Sonoma 14 or later**

[Download Testy for Mac](https://github.com/Swader/testy-releases/releases/download/v3.42.351/Testy-3.42.351-463-Mac-arm64.zip) · [All releases](https://github.com/Swader/testy-releases/releases)

**Before you open Testy:** It can use existing sign-ins to check account usage with your AI providers. It also checks for dependency updates. For skills it finds on your Mac, it may send repository names (including private ones) to GitHub and use your GitHub CLI sign-in. These checks can start before you set up a chat.

## Try a chat

1. Unzip the download, drag **Testy McTestface** to **Applications**, and open it. The app is signed with a Developer ID and notarized by Apple.
2. Select **New Chat**. For Codex, open **Tools & Skills… → Models**, select **OpenAI Codex**, then **Sign In** with your ChatGPT account. You don't need Ollama, Node.js or the Codex CLI.
3. Choose a model and send a message. For example: “Explain why the sky is blue in three sentences.”

You can also use **Model → Connect API…** with an OpenAI-compatible provider, or pick a local model you've installed in Ollama. Model weights and paid access aren't included. Hosted models receive the content you send, including attachments and any project context. Your provider's usage limits and charges apply.

## Working with files

Start with a chat without a project folder. When you're ready to try project tools, use a folder you trust and back up your work. Tools and extensions can run shell commands and change files with your Mac account's permissions. The folder you select is **not** a security boundary.

## Updates and feedback

Get new builds from [Releases](https://github.com/Swader/testy-releases/releases). Download the Mac ZIP, not GitHub's automatic “Source code” archives. Those contain only this download page.

[Report a problem](https://github.com/Swader/testy-releases/issues) with your macOS version, Testy version and steps to reproduce it. Issues are public. Don't post credentials, private chats or raw logs.
