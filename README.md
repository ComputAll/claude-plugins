# ComputAll plugins for Claude

## core-portal

Connects Claude to your ComputAll account, and teaches Claude how ComputAll fits together.

- **Reads** your jobs, a job's notes, people and boards.
- **Writes**, only after you confirm: a note on a job, a card on a board, an email **draft** on a job.
- **Never sends** email or texts. A draft waits on the job in ComputAll for you to review and send.
- You sign in with **your own ComputAll login**, and Claude can only see and do what you can, in the
  one company you choose when you connect.

Your company's administrator must turn on **Claude connector** for your company, and give your role
**MCP access**, first. Full instructions: https://app.computall.us/help/connect-claude

### Claude Code

```
/plugin marketplace add ComputAll/claude-plugins
/plugin install core-portal@computall
```

Then run `/mcp`, choose **computall**, and sign in. ComputAll asks you to confirm which company
Claude may act in.

### Claude.ai and Claude Desktop

Add the connector: **Settings → Connectors → Add custom connector**, URL
`https://app.computall.us/mcp`, and leave the OAuth fields empty. To add the know-how too, upload
`plugins/core-portal/skills/core-portal` as a skill (zip the folder).

## What's in here

Nothing secret: no keys, no customer data. The skill is guidance on using ComputAll's own tools, and
is public on purpose.

## License

MIT
