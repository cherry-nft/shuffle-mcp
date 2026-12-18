# Shuffle MCP

Turn a set of photos into a short video and automatically cross-post the approved result to Instagram, TikTok, YouTube and other connected social accounts. Use Shuffle from an AI assistant to review captions, choose accounts, publish immediately or schedule a post.

[Connect Shuffle](https://www.textshuffle.com/mcp) · [Plans](https://www.textshuffle.com/#plans) · [Support](mailto:support@dnftinc.com)

## Try it

Connect your social profiles in Shuffle first. Start by asking which profiles your assistant can see. Then try these requests one at a time.

> Show the social accounts connected to Shuffle. Do not change anything.

> Turn these photos of the finished kitchen into a 15-second vertical video. Write a caption about the new cabinets. Show me the draft and wait for my approval.

> Post the approved video and caption to the Instagram and TikTok accounts I chose. Confirm the account names with me first. Return the status for each destination.

Check results by destination before retrying. If a post is scheduled or still processing, check its status before asking the assistant to post again.

## Connect an assistant

Shuffle hosts the server. This repository contains configuration files and setup instructions. No local server, shell scripts, client secrets or API keys are included.

- **Remote MCP address** `https://app.addshuffle.com/api/v1/mcp`
- **Transport** Streamable HTTP
- **Authorization** OAuth 2.1 with PKCE and dynamic client registration

Open the sign-in link in your client, review the access it requests and approve only the permissions you want to grant. An unauthenticated request may return HTTP 401. Use the client’s sign-in flow to connect. Never put a password or access token in a prompt.

### Gemini CLI

Install from GitHub with `gemini extensions install https://github.com/cherry-nft/shuffle-mcp` and review the proposed connection. For a local copy, use `gemini extensions install .` from the repository folder. Use `gemini extensions list` to check the installation. Open Gemini CLI and use `/mcp auth shuffle` if prompted to authorize.

### Google Antigravity

Download or clone this repository. Run `agy plugin validate --strict .` and `agy plugin install .` from the repository folder. Use `agy plugin list` to confirm installation. To sign in, open `/plugin`, select Shuffle under Installed and choose **Sign in**.

### Kiro

Open the MCP configuration for the intended workspace. Merge the `shuffle` entry from [examples/mcp.json](./examples/mcp.json) into `mcpServers` in `.kiro/settings/mcp.json`. Keep your other servers. Connect and follow the authorization prompt. Leave tool auto-approval off if you want to review each action.

### Other clients

Add the remote MCP address in your client's connector settings. For clients that accept an `mcpServers` map with a `url` field, [examples/mcp.json](./examples/mcp.json) contains the entry for Shuffle. Merge just that entry into any existing configuration. Check your client’s documentation first.

## Permissions and cost

The permissions you approve determine which tools the assistant can use. A connected assistant may be able to see unpublished content, reply to messages, publish posts or spend credits. Give it explicit directions about when to stop for review. Connecting the server by itself does not publish anything.

Scheduling and publishing your own media are free. Generating new media uses Shuffle credits. Check the estimated cost and choose a budget before starting a generation job. To stop access, revoke the connection in Shuffle under **Settings → Connected agents** and remove it from your assistant.

## Service and support

Shuffle is operated by DNFT, Inc. For help, email [support@dnftinc.com](mailto:support@dnftinc.com) with the client name, version and a redacted error message. Leave out access tokens, private media and customer information.

[Privacy policy](https://www.textshuffle.com/privacy-policy) · [Terms of service](https://www.textshuffle.com/terms)

The MIT license in [LICENSE](./LICENSE) covers only the original JSON configuration files in this repository. The Shuffle name, logo, documentation and hosted service are excluded.
