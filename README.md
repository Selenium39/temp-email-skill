# temp-email-skill

A [Claude Code](https://claude.com/claude-code) plugin for managing temporary email addresses via the [chat-tempmail.com](https://chat-tempmail.com) API.

## Features

- Create/list/delete temporary email addresses
- Read inbox messages and message details
- Configure webhook push notifications
- Automatic pagination support

## Installation

```bash
/plugin install Selenium39/temp-email-skill
```

## Setup

Set your API key (get it from your [chat-tempmail.com](https://chat-tempmail.com) profile):

```bash
export TEMP_EMAIL_API_KEY="your-api-key"
```

## Usage

After installation, use the `/temp-email` command in Claude Code:

```
/temp-email create a new email
/temp-email check my inbox
/temp-email list my emails
/temp-email set up a webhook to https://example.com/hook
```

## License

MIT
