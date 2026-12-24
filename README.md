# PiCode plugins

Plugins connect [PiCode](https://github.com/Tomas-Platero/PiCode) to other apps. Support in PiCode is still in development.

## The list

Each one uses the official server of its app. You sign in with your own account where the app asks, and nothing here holds a key. Not every sign-in has been tried yet; if one fails, please open an issue.

### Microsoft

| Plugin | What it does |
| --- | --- |
| [Microsoft Learn](plugins/microsoft-learn) | Search the official Microsoft documentation. |
| [Azure](plugins/azure) | Look into your Azure resources. Needs Node.js and the Azure CLI signed in. |

Outlook, Teams and OneDrive are not here: Microsoft only lets a registered app into them. Zapier reaches them in the meantime.

### Work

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
| [ClickUp](plugins/clickup) | See and update your ClickUp tasks. |
| [Miro](plugins/miro) | Read and draw on your Miro boards. |
| [Intercom](plugins/intercom) | Look up your Intercom conversations and contacts. |
| [Calendly](plugins/calendly) | See your Calendly meetings and event types. |
| [Dropbox](plugins/dropbox) | Find and read your Dropbox files. |
| [Coda](plugins/coda) | Read and edit your Coda docs. |
| [Basecamp](plugins/basecamp) | Work with your Basecamp projects and to-dos. |
| [Fireflies](plugins/fireflies) | Search your meeting transcripts in Fireflies. |
| [Granola](plugins/granola) | Search your meeting notes in Granola. |
| [Attio](plugins/attio) | Work with your contacts and deals in Attio. |
| [Close](plugins/close) | Work with your leads and deals in Close. |
| [Jotform](plugins/jotform) | Create forms and read their answers in Jotform. |
| [SurveyMonkey](plugins/surveymonkey) | Work with your surveys and their answers. |
| [Gamma](plugins/gamma) | Create presentations and documents in Gamma. |
| [Wix](plugins/wix) | Manage your Wix sites. |
| [Webflow](plugins/webflow) | Manage your Webflow sites. |
| [WordPress.com](plugins/wordpress) | Manage your WordPress.com sites and posts. |
| [Cloudinary](plugins/cloudinary) | Find and manage your images and videos in Cloudinary. |

### Development

| Plugin | What it does |
| --- | --- |
| [Sentry](plugins/sentry) | Look into the errors of your apps in Sentry. |
| [Supabase](plugins/supabase) | Work with your Supabase projects and databases. |
| [GitLab](plugins/gitlab) | Work with your GitLab issues and merge requests. |
| [Vercel](plugins/vercel) | Look into your Vercel projects and deployments. |
| [Netlify](plugins/netlify) | Work with your Netlify sites and deploys. |
| [Cloudflare](plugins/cloudflare) | Work with your Cloudflare Workers, storage and databases. |
| [Cloudflare Observability](plugins/cloudflare-observability) | Read the logs of your Cloudflare Workers. |
| [Cloudflare Docs](plugins/cloudflare-docs) | Search the Cloudflare documentation. |
| [Neon](plugins/neon) | Work with your Neon Postgres databases. |
| [Prisma](plugins/prisma) | Work with your Prisma Postgres databases. |
| [Railway](plugins/railway) | Work with your Railway projects. |
| [Postman](plugins/postman) | Work with your Postman collections and APIs. |
| [Buildkite](plugins/buildkite) | Look into your Buildkite pipelines and builds. |
| [Semgrep](plugins/semgrep) | Scan your code for security problems. |
| [Socket](plugins/socket) | Check how safe a package is before adding it. |
| [Resend](plugins/resend) | Send and check emails from your Resend account. |
| [Mux](plugins/mux) | Work with your videos in Mux. |
| [Sanity](plugins/sanity) | Read and edit your Sanity content. |
| [Contentful](plugins/contentful) | Read and edit your Contentful content. |
| [LaunchDarkly](plugins/launchdarkly) | See and change your feature flags. |
| [New Relic](plugins/newrelic) | Look into the health and errors of your apps in New Relic. |
| [PostHog](plugins/posthog) | Ask about your product analytics in PostHog. |
| [Amplitude](plugins/amplitude) | Ask about your product analytics in Amplitude. |
| [Mixpanel](plugins/mixpanel) | Ask about your product analytics in Mixpanel. |
| [Svelte](plugins/svelte) | Search the Svelte documentation and check your components. |

### Money

| Plugin | What it does |
| --- | --- |
| [Stripe](plugins/stripe) | Look up payments and customers in Stripe. |
| [PayPal](plugins/paypal) | Work with invoices and payments in PayPal. |

### Research and more

| Plugin | What it does |
| --- | --- |
| [Hugging Face](plugins/huggingface) | Search models, datasets and papers on Hugging Face. |
| [DeepWiki](plugins/deepwiki) | Ask how any public GitHub project works. |
| [Exa](plugins/exa) | Search the web with Exa. |
| [Tavily](plugins/tavily) | Search the web with Tavily. |
| [Apify](plugins/apify) | Collect data from websites with Apify. |
| [Globalping](plugins/globalping) | Check how a site responds from around the world. |
| [Kiwi.com](plugins/kiwi) | Search flights on Kiwi.com. |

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

### Apps you register

These services only let a registered app sign in. Each copy of PiCode uses the app its owner registers with the service.

| Plugin | What it does |
| --- | --- |
| [Asana](plugins/asana) | Work with your Asana tasks, projects and goals. |

GitHub, Slack, HubSpot and Box need a registered app too.

## Create your own

1. Copy `template/my-plugin` and rename the folder.
2. In `plugin.json`, set the name and description.
3. In `mcp.json`, set the address of your app's MCP server. A local program works too: `{ "type": "stdio", "command": "node", "args": ["server.js"] }`.
4. In `skills/`, rename the skill folder, set the same `name` inside `SKILL.md`, and explain how to use the app.
5. To use it only yourself, add the folder's full path to the `chat.pluginLocations` setting.
6. To add it to this list, open a pull request with your folder in `plugins/` and its entry in `marketplace.json`.

Not supported yet: hooks, commands, agents, SSE servers and settings that need `${...}` variables.
