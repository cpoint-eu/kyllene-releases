# Manage Hermes in Kyllene

Everything you would otherwise do in Hermes' terminal or its web dashboard (skills, MCP servers, plugins, cron
jobs, profiles, keys, the password vault, memory, logs, hooks, webhooks, messaging channels, config) is in the
**Hermes** window.

Open it with the sliders icon in the top bar, `Ctrl+Shift+H`, the top menu **Hermes**, or the palette (`Ctrl+K`,
every tab has its own entry). The window works on the **same data** as the Hermes dashboard and terminal: a change
here applies to every Hermes window, and a change made in the terminal shows up here.

Most tabs are a list on the left and the detail of the selected item on the right. Where Hermes has a catalog, a
switch at the top flips between what you have (*Installed* / *Connected*) and what you can add (*Catalog*).

**Whose settings?** Hermes keeps skills, keys, models, memory and hooks per **profile** (an agent). Tabs that work
per profile have a **Hermes** button at the top: it shows whose data you see and lets you switch to another agent.

**Secrets** (API keys, tokens) you type in this window go straight into Hermes' `.env` through Hermes itself, in
masked fields. Kyllene never keeps them and never shows them again, only Hermes' short preview (`sk-…a1b2`).

**Tabs:** [Skills](#skills) · [Download skills](#download-skills) · [MCP servers](#mcp-servers) ·
[Plugins](#plugins) · [Cron jobs](#cron-jobs) · [Profiles](#profiles) · [Models & providers](#models--providers) ·
[Keys](#keys) · [Password vault](#password-vault) · [Memory](#memory) · [Logs](#logs) · [System](#system) · [Config](#config) · [Hooks](#hooks) ·
[Channels](#channels) · [Webhooks](#webhooks) · [Statistics](#statistics) · [Achievements](#achievements) ·
[Documentation](#documentation)

## Skills

Skills are Hermes' procedural memory: a `SKILL.md` with instructions it loads when a task matches.

- The list is grouped by category, with a search, a filter by **origin** (*Built-in*, *Own* = written by the agent
  or by you, *External folder*, *From the hub*) and **Only switched off**. The switch in each row turns a skill off
  or on for this profile.
- The detail shows the origin, category, how often it was used, its folder, the description and the full text
  (**Source** flips between the formatted text and the raw `SKILL.md`). Own skills can be edited and deleted;
  built-in ones only switched off (a Hermes update would overwrite an edit).
- **New skill**: *Name*, *Category*, *When to use it* (one line starting with "Use when …"; Hermes decides from it
  when to load the skill) and *Instructions*.
- The **lock** in a skill's row (*Lock skill* / *Unlock skill*) protects it: a locked skill is neither changed nor
  archived by the agent or the curator, stays usable, and you can still edit it yourself.
- **Skill settings** (the gear next to the search, palette *Hermes › Skills › Skill settings (description length)*):
  **Description length in the skill list**, how many characters of each skill's description the model sees in the
  list of available skills (60–1024, **Default (60)**). A longer description helps the model pick the right skill but
  takes more tokens in every request. It applies to the profile's new conversations.

## Download skills

The Skills Hub: skills other people and Nous Research published.

- **Recommended** (Hermes' picks from all hub sources), **Official catalog** (every optional skill shipped with
  Hermes, by category), or search the hub by a word (*pdf*, *calendar*).
- The detail shows the source, its trust level and a **safety check** with every finding (for example "pip install
  without version pinning", with the file and line) and the full text, **before** you install.
- **Install** downloads the skill into this computer's Hermes; **Update skills** updates every skill installed from
  the hub.

## MCP servers

MCP servers give Hermes new tools (GitLab, Notion, a database, your own service).

![Hermes › MCP servers › Tools](../media/docs/hermes-mcp-tools.webp)

- **Connected**: your servers with their type (*stdio* = a local program, *http* = remote), a switch and their
  **Status**, what Hermes' gateway is doing with the server right now: *Connected* (with its number of tools),
  *Connecting*, *Did not connect* (**Test connection** shows why), *Not connected* (a conversation that uses it
  connects it), *Off* or *Needs sign-in*. A server that needs sign-in has **Log in** right in its row.
- Changes apply without restarting the gateway: adding, removing, switching, editing a server and choosing its
  tools apply right away in open conversations when you confirm it below the server, otherwise Hermes picks them up
  within a minute.
- Servers a **plugin** brings are marked *plugin*: you can switch them on or off and choose their tools here; their
  connection is set by the plugin.
- **Add server**: *Name*, *Type* (*Remote (URL)* with an address, or *Local program* with a command),
  *Environment variables* (one `NAME=value` per line; keys go to `.env`) and *Login* (*No login*; *API key in header*, a token sent with every request and stored in `.env`; or *OAuth login*,
  where Hermes opens a browser once and you approve access).
- **Catalog**: servers from the official **MCP Registry** (Hermes 1.0 has no catalog of its own). Search it, **Load
  more**, and see from the badges how each server runs (*remote (URL)*, *npm*, *PyPI*, *Docker*) and whether its
  publisher is *official* (the namespace matches its website or repository). The detail shows the publisher, website,
  source code, version and exactly what would run: the command on this computer, or the address Hermes connects to.
  Anyone can publish in the registry and nobody reviews it, so install only what you trust. **Install…** asks which
  way to run it (*Run as*) and for the **Values the server needs** (secrets go to Hermes' `.env`) and adds the server
  as untrusted: Hermes asks before every one of its tools, read-only ones too. An installed server is marked
  *Installed*. When the registry cannot be loaded, the list saved last time is shown; when nothing matches, **Add
  server** adds it by hand.
- **Log in** / **Log out** (OAuth servers): **Log out** (it asks first) deletes Hermes' stored sign-in, like `hermes
  mcp logout`; the server stays configured and needs **Log in** again. When the running gateway still has the server
  connected, Kyllene offers to switch it off and disconnect it.
- **Test connection** connects, lists the tools and disconnects.
- **Tools**: choose which of the server's tools Hermes may use. Each tool shows its description and roughly how
  many tokens its definition costs in every request, so switching off tools you never use makes every turn cheaper.
  *Allow new server tools automatically*, *Resources* and *Prompts* decide what else the server may add.
- **Activate in open conversations** connects a new server in conversations that are already open, without
  restarting them (Hermes otherwise picks it up only in new conversations).
- **Edit** › **Ask before every tool (untrusted server)**: Hermes asks for approval even for read-only tools; servers
  installed from the MCP Registry start this way. Under **Advanced**: **Use the older MCP protocol (legacy)**, for a
  server that should ask you to fill in a form but none appears (Hermes 1.0 shows such forms only over the older
  protocol). An old connection timeout, which Hermes no longer supports, shows there as deprecated and can be removed.
- **Prices and spend limit** (in a server's **Edit**) are for paid tools: a price per tool
  (a number or a range `min-max`; **Load the server's tools** offers their names), a **Spend limit per chat** and
  the **Price unit** (empty = credits). Hermes shows the price when it asks for approval and, once a chat would go
  over the limit, asks before every further paid call, even on a trusted server. The prices are your own estimates,
  not the provider's bill. When Hermes cannot read the prices saved for a server, it does not start that server;
  the editor says so and saving there repairs them.

## Plugins

- **Installed**: your own plugins and Hermes' built-in ones, with a switch each. A plugin marked *not activated*
  is installed but off.
- **Providers** at the top: the active **memory provider** (set up in [Memory](#memory)) and the **context
  engine** (how long conversations are compressed). Both are chosen when a conversation starts, so a change applies
  to new conversations.
- **Catalog**: plugins you can install, with **Official only** (maintained by Nous Research) and **Desktop too**
  (plugins for the official Hermes Desktop app, which do nothing in Kyllene and are hidden by default).
- A plugin with settings or its own MCP server shows them in its detail; **Activate in open conversations** connects
  it in conversations that are already open.
- **Settings** on a plugin's row (palette *Plugin settings*) edits the same settings as
  `hermes plugins config`: the plugin's own fields and the `.env` variables it needs, with where to get them. A plugin
  that does not describe its settings gets a JSON / YAML field; hidden values stay as they are unless you type a new
  one. Changes apply to new conversations.
- **Update all** (under *Installed*) updates every user plugin, like `hermes plugins update`, and sums up what was
  updated; a plugin whose update needs your confirmation is left for you to update on its own.
- **Automatic plugin updates** (in the *Providers* row): *Update plugins automatically* and *Check every N hours*.
  Hermes checks in the background and installs updates that pass its security scan; ones that need your approval
  wait. It applies to all plugins of the agent.

## Cron jobs

A cron job sends Hermes a prompt on a schedule (a morning brief every day at 7:00, a mail watch every 30 minutes)
and delivers the answer where you choose. Jobs are run by the Hermes **gateway**; the top line shows on which Hermes
(this computer or a [server](settings.md#servers)) and whether its scheduler is running.

![Hermes › Cron jobs › From template](../media/docs/hermes-cron-templates.webp)

- **From template**: Hermes' templates (Morning brief, Mail watch, Weekly review, Reminder, Drink and move…) and
  **My templates** (jobs you saved with *Save as template*, on every computer). The result is an ordinary job you
  can edit.
- **New job**:

| Field | What it does |
|---|---|
| **Agent / Script** | *Agent*: a model runs the prompt on every run (costs tokens). *Script*: Hermes runs a script from its scripts folder without any model; its output is the result. |
| **Name**, **What should Hermes do** | Each run is a new conversation without context, so write the prompt so it stands on its own. |
| **Schedule** | A cron expression (`0 7 * * *`), an interval (`every 30m`), weekly (`every monday 9am`) or one-off (`in 2h`, `2026-11-01T09:00`); the chips fill in common ones. |
| **Deliver to** | *Only save (no message)*, a connected messaging platform ([Channels](#channels)), *Cron results in Kyllene* (agent jobs; see [Cron results](#cron-results)) or a *Room*: the result is posted into one of your [rooms](features.md#agents-rooms-and-delegated-agents) as one message labelled with the job's name, and the agents there answer only when it @mentions them. |
| **Message header** | *Profile default*, *On* (Hermes' heading „Cronjob Response: …“ and a footer on how to manage the job) or *Off* (only the result, clean to read). Applies to this job only. |
| **New thread for every run** | Only for a job created in a Telegram topic: on, every run opens a new topic instead of posting into the same one. A profile setting: it applies to every such job from its next run on. |
| **Skills**, **Model**, **Thinking** | What the run loads and which model runs it (empty = Hermes' default). A job pinned to a model that has a newer version shows *old model* *↑ newer: model* in its detail, with **Replace** ([newer model versions](settings.md#newer-model-versions)). |
| **Run the agent** | *Always*, *When a script changes* or *When a URL changes*: the cheap check runs on schedule without a model and the agent runs only once the output changes. The cheapest way to watch something. |
| **Folder**, **Runs** | The working folder of the run, and how many runs before the job stops (empty = keep running). |
| **Missed runs** | What happens with runs missed while the computer was off: *Default* (Hermes decides: a repeating job usually runs once, a one-time job is skipped), *Run once* (one run for all it missed, then back to the schedule) or *Skip* (wait for the next scheduled time). |
| **Create paused** | Create it switched off. |

- The list says where each job writes (*→ Telegram*, *→ Room …*).
- A job's detail has **Run now**, **Edit**, **Save as template**, **Delete** and its **History**; a click on a run
  opens its output in the right panel. While a run is going on, **Stop** ends it (it asks first); the schedule stays
  and the next run starts as planned. *Stop* is also under a running cron job on the
  [Timeline](features.md#overview-today-and-timeline).

### Cron results

Jobs that deliver to **Cron results in Kyllene** land in the **Cron results** window: every
run with its job, time, a short preview and an *Unread* mark. Open it with the clock button next to the bell (it
shows the unread count and appears once there are results), **Cron results** in a job's detail (only that job's
runs), or the palette *Cron results*.

- **Continue** opens the result: what you write under it starts a new conversation that continues from it (Hermes
  keeps the result itself read-only). Once a conversation continues a result, the row is marked *continued* and
  **Continue** opens that conversation; **Result** then opens the run itself. Attachments go into the new
  conversation after the first message.
- **Mark read** / **Mark unread**; **Job** opens the job.

## Profiles

Every Hermes profile is an **agent** with its own model, personality, memory, skills and keys.

- The list shows each profile with its model and description, grouped by your categories (**Category actions**).
- **New profile** is a short wizard: *Basics* (name, description, model, start from a fresh profile or a copy,
  take over the keys), then *MCP servers*, *Skills*, *Channels*, *Variables* and a *Summary*. The description
  matters: Hermes uses it to decide which profile gets a Kanban task.
- The detail: the model (changeable), its own **Thinking** level (how hard its model thinks in its new conversations;
  **Hermes default** removes it, and the agent then runs on Hermes' default level, not on the one in
  [Settings › Models](settings.md#models)), whether its gateway runs, its folder, description, **Personality**
  (`SOUL.md`, who the agent is and how it talks), its skills and tool sets with switches, and its own variables
  (`.env`). Changes apply to the profile's new conversations.
- **Sync** › **Sync with other devices** (every agent but the default one; on by default): off keeps the agent only on
  this computer, and changes no longer reach your other computers (a copy they already have stays there and stops
  changing). The **New profile** wizard has the same switch. See [Sync between computers](sync.md#keep-a-project-or-agent-on-one-computer).
- **Newer model versions**: a profile whose model has a newer version shows *old model* *↑ newer: model* in the list
  and in its detail; one click (the label or **Replace**) switches it, **Undo** puts the old model back, **Keep this
  version** keeps it. **Update agent models (n)** above the list switches many agents at once (main, backup,
  delegation and cron job models), also from the palette (*Update agent models*). A profile whose model another
  configuration sets is marked *model set elsewhere* instead. Details: [Settings › Models › Newer model
  versions](settings.md#newer-model-versions).
- **Export** saves a profile to an archive (choose settings, skills, memory, cron jobs, code); secret values are
  never put in. **Import** creates a profile from such an archive or from `hermes profile export`.
- **Agent detail** opens the agent's own window (look, skills, memory, cron, groups); its **Basics** tab has the same
  model, **Thinking** and personality. **Open in a new window** in its header moves it into a window of its own;
  there, changing the model and an AI picture are done in the main window.

## Models & providers

Who Hermes can talk to, and which model does what.

![Hermes › Models & providers](../media/docs/hermes-models.webp)

- **Providers**: every provider Hermes knows, connected ones first (*Connected only* hides the rest). Sign in with
  an account (ChatGPT/Codex, Nous Portal…) or paste an API key; *Provider's guide* explains where to get one. A
  connected provider shows its models, its keys **in rotation** (Hermes tries them in order and switches when one
  hits a limit or fails; *Try again* clears an error, the arrows change the order) and *Remove*.
- **Helper tasks**: which model does the side work (image reading, context compression, conversation titles, smart
  approvals, the review after a turn, Kanban task splitting…). *auto* = the main model; give cheap work a cheaper
  model here.
- **Endpoints**: your own OpenAI-compatible server, such as a local LM Studio, Ollama or vLLM, or a company proxy.
- **MoA** (Mixture of Agents): presets where several reference models answer at once and an aggregator merges
  their answers, with temperatures and a time limit.
- **Subagents** (palette *Hermes › Models & providers › Subagents*): how the agent hands tasks to delegated
  sub-agents. **Delegation mode**: *Default* (every subagent runs on the subagent model, otherwise on the parent's),
  *By model* (the agent picks one of your **Model routes**, such as *fast* or *deep*, by its description), *By
  profile* (each subagent runs as one of the listed **Profile routes**, with that profile's model, skills, keys and
  `SOUL.md`; list only profiles you trust with that) or *Plugin* (another delegation plugin decides). **New route**
  adds a route with *Name*, *Model*, *Thinking* and *Description*. Routes by model and by profile come with the
  `advanced-delegation` plugin ([Plugins](#plugins)). The mode applies from the next conversation.
  **Resume subagents automatically after a crash** (off by default): Hermes resumes a subagent that stopped on a
  failure and lets it carry on with its task, without you, so it spends tokens. **Subagent step limit**: how many
  steps one subagent may take before it stops (empty = no limit). Both apply to the next subagents.
  A model route on an older model version shows *old model* *↑ newer: model* with **Replace**
  ([newer model versions](settings.md#newer-model-versions)).

The main and backup model for new conversations are set in [Settings › Models](settings.md#models).

## Keys

Every variable in Hermes' `.env`, grouped (*Model providers*, *Tools*, …) with what each is for. **Only set** shows
the ones with a value, **Advanced** adds base-URL overrides and debug switches. A key's detail sets a new value or
**Remove**s it (also from Hermes' credential pool). **Add key** stores your own variable, for example a token a
skill or MCP server needs.

## Password vault

Hermes' own password vault: logins, payment cards and addresses, encrypted on this computer. The agent's browser
fills them into pages without the model ever seeing them. The **Hermes** button at the top switches to another
agent's vault.

- **Saved items**: each with its kind, name, web address, username, where it is stored and when it was added.
  Passwords, card details and authenticator keys are never shown, only whether they are there. **Delete** removes an
  item from the vault for good (it asks first).
- **Edit** (items in Hermes' own vault): change the *Name*, the *Web address* and, for a login, set a **New password**
  (empty keeps the saved one); **Save changes**.
- **Add**: a *Login* (web address, username or email, password, optional authenticator key for 2FA), a *Payment
  card* or an *Address*; secrets are typed into masked fields and go straight to Hermes. Hermes fills a login only
  into pages of its web address.
- **Login sources**: Hermes' vault (always on) and the password managers Hermes can read logins from. Switch one on
  (*Use this password manager*) and unlock it with its master password (the **Unlocked** switch): the password goes
  straight to the manager's command-line tool and is not stored anywhere; Hermes keeps only the session. Logins of a
  locked manager are not listed. A manager whose tool is not installed says so.
- **Lock all** (shown while a password manager is unlocked) locks every unlocked one.

When the vault key cannot be found, the system keychain is locked or Hermes is too old, the tab says so in plain
words and leaves the saved items untouched.

## Memory

What Hermes remembers between conversations. It reads both lists at the start of every conversation.

- **Agent's notes** (`MEMORY.md`) and **About you** (`USER.md`), each entry with **Edit** and **Delete**, plus
  **Add an entry**. The counter shows how full each list is (Hermes has a size limit).
- **External memory**: a memory provider on top of the built-in lists (from a plugin). Hermes refuses a provider
  that is not ready; new conversations pick up the change.
- The **Hermes** button at the top switches to another agent's memory.

## Logs

Hermes' logs: the file (`agent.log`, gateway…), minimum level, one part of Hermes, how many lines, a search, and
**Follow** to keep reading new lines. The first place to look when something does not work.

## System

- **Hermes**: version, whether an update is available (with what it would bring), how it was installed, the config
  version, its home folder. **Update** runs `hermes update`, **Check** looks for a new version, **Doctor** runs
  `hermes doctor` (config, keys, dependencies, services).
- **Gateway**: state, mode, running sessions, health. The gateway serves Kyllene's conversations, cron jobs, Kanban
  tasks and messaging bots. **Restart gateway** (`hermes gateway restart`) disconnects the bots for a moment. When Hermes was updated but the gateway still runs the previous version, Kyllene
  warns (*Hermes is running old code*) and offers **Restart…**; until you restart it, some actions such as switching
  models can fail.
- **Computer**: machine, CPU, memory, disk, uptime, Python.

While **Update** runs, a progress bar above the log shows the current step (downloading, dependencies, building,
skills, settings) and the latest line of the output.

On Windows **Update** closes Kyllene: Hermes cannot be updated while Kyllene runs, so a small script updates it
and starts Kyllene again (a few minutes). A small *Hermes Agent update* window shows the progress meanwhile; if the
update fails, it shows the error code and where the log is. The bell then says whether it worked.

**Update** and **Restart gateway** do not interrupt running work: they wait until it finishes (*Waiting for running
work to finish (2)…*, with what it is: a conversation, a scheduled job, a subagent, a process, and whether it waits
for your answer) and then carry on by themselves. **Stop all** interrupts that work now (it asks first; unfinished
answers stay unfinished). The same wait shows in Kyllene's update window when it updates Hermes.

**Update**, **Doctor** and **Restart gateway** run one at a time, with a live log. When you close the window while one
runs and open it again, it shows that action and its log; another one cannot start until it ends. The same holds for
**Update Hermes and Kyllene** in Kyllene's update window: while Hermes management runs an action, it says so and points here.

**Open in a new window** in the header of the *System* tab (or `Ctrl+K` › *Hermes › System in a new window…*) moves
the tab into a window of its own, for example to watch a long update. The *System* tab in the main window then only
offers **Show the window**. ✕ closes only the window and the action goes on; when it ends, the bell says *Hermes ›
System: done* (or *failed*). **Back to the main window** in the window's header returns it.

Kyllene checks itself after every Hermes update and tells you if something it uses changed. The Hermes versions a
Kyllene release was tested with are in [Settings › About](settings.md#about). In the released app a newer Hermes does
not ring the bell: Kyllene updates Hermes together with its own update once a release is tested with it (updating by
hand may break something). The *System* tab still shows that a newer Hermes exists, and **Update** stays available.

## Config

All of Hermes' `config.yaml`. **Form** lists every setting by section (General, Agent, Terminal, Display, Voice,
Text to speech, Speech to text, Memory, Security…) with Hermes' own description; **Changed** shows only what you
set yourself. **Text** edits the YAML directly. Only changed values are written; the rest of the file stays as it is.

## Hooks

Scripts Hermes runs when something happens. A hook runs on your computer with your rights, so add only scripts you
know.

- **Shell**: a command for an event (`post_tool_call`, `on_session_end`…), optionally only for some tools (a regex
  such as `terminal|write_file`), with a timeout. Hermes runs a hook only after you **approve** it once (*Approve
  now* in the form). **Try it** fires it with a sample event; **Check hooks** runs `hermes hooks doctor`.
- **Gateway**: Python hooks in `~/.hermes/hooks` that react to gateway events (`agent:start`, `agent:end`…); a broken
  one shows why.
- **Outbound webhooks**: send Hermes' events to your URL (signed or not).

## Channels

Messaging platforms Hermes can be reached through (Hermes calls this the gateway): Discord, Telegram, Slack, e-mail,
Matrix, WhatsApp, Signal and more than twenty others.

![Hermes › Channels](../media/docs/hermes-channels.webp)

- Each channel shows its state and a switch. The detail has the setup fields (tokens, allowed users) with a link to
  where you get them, **Save** and **Check** (asks Hermes whether it is connected).
- **People**: users waiting for approval (**Approve**) and approved ones (**Revoke**).
- Threads of Hermes' bots on this computer or on a server show up under **Gateway** in the left menu (the last 30
  days; search finds older ones). They open as normal conversations, and what you write there goes to the channel
  too.

## Webhooks

Let other services (GitLab, GitHub, n8n…) wake Hermes with an HTTP call. Webhooks are off until you **Switch on**
(this restarts the gateway). **New webhook**: *Name*, *Events* to accept, *What should Hermes do* (`{placeholders}`
take values from the payload; empty = the raw payload goes to the agent), where the answer goes and which skills it
loads. The detail shows the address to give the other service, its signature secret and **Send a test**.

## Statistics

Conversations, model calls, tokens and the estimated price over 7, 30 or 90 days; tokens per day; usage per model,
the most used tools and skills, and what the helper tasks cost. Kyllene's own **Overview** has more (per agent, per
project, limits).

## Achievements

Hermes' achievements (tool chains, debugging, autonomy…) with tiers and progress. **Rescan** scans your
conversations again; **New achievement** creates your own (see
[Settings › Widgets](settings.md#widgets) › Custom achievements).

## Documentation

Hermes' own documentation, readable and searchable inside the app; **Open online** opens the same page on
hermes-agent.nousresearch.com.
