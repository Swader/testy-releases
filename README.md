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

## iPhone and iPad

The mobile beta is **by email invitation only**. [Sign up for early access](https://bitfalls.com/apps/testy#early-access). You'll need iOS or iPadOS 18 or later and your own Mac running Testy. The Mac app works on its own without Tailscale.

1. Install [TestFlight](https://apps.apple.com/app/testflight/id899247664) on your iPhone or iPad. Open the invitation from Apple on that device, accept it and install **Testy McTestface Mobile**.
2. [Download Testy for Mac](https://github.com/Swader/testy-releases/releases/latest), open it and set up a chat as described above.
3. Install [Tailscale](https://tailscale.com/download) on both devices. Sign in to the same private network and connect both devices.
4. On your Mac, choose **Testy McTestface → Remote…**. Click **Set Up Tailscale…** if shown. Then choose **Pair iPhone or iPad**.
5. In Testy on your phone or tablet, tap **Connect to your Mac → Scan QR code**. Scan the code on the Mac and tap **Connect** within 10 minutes. You can paste the pairing link instead. Use a fresh code for each device.

**Keep the QR code and pairing link private.** They can grant control of Testy on your Mac. Never include them in a screenshot or feedback report.

After pairing, you can switch from Wi-Fi to cellular without pairing again. Keep the Mac awake, online and running Testy, with Tailscale connected on both devices. If the Mac is unreachable, check that Tailscale allows private HTTPS connections to it on port 8445. Don't open a public port on your router.

### Mobile privacy

Your phone sends requests to your paired Mac and stores local copies of tasks and drafts. The Mac runs the work and contacts the providers you choose. Apple handles TestFlight invitations, testing feedback and crash reports. Tailscale provides the private connection. Camera access is optional and is used to scan the pairing code.

If you opt into usage sharing, the mobile app sends the device type, app version, a random ID and tags for participating Macs to Bitfalls. These reports contain no chats, account names or pairing keys. They expire after 56 days. Preview the report or turn sharing off in **Connection** to stop future reports. For private feedback, use TestFlight rather than a public issue.

## Working with files

Start with a chat without a project folder. When you're ready to try project tools, use a folder you trust and back up your work. Tools and extensions can run shell commands and change files with your Mac account's permissions. The folder you select is **not** a security boundary.

## Updates and feedback

Get new builds from [Releases](https://github.com/Swader/testy-releases/releases). Download the Mac ZIP, not GitHub's automatic “Source code” archives. Those contain only this download page.

[Report a problem](https://github.com/Swader/testy-releases/issues) with your macOS version, Testy version and steps to reproduce it. Issues are public. Don't post credentials, private chats or raw logs.
