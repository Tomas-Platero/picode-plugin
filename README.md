# PiCode plugins

Plugins connect [PiCode](https://github.com/Tomas-Platero/PiCode) to other apps. Support in PiCode is still in development.

## The list

| Plugin | What it does |
| --- | --- |
| [Notion](plugins/notion) | Search, read and write your Notion pages and databases. |
| [Todoist](plugins/todoist) | See, add and complete your Todoist tasks. |
| [Linear](plugins/linear) | Work with your Linear issues and projects. |
| [Atlassian (Jira and Confluence)](plugins/atlassian) | Work with Jira issues and Confluence pages. |
| [monday.com](plugins/monday) | See and update your monday.com boards. |
| [Airtable](plugins/airtable) | Read and edit your Airtable bases. |
| [Canva](plugins/canva) | Find and create designs in Canva. |
| [Zapier (Gmail, Calendar, Slack)](plugins/zapier) | Reach Gmail, Google Calendar, Slack and many more apps through your Zapier account. |
| [Sentry](plugins/sentry) | Look into the errors of your apps in Sentry. |
| [Supabase](plugins/supabase) | Work with your Supabase projects and databases. |

Each one uses the official server of its app. You sign in with your own account, and nothing here holds a key.

### Google

These use Google's own servers. Google only lets a registered app sign in, and PiCode is not registered for everyone yet, so they do not connect for now.

| Plugin | What it does |
| --- | --- |
| [Gmail](plugins/gmail) | Search and read your Gmail and prepare drafts. |
| [Google Calendar](plugins/google-calendar) | See your calendar and manage events. |
| [Google Drive](plugins/google-drive) | Find and read your files in Google Drive. |
| [Google Docs](plugins/google-docs) | Read and edit your Google Docs. |
| [Google Sheets](plugins/google-sheets) | Read and edit your Google Sheets. |
| [Google Slides](plugins/google-slides) | Read and edit your Google Slides. |
| [Google Chat](plugins/google-chat) | Read your Google Chat conversations and write messages. |
| [Google Tasks](plugins/google-tasks) | See and add your Google Tasks. |
| [Google Contacts](plugins/google-contacts) | Look up your contacts and your company directory. |

## Create your own

1. Copy `template/my-plugin` and rename the folder.
2. In `plugin.json`, set the name and description.
3. In `mcp.json`, set the address of your app's MCP server. A local program works too: `{ "type": "stdio", "command": "node", "args": ["server.js"] }`.
4. In `skills/`, rename the skill folder, set the same `name` inside `SKILL.md`, and explain how to use the app.
5. To use it only yourself, add the folder's full path to the `chat.pluginLocations` setting.
6. To add it to this list, open a pull request with your folder in `plugins/` and its entry in `marketplace.json`.

Not supported yet: hooks, commands, agents, SSE servers and settings that need `${...}` variables.
