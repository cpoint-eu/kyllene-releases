# Everything in Kyllene

A catalog of what the app can do, by area: what each feature is for, where you find it, and the guide that explains
it in detail. Lost? Press `Ctrl+K` and type what you are looking for: the **command palette** runs every command
listed here (the names in *italics* below are exactly what the palette shows), and from two letters on it also
searches your conversations, tasklists, Kanban cards, project files and memory.

**Areas:** [Conversations](#conversations-and-the-thread) · [Activity](#activity) ·
[Writing a message](#the-message-box-and-commands) · [Attachments](#attachments) ·
[Prompt templates](#prompt-templates) · [Continue later](#continue-later-later) · [Bookmarks](#bookmarks-and-pins) ·
[Compare models](#compare-models) · [Choosing a model](#choosing-a-model) · [Windows and layout](#windows-and-layout) ·
[Dialogs in their own window](#dialogs-in-their-own-window) ·
[Left menu](#left-menu-and-navigation) · [Top menu](#top-menu) · [Palette and search](#palette-and-search) ·
[Overview](#overview-today-and-timeline) · [Projects](#projects) · [Kanban](#kanban) ·
[Agents and rooms](#agents-rooms-and-delegated-agents) · [Coding agents](#coding-agents) · [Widgets](#widgets) ·
[Voice](#voice) · [Quick capture](#quick-capture) · [Pet](#pet) · [Servers and Gateway](#servers-and-gateway) ·
[Safety](#safety-and-approvals) · [Notifications](#notifications-and-the-bell) · [Achievements](#achievements) ·
[Look](#appearance-and-themes) · [Sync and backups](#sync-backups-and-clean-up) · [Hermes](#managing-hermes) ·
[Updates and help](#updates-help-and-first-start)

How to read the tables: **Where** gives the path in the app (› = then click), the keyboard shortcut if there is one,
and the palette command. Every shortcut in one list: [Keyboard shortcuts](shortcuts.md).

## Conversations and the thread

A conversation is a chat with Hermes (or one of your [agents](#agents-rooms-and-delegated-agents)). Answers stream
live and render tables, Mermaid diagrams, charts and syntax-highlighted code.

| Feature | What it is for | Where |
|---|---|---|
| New conversation | Start a chat. Inside a project or an agent (left menu) it starts there, with that folder or agent. | **+** in the tab strip or the left menu, `Ctrl+N` / `Ctrl+T`, palette *New conversation*; with an agent: *New conversation with Builder* (one command per agent) |
| Close conversation | Close the tab; the conversation stays in the list and keeps running if it is working. | ✕ on the tab, `Ctrl+W`, palette *Close conversation* |
| All conversations | Every conversation without a project, by day, with search: open, rename, move, delete. | Left menu › *Conversations*, Top menu › Work › *Conversations*, palette *All conversations* |
| Rename | Give the conversation a title. | Double-click the tab, or the conversation's row in the left menu |
| Move to a project or agent | Put a conversation into a project (its folder and instructions apply) or hand it to another agent (its model, personality and skills continue it). | Click the project label on the tab, drag the conversation onto a project, or ⋯ *Conversation tools* › *Move to project…* |
| Delete conversation | Delete it from Hermes for good (asks first). | *Delete conversation* at the end of the bar under the message box, or the conversation's row in the left menu |
| Delete old conversations | Preview which old conversations would go, then delete them in one go. | Palette *Delete old conversations…*; automatic deletion: [Settings › Automatic deletion](settings.md#automatic-deletion), palette *Settings: automatic deletion* |
| Stop | Stop the running answer; *Stop all running conversations (3)* stops every busy conversation at once. Messages that were still queued are not sent after a stop: the queue strip says *Queue paused: 2* and offers *Continue queue* (send them one by one, as if you had not stopped) or *Discard*. | `Esc` in the message box, the stop button, the status bar; palette *Stop all running conversations (n)* (shown while something runs), *Continue the paused queue* / *Discard the paused queue* (shown while a queue is paused) |
| Edit and resend | Rewrite one of your messages and send it again (later answers go away). | Hover your message › *Rewrite this message and send it again* |
| Branch | A new conversation with everything before a message, that message ready to edit; the original stays. | Hover your message › *New conversation with everything before this message* |
| Copy | Copy one code block, the whole conversation, or the n-th answer. | *copy* on a code block; palette *Conversation: copy as Markdown*; `/copy` |
| Undo file changes | Put files an answer changed back the way they were (Hermes' checkpoints, kept 7 days). | *Undo file changes* under an answer that changed files |
| Diagrams | Edit a Mermaid diagram from an answer as a draggable canvas or as Excalidraw and save it into the project. | *edit & save* on a diagram; keys: [shortcuts › Diagram](shortcuts.md#diagram-canvas) |
| Conversation details | Context window used (with a breakdown: system prompt, tools, skills, memory…), tokens, cache hits, prompt cache, cost at API prices, speed, compressions, running sub-agents, time since the last answer, folder and git branch. | The bar under the message box; click any value for *Conversation details* |
| Prompt cache | Whether the provider still keeps this conversation's prompt cached: live with the time left (a message sent before then is cheaper and faster) or *cold* (the next message re-processes the whole prompt). The same figure as Hermes' `/usage`. | The bar under the message box; *Conversation details* › *Prompt cache* |
| Loops (`/loop`) | Hermes' `/loop` repeats a prompt in the conversation. The bar shows the countdown to the next run (*first run in* with `--later`), the runs so far (`n/m` with `--times`, ∞ with `--forever`) or the state: *running*, *waiting for the goal*, *loop paused*, *loop finished*; hover for the schedule and the reason it paused or finished. Pause, resume or stop it right there. | The bar under the message box; palette *Pause the loop* / *Resume the loop* / *Stop the loop (/loop stop)* / *Clear the finished loop* (shown while the conversation has a loop) |
| Muted chats | A messaging chat muted with Hermes' `/mute` (Hermes does not reply there until `/mute` is sent again, or until the set time) is marked *muted* in the conversation lists, on its tab and in its header. | Automatic, on [Gateway](#servers-and-gateway) threads |
| Context and compression | See what fills the context and compress the conversation when it gets long. | ⋯ *Conversation tools* › *Context and compression…*, palette *Conversation: context and compression* |
| Long conversation | Every new message re-reads the whole conversation, so a long one gets slow and expensive. From 150k tokens of context (your choice, or off) a strip above the message box says so and offers *Carry into a new conversation…*; *Hide* hides it until the conversation grows by another 50k tokens. Not shown while a turn runs, nor in Kanban and cron runs. | The strip above the message box; the threshold in [Settings › Conversations](settings.md#conversations) |
| Export | Save the conversation as Markdown, HTML or PDF. | ⋯ *Conversation tools* › *Save as …*, palette *Conversation: save as Markdown* / *Conversation: save as HTML* / *Conversation: save as PDF* |
| Hand over | A handoff document for a person or another AI: asks who it is for and what to include. | ⋯ *Conversation tools* › *Hand over (/handover)*, palette *Conversation: hand over (/handover)* |
| Carry into a new conversation | Picked messages, word for word or as an AI summary, start a new conversation, also in another project, agent or model. | ⋯ *Conversation tools* › *Carry into a new conversation…*, palette *Conversation: carry into a new conversation…* |
| Terminal view | Show the same conversation in the real Hermes terminal (TUI), with everything the terminal can do, and back. | *Terminal* in the bar under the message box, ``Ctrl+` ``, palette *Conversation ⇄ terminal (Hermes TUI)* |
| Questions with choices | When the agent asks, the question shows as a card with clickable answers. | In the thread; also in the [bell](#notifications-and-the-bell) and in [Today](#overview-today-and-timeline) |
| Background processes | Commands the agent left running in the background: a strip shows them; click for the last output lines and *Stop*. When one finishes, Hermes' reaction shows as a grey note, not as a new answer. | The strip above the message box, palette *Background processes of the conversation* |
| Side questions | `/btw <question>`: a quick side question while the work goes on; `/bg <prompt>`: a task in a separate session whose result comes back here. | Type the command in the message box |
| Self-improvement notes | When Hermes changes its own skills or memory after a turn, a small note says what changed, with a link to the skill. | In the thread after the turn |
| Stuck conversation | When Hermes shows no sign of life for minutes, a bar offers *Stop and send again*. | In the thread |
| Reading while it answers | The thread follows a streaming answer to its end; scroll up, even just above the end, and it keeps your place instead of pulling you back down. Back at the end, it follows again. | Automatic |
| Keeps running | A conversation keeps running when you close the app; on the next start it reconnects and shows what happened. Drafts and unsent attachments survive restarts. | Automatic |

## Activity

Every tool call the agent makes, live: what ran, how long it took and what it returned. Delegated agents and the
agent's browser show here too.

| Feature | What it is for | Where |
|---|---|---|
| Activity row | One line per turn in the thread with what the agent is doing right now. | In the thread, above the answer |
| Activity panel | The full list of tool calls of a turn on the side; *Previous turn* / *Next turn*, *↓ latest*. | Click the Activity row (*Open in the Activity panel*), `Ctrl+Shift+F9`, palette *Activity: toggle panel*; resize with the arrow keys ([shortcuts](shortcuts.md#activity-panel-edge-focused)) |
| In place | Unfold the tool calls right in the conversation instead of the panel. | *Unfold here in the conversation* on the row; default in [Settings › Appearance](settings.md#appearance) |
| Conversation branches | The folders and git branches (worktrees) the conversation and its subagents worked in: a line *2 branches* under the panel header unfolds the list with the repository, branch, folder and which subagent used it; each row opens the folder in your file manager. Shown only when Hermes reports such branches. | Activity panel, under its header |
| Agent's browser | Watch the agent's browser live while it works on a web page; *Stop the agent* from there. | Right panel (opens by itself, [Settings › Appearance](settings.md#appearance)), the globe next to the Activity row, palette *Agent's browser* / *Hide the agent's browser* |

## The message box and commands

| Feature | What it is for | Where |
|---|---|---|
| Write and send | `Enter` sends, `Shift+Enter` = new line. A message sent while an answer runs waits for it, steers the running turn or interrupts it, as `/busy queue`, `/busy steer` or `/busy interrupt` sets; waiting messages show as *Queued: 2* and can be cancelled. | The message box; `Ctrl+L` or palette *Write into the conversation* puts the cursor there |
| Slash commands | Hermes' commands and skills with suggestions as you type `/`. Kyllene adds its own: `/later`, `/compare`, `/widget`, `/queue`, `/steer`. | Type `/` in the message box; palette *Search commands*, or `/` in the palette |
| Command prefix | Prefix one message with a command or skill picked from a list; resets after sending. | *No command* chip in the toolbar under the message box |
| Model and thinking | Switch the model of this conversation and how hard it thinks (this conversation only). | Model chip and thinking chip under the message box, palette *Switch model of this conversation*; see [Choosing a model](#choosing-a-model) |
| Ask another agent | Send a question to another of your agents; it runs as that agent's own conversation in the background and the answer comes back as a card (*Pass the answer into the conversation*). | *Ask another agent* under the message box; overview in Top menu › Agents › *Agent calls* |
| Tidy up the text | Fix typos, punctuation and dictation mistakes in the selection, the last dictation or the whole draft; *Restore original* undoes it. | *Tidy up the text* under the message box, `Ctrl+Shift+E`, palette *Tidy up the message text* / *Restore original* |
| Goal | `/goal` gives the conversation a goal Hermes keeps working towards; a chip shows its state and verdict. | Type `/goal <what>` |
| Remember | Save an answer to the project memory (in a project) or to a memory tool you set, optionally with a note. | *Remember in the project memory* on a message (*More ways to remember* for a note), palette *Remember the latest answer*; the memory tool: [Settings › Projects](settings.md#projects) |

## Attachments

| Feature | What it is for | Where |
|---|---|---|
| Attach files | Send files with the next message. | *Attach files* under the message box, or drag files into the conversation |
| Paste an image | A screenshot or picture from the clipboard becomes an attachment. | `Ctrl+V` in the message box |
| PDFs | The agent reads a PDF's text; one click sends its pages as images instead (scans, charts, layout). | The *as text* / *pages* chip on an attached PDF |
| Files from answers | Files the agent created open in a sheet at the right edge, over the conversation (the widgets of the right panel stay underneath): preview, source, *Edit*, *Open in the system app*, *Download*. `Esc`, ✕ or a click beside it closes it (not while you edit); drag its left edge to make it wider or narrower. | Click the file in the answer |

## Prompt templates

Saved prompts you start with one click; `{{Name}}` in a template asks for a value first.

| Feature | What it is for | Where |
|---|---|---|
| Run a template | Start a saved prompt in the current (empty) conversation or a new one. | Palette *Template: Summary* (one command per template, named *Template: name*), or the templates list in an empty conversation |
| Manage templates | Create, edit, delete; the three built-in examples go away once you make your own list. | [Settings › Prompt templates](settings.md#prompt-templates), palette *Prompt templates…* / *New prompt template* |

## Continue later (`/later`)

Let a conversation continue by itself later, even with the app closed (while the computer is on).

| Feature | What it is for | Where |
|---|---|---|
| At a time | `/later 22:00`, `/later in 2 hours check the build`, `/later tomorrow morning`: the message (or a plain „continue“) is sent at that time. | Type `/later` in the message box, or ⋯ *Conversation tools* › *Continue later…* (*In an hour*, *This evening*, *Tomorrow morning*), palette *Continue later…* |
| When a process ends | Continue when a background process of the conversation (a build) finishes. | `/later when done [what to continue with]`, *Continue later…* › *When a process finishes* |
| List and cancel | What is scheduled in this conversation; cancel one. | Palette *Scheduled continuations*, `/later list`, `/later cancel <id>` |

## Bookmarks and pins

| Feature | What it is for | Where |
|---|---|---|
| Bookmark a message | Keep important messages across all conversations, with a label and a note. | *Add to bookmarks* on a message (*More bookmark actions* for a label and a note), palette *Add the last answer to bookmarks* |
| Bookmarks window | All bookmarks, searchable; per project too. | Left menu › *Bookmarks*, the project menu › *Bookmarks*, `Ctrl+Shift+D`, palette *Bookmarks* / *Bookmarks: project* |
| Pin in conversation | Up to 10 messages per conversation stay reachable from a strip at the top of the thread. | *Pin in conversation* on a message, palette *Pin the last answer* |

## Compare models

| Feature | What it is for | Where |
|---|---|---|
| Model comparison | Send one prompt to 2–4 models side by side (read-only: web and images only), then continue with the best answer. | `/compare`, palette *Compare models* |
| Comparison in its own window | Once the comparison runs, move it into a window of its own and keep working in the main window; follow-up prompts, *Stop* and the winner work there too. | *Open in a new window* in the comparison's header ([dialog windows](#dialogs-in-their-own-window)) |

## Choosing a model

| Feature | What it is for | Where |
|---|---|---|
| Model picker | Every model of every provider Hermes knows: favourites first, then the detailed choice with search, description, price, context window, capabilities and benchmark classes. | Model chip under the message box, palette *Switch model of this conversation* |
| Thinking | How hard the model thinks, per conversation. Only the levels the current model supports are offered; a level it does not support is replaced by the nearest one it does. | Thinking chip next to the model |
| Defaults | The model for new conversations, backup models, the provider per model maker; under *Advanced* the prompt cache lifetime and compaction after inactivity. | [Settings › Models](settings.md#models), palette *Settings › Models*; providers: [Hermes › Models & providers](hermes.md#models--providers) |
| Check backup models | Hermes checks every backup model: is its provider set up, with a login or key? Optionally one short test request per model shows whether it really answers. A verdict per model. | Settings › Models › *Check backup models*, palette *Settings › Models › Check backup models* |
| Subagent models | How delegated sub-agents get their model: one for all, or routes by model or by profile. | [Hermes › Models & providers › *Subagents*](hermes.md#models--providers), palette *Hermes › Models & providers › Subagents* |
| Newer model versions | When a newer version of a model you use comes out, Kyllene marks it: a favourite gets *↑ newer: model* with *Replace* (the newer version takes its place) and *Keep* (stay on this version and stop offering that upgrade). The bell says so once for each newly found version. Only versions you can really use are offered: from the same provider, a free model only by a free one, and on OpenRouter only a model released later. Kyllene checks Hermes' model list and OpenRouter's public catalogue (loaded once a day). | The model chip's favourites and the *Favorites* tab of *Detailed choice…*; the bell ([guide](settings.md#newer-model-versions)) |
| Update favourite models | One dialog for all favourites: replace each with its *Newer version*, remove the ones *No longer available → remove* and *Duplicate snapshot → remove*; untick what you want to keep, then *Apply (n)*. | *Update all (n)* on the *Favorites* tab of *Detailed choice…*, palette *Update favorite models* (own shortcut in [Settings › Shortcuts](settings.md#shortcuts)) |
| Agents on an older model version | An agent whose model has a newer version gets the label *old model* *↑ newer: model*: one click (the label or *Replace*) switches it, *Undo* puts the old model back, *Keep this version* keeps this agent on it. The same label sits on its backup models, its subagent model routes and the model pins of its cron jobs. When another configuration sets the agent's model, the switch would not hold: the agent is marked *model set elsewhere* with the model in effect, instead of a switch. | Hermes › *Profiles* (Top menu › Agents › *Manage agents*), the agent's detail, the agent pickers; [Settings › Models](settings.md#models) (backup models), [Hermes › Models & providers](hermes.md#models--providers) › *Subagents*, [Hermes › Cron jobs](hermes.md#cron-jobs) ([guide](settings.md#newer-model-versions)) |
| Update agent models | Switch many agents at once: every agent and model on an older version, grouped by *Main model*, *Fallback model*, *Delegation model* and *Cron job models*; tick them (*Select all* / *Select none*) and *Switch (n)*. The summary lists *Changed*, *Does not hold* and *Failed* with the reason. | *Update agent models (n)* above the list in Hermes › *Profiles*, palette *Update agent models* (own shortcut in [Settings › Shortcuts](settings.md#shortcuts)) |
| Limits | Plan limits of the current provider (session, week) with the time to reset. | Bottom of the left menu (*Limits · provider*); click for models and providers |

## Windows and layout

| Feature | What it is for | Where |
|---|---|---|
| Tabs, side by side, free windows | Several conversations at once: tabs, a grid (2–4 side by side or stacked) or free windows you move and resize. | *Layout* button in the tab strip, palette *Layout: tabs* / *Layout: side by side* / *Layout: free windows* |
| Switch and move tabs | Go to the next, previous or n-th conversation; move a tab; drag tabs to reorder. | `Ctrl+Tab`, `Ctrl+1`…`Ctrl+9`, `Ctrl+Shift+PageUp`/`PageDown` |
| State on the tab | What each conversation is doing without opening it: dots while it works; a check when a turn finished in a tab you were not looking at (a warning sign when it ended with an error), until you open the tab; and what it waits for from you: a question, an approval, or a password or secret (hover for the details). While subagents or background processes still work after the turn ended, the tab keeps showing the conversation as working, with its own icon: people for subagents, a chip for background processes (hover: *2 subagents working*, *1 background process running*); the check comes only when all of it has ended. | The icon on the conversation's tab (also on Claude Code / Codex tabs) |
| Conversation in its own window | Pop a conversation out into a separate window (for another monitor); *Bring all windows back*. | ⋯ *Conversation tools* › *Open in a new window*, palette *Open conversation in a new window* / *Bring all conversation windows back*; the *n in windows* chip |
| Hide panels | Hide the left menu or the right panel behind the edge (they slide out on hover) or pin them again. | `Ctrl+B`, `Ctrl+.`, palette *Hide the left menu* / *Pin the left menu*, *Hide the right panel* / *Pin the right panel* |
| Right panel | Widgets, project outputs, the Git panel or the agent's browser: one at a time. An opened file shows in its own sheet over the content instead, with the widgets underneath. | Right side of the window; see [Widgets](#widgets) and [Projects](#projects) |
| Layouts | Saved arrangements of the whole app: which parts show where (menus, bars, widgets); switch between them. | *Layout: presets, edit, new* in the top bar, palette *Edit layout* / *New layout* / *Layout: Default* (one command per layout, *Layout: name*) |
| Edit layout | Hide (eye) or drag (grip) any part: status bar parts, toolbar buttons, widgets, top-menu widgets. | Palette *Edit layout*; `Esc` finishes |

## Dialogs in their own window

Many dialogs can leave the main window and live in a window of their own, for example on a second monitor, while
you keep working in the main window. The work itself (a hatch, a drawing, a Hermes update, a transcription) keeps
running in the main window; the dialog window only shows it and sends your clicks there.

| Feature | What it is for | Where |
|---|---|---|
| Open a dialog in a new window | Moves the open dialog into its own window with everything you typed or picked. Dialogs that can do this: *Hatch a pet*, *Repair animations*, *Generate moods*, *Transcribe a recording*, *Delegated agent's progress*, Hermes › *System*, the model comparison, Loops › *Runs*, the Kanban board with the card detail, a project's tasklists, *Agent detail*, *Settings* and *Kyllene help*. | *Open in a new window* (the window icon left of ✕ in the dialog's header; for tasklists in the tasklist's header); in Hermes only on the *System* tab, in Loops only on the *Runs* tab |
| Palette commands | Open a dialog straight in its own window (an existing one is only brought up). Each one has an editable row in [Settings › Shortcuts](settings.md#shortcuts), except the two repair commands, which act on the pet shown at that moment. | Palette *Pet: hatch a new one in a new window…*, *Pet: repair animations in a new window…*, *Pet: generate moods in a new window…*, *Transcribe a recording in a new window…*, *Hermes › System in a new window…*, *Loops › runs in a new window…*, *Kanban in a new window…*, *Tasklist in a new window…* |
| The *n in windows* chip | Lists every conversation and dialog in its own window; a dialog row shows its title and what it is doing (*Drawing drafts 2/4*, *Updating Hermes…*, *Running: 1*); a click brings that window up. | The *n in windows* chip in the main window › *Show the window* |
| Back to the main window | Shows the dialog in the main window again, in the same state, and closes its window. | *Back to the main window* (dock icon) in the dialog window's header |
| Closing a dialog window | ✕ closes only the window: a running job goes on in the main window. When it ends, one notice in the bell (and a desktop notification when Kyllene is not focused) says so, for example *Repair animations: done*; a click shows the result. `Esc` and a click beside the dialog do not close a dialog window. | ✕ of the window; the dialog's own *Cancel* stops the job |
| Opening it again | Opening a dialog that already has a window (from a menu, the bell or the palette) only brings that window up; there is never a second copy in the main window. | Automatic |
| Size | Each kind of dialog window remembers its size on this computer. Dialog windows do not reopen after an app restart; a job that still runs shows in its dialog and can be moved into a window again. | Automatic |

## Left menu and navigation

| Entry | What it is for | Where |
|---|---|---|
| New conversation / on a server | A new conversation here, or on one of your [servers](#servers-and-gateway). | **+** buttons at the top of the left menu |
| Overview | The dashboard: usage, costs, running work, Kanban. | Left menu › *Overview*, palette *Overview (dashboard)* |
| Conversations | All conversations by day, with search. | Left menu › *Conversations* |
| Bookmarks | Bookmarked messages across conversations. | Left menu › *Bookmarks* |
| Projects | The list of projects in the menu; a click opens a project's own menu. | Left menu › *Projects*, palette *Projects (2)* |
| Kanban | All boards; the number = unfinished cards and how many run now. | Left menu › *Kanban*, palette *Kanban: all boards* |
| Agents | Your agents (Hermes profiles) by category; a click shows the agent and its conversations. | Left menu › *Agents*, palette *Agents (3)* |
| Rooms | Rooms where several agents talk with you. | Left menu › *Rooms*, palette *Agent rooms* |
| Coding agents | Claude Code and Codex: their conversations, history, running agents, loops. | Left menu › *Coding agents*, palette *Coding agents* |
| Gateway | Threads from Discord, Telegram and other channels as conversations (shown when Hermes has some). | Left menu › *Gateway*, palette *Gateway – conversations from channels (Discord, Telegram…)* |
| Automation | Cron jobs: scheduled tasks and their runs. | Left menu › *Automation*, Top menu › Work › *Automation* |
| Favourites | Projects and conversations you starred, at the top of the menu. | *Add to favourites* on a project or conversation in the left menu |
| Project menu | Inside a project: *Overview*, *Conversations*, *Files*, *Git*, *Outputs*, *Tasklists*, *Bookmarks*, *Kanban*, *Loops* and widgets you added. | Click a project in the left menu; **‹ Back** returns. See [Projects](#projects) |

## Top menu

| Menu | What is in it | Where |
|---|---|---|
| Work | *Conversations*, *New project*, *Kanban* (with the cards that wait for your answer) and *Automation* (next run or failed jobs), then live sections you can fold: *Waiting for you* (conversations and Kanban cards that wait for an answer), *Running now* (working conversations, *Running Kanban cards: n*, *Running loops: n*), *Projects* (all of them, newest activity first, with open tasklist items and **+** for a new conversation; *Archived projects (n)* opens Settings › Projects), *Projects on servers* and *Prompt templates*; at the bottom the last conversation. | Top bar › *Work*, palette *Menu: Work* |
| Agents | Tab *Agents*: *New agent*, *Agent calls* (who asked whom and what), your agents by category (a click starts a conversation), *Manage agents*. Tab *Rooms*: your rooms, *New room*, *Quick room*, *All rooms (1)*. | Top bar › *Agents*, palette *Menu: Agents* |
| Hermes | *Skills*, *MCP servers*, *Plugins*, *Models & providers*, *Keys*, *Cron jobs*, *Memory*, *Logs*, *System*, *Open management*. See [Managing Hermes](#managing-hermes). | Top bar › *Hermes*, palette *Menu: Hermes* |
| Widgets | *Overview* and every widget by group; a click shows a widget or puts a closed one back. | Top bar › *Widgets*; see [Widgets](#widgets) |
| Help | *Documentation*, *What's new*, *First-run guide*, *Check for updates*, *Report a bug*, *Suggest an improvement*, *About*, *Support development ☕*; under *Kyllene* *Restart Kyllene* and *Quit Kyllene*. | Top bar › *Help*, palette *Menu: Help*; see [Updates and help](#updates-help-and-first-start) |
| Your widgets in a menu | Put any widget into the Work, Agents or Hermes menu as a live link. | In *Edit layout* › *+ Widget* at the bottom of the menu |

Keyboard in the top menu: [shortcuts › Top menu](shortcuts.md#top-menu-work--agents--hermes).

## Palette and search

| Feature | What it is for | Where |
|---|---|---|
| Command palette | Every command, conversation, project, agent, widget and template in one searchable list; accents and word order do not matter. | `Ctrl+K`, the search field in the top bar |
| Search everywhere | From two letters on: message content of all agents, tasklists, project files, Kanban cards and memory, also on your servers. A click opens the exact place. | Type into the palette |
| Hermes commands | `/` in the palette lists the active conversation's commands and skills. | `Ctrl+K`, then `/` |
| New task in Inbox | Write a task into the Kanban Inbox without leaving what you do (parked, nothing starts it). | Palette *New task in Inbox* |

## Overview, Today and Timeline

| Feature | What it is for | Where |
|---|---|---|
| Overview | A dashboard of cards: tokens, value at API prices, conversations, finished tasks, usage over time, by model, running and recent work, Kanban, cost breakdown, limits. Pick the period (7, 30, 90 days; daily or weekly) and *All devices*. | Left menu › *Overview*, Top menu › Widgets › *Overview*, palette *Overview (dashboard)* |
| Tabs | *Today*, *Summary*, *Costs*, *Agents* (table per agent), *Projects* (table per project + Kanban), *Timeline*. | Tabs at the top of the Overview |
| Today | What waits for you (approvals, questions, reviews, blocked cards), what is in progress (tasklist items, Kanban cards), last night's scheduled jobs, plus calendar and tasks widgets. | Overview › *Today* |
| Timeline | What Hermes, your agents, coding agents, cron jobs, Kanban runs (and servers, n8n) did, with the cost of each entry; filter by agent, provider, project, day or range. A cron job that is running has *Stop* under its row. | Overview › *Timeline*, palette *Timeline: what Hermes did* |
| Cards as widgets | Each card is a widget: show one in its own window or add it elsewhere. | Overview › *Edit* (hide, reorder, resize, *Add widget*), palette *Widget: Tokens* (one command per card, *Widget: name*) |

## Projects

A project is a folder with its conversations, files, instructions, memory, tasklists and Kanban board. Guide:
[Projects and tasklists](projects.md).

| Feature | What it is for | Where |
|---|---|---|
| New project | Create a project (new or existing folder). | **+** next to *Projects* in the left menu, Top menu › Work › *New project*, palette *New project* |
| Project overview | Everything about the project in one place: conversations, files with their origin, tasklists, Kanban, tokens, models. | *Project overview* next to the project, project menu › *Overview* ([guide](projects.md#project-overview)) |
| Edit project | *Basics* (code repository, file-write review, safety mode, *Sync with other devices*), *Look*, *Instructions* (default agent), *Memory*, *Files*, *Tasklists*, *Storage*, *Sensitive data*. | ⋯ › *Edit project* ([guide](projects.md#the-project-window)) |
| Files | Browse the project's files; a file opens in the sheet at the right edge and the project window stays open beside it, so you can go on browsing. | Project menu › *Files* |
| Tasklists | Markdown checklists the agent reads and ticks; edit like a document, *Ask AI…* on a task, *Send to Kanban*, *Tasklist by AI…*. | Project menu › *Tasklists* ([guide](projects.md#tasklists)) |
| Tasklists in their own window | A project's tasklists in a window of their own, for example on a second monitor: tick, edit, *Send to Kanban* and export as usual. There is one tasklist window: opening another tasklist (left menu, search, the bell) switches it and brings it up. *Ask AI…* and handing a task to Claude Code, Codex or a Hermes agent stay in the main window. The window does not reopen after a restart. | *Open in a new window* in the tasklist's header (Project › *Tasklists*), palette *Tasklist in a new window…* ([guide](projects.md#tasklists-in-their-own-window)) |
| Export a tasklist | Copy the tasks or save them as Markdown or PDF to hand them to someone: the whole tasklist or one section, all tasks or only unfinished, with or without notes. | ⋯ of a tasklist or section › *Export…* ([guide](projects.md#tasklists)) |
| Outputs | A gallery of what agents made in the project: HTML, images, diagrams, PDFs, documents. | Project menu › *Outputs*, `Ctrl+Shift+O`, palette *Project outputs* / *Close project outputs* |
| Git | Changes with diffs, an AI commit message, branches, pull and push, each write confirmed first. | Project menu › *Git*, palette *Git: project* ([guide](projects.md#outputs-git-and-focus)) |
| Focus mode | Narrow the app to one project; other conversations keep running hidden, their notifications wait in the bell. | ⋯ › *Focus mode*, `Ctrl+Shift+F`, palette *Focus mode: project* / *End focus mode (project)* |
| Project agents | Agents that belong to one project and work in its folder. | The project's Agents section in the left menu (+) |
| Move to a server | Copy a project with its conversations to one of your servers. | *Edit project* › *Move to a server…* (when you have a server) |
| Delete project | Deletes for good, also on your other computers; shows what goes first and asks for the name. | ⋯ › *Delete project…*, palette *Project: delete… – project* ([guide](projects.md#move-archive-and-delete)) |

## Kanban

Hand work to agents as cards; they run in the background, ask when stuck, and you review. Guide: [Kanban](kanban.md).

| Feature | What it is for | Where |
|---|---|---|
| Boards | One board per project plus the shared *Inbox*. | Left menu › *Kanban*, project menu › *Kanban*, palette *Kanban: all boards* / *Kanban: project* |
| Cards and runs | Create, assign, drag between columns; follow a run live or in its own window. | On the board; `Ctrl+Shift+R` / palette *Open card run – card* opens the last run ([guide](kanban.md#working-with-cards)) |
| Answer a question | A blocked card shows the agent's question; *Answer and resume*. | Card detail; also in the bell and in Today |
| Process with a Hermes agent | Pick a card and hand it to an agent. | Palette *Process a card with a Hermes agent…* |
| Review | Let another agent review a finished card. | Palette *Review a card with …* |
| Clean up | Delete archived cards older than a set age. | *Archived* column header, palette *Kanban: clean up the archive* ([guide](kanban.md#old-cards)) |
| Board in its own window | The board and the card detail in a window of their own; starting agents and moving a card to another board stay in the main window (*Open the card in the main window*). | *Open in a new window* in the board's header, palette *Kanban in a new window…* ([guide](kanban.md#the-board-in-its-own-window)) |

## Agents, rooms and delegated agents

| Feature | What it is for | Where |
|---|---|---|
| Agents | Hermes profiles with their own model, personality, skills, memory and cron jobs, grouped in categories. | Left menu › *Agents*, Top menu › Agents |
| New agent | A wizard: name, purpose, personality, groups. | Top menu › Agents › *New agent*, palette *New agent*; details: [Hermes › Profiles](hermes.md#profiles) |
| Agent window | *Basics* (model and its own *Thinking* level), *Skills*, *Memory*, *Cron*, *Groups*, *Project*, *Look*, *Calls*. Can move into its own window ([dialog windows](#dialogs-in-their-own-window)). | *Agent settings* next to an agent in the left menu, Top menu › Agents › *Manage agents* |
| Thinking per agent | How hard this agent's model thinks in its new conversations; *Hermes default* removes its own level. Agents without their own level do not take over the level from Settings › Models. | Agent window › *Basics* › *Thinking*; also Hermes › *Profiles* ([guide](hermes.md#profiles)) |
| Categories | Fold agents into categories in the menus; drag a category header to reorder. | *Categories…* on an agent |
| Rooms | A named room with 2–6 agents: everyone answers your message and they may discuss; `@name` addresses one. | Left menu › *Rooms*, palette *Agent rooms* / *New room* |
| Room members | Add or remove agents of an existing room; the conversation and its history stay, and the room notes who joined or left. The lead bot leaves only after you pick another lead. | *Edit room* › *Members* (*Change members* on its *Basics* tab), palette *Room: members* (in an open room; own shortcut in [Settings › Shortcuts](settings.md#shortcuts)) |
| Quick room | Just pick agents and write; keep it as a named room later. | Top menu › Agents › Rooms › *Quick room*, palette *Quick room* |
| Room purpose and notes | What the room is for and shared notes (decisions, links, rules) every agent in the room gets with every message. | The notes button in the room's header (shows / hides the panel; *Edit* there), the room's *Edit room* › *Purpose & notes*, palette *Room: purpose and notes* (in an open room; own shortcut in [Settings › Shortcuts](settings.md#shortcuts)) |
| Who answers | Who answers a message that addresses no agent: *Everyone*, a *Lead bot* that decides whom to hand it to, or the *Automatic router* (Hermes picks from the message). `@name` and `@all` always apply. | *Edit room* › *Who answers*, palette *Room: who answers* (in an open room; own shortcut in [Settings › Shortcuts](settings.md#shortcuts)) |
| Cron jobs in a room | A scheduled job can post its result into a room, as one message labelled *Cron: job name*; the agents answer only when it @mentions them. | [Hermes › Cron jobs](hermes.md#cron-jobs) › *Deliver to* › *Room* |
| Agent calls | Which agent asked which, and what. | Top menu › Agents › *Agent calls* |
| Delegated agents | When Hermes delegates work to sub-agents, each shows as a card in the thread with its state, tools and result; send it a message while it runs. Its progress can move into its own window and keeps updating there. | In the thread; *Open in a new window* in the agent's progress dialog |
| Continue a delegated agent | Talk on with a sub-agent that already finished, as long as Hermes still keeps it: the *Subagents* list marks it *can be continued* and says when it was *last active*; its answer comes back into the conversation. | The agent's progress dialog › *Continue the conversation with the agent…* › *Continue* |

## Coding agents

Claude Code and OpenAI Codex inside the app, with approvals, their slash commands and history. Guide:
[Coding agents](coding-agents.md).

| Feature | What it is for | Where |
|---|---|---|
| Coding agents window | Tabs *In Kyllene*, *Running*, *Loops*, *History*. | Left menu › *Coding agents*, palette *Coding agents* / *Coding agents history (Claude Code, Codex)* / *Coding agents: who works on what* |
| New conversation | Claude Code or Codex in a folder you pick. | Palette *New coding-agent conversation (Claude Code, Codex)…*, *New conversation with Claude Code in project project*, *New conversation with Claude Code in this folder (folder)* |
| Process a tasklist task | Pick an open task of a project; the agent starts on it in the project folder. | Palette *Process a tasklist task with Claude Code…* (one per agent) |
| Remote Control | Continue a Claude Code conversation on claude.ai or your phone. | Palette *Remote Control: continue this conversation on claude.ai / phone* / *Remote Control: turn off* |
| Setup | What each agent needs (installed, signed in, provider) and its limits. | [Settings › Coding agents](settings.md#coding-agents), palette *Coding agents: status, install and sign-in* |
| Loops | Unattended workflows that run in rounds (even with the app closed): steps with Claude Code, Codex, a Hermes agent or a shell command, conditions, safety limits. | Project menu › *Loops*, palette *Loops: workflow editor* / *Loops: running loops* ([guide](coding-agents.md#loops)) |
| Loop runs in their own window | The *Runs* tab (running and finished loops with their log) in a window of its own; pause, continue, answer and stop work there too. | *Open in a new window* on the *Runs* tab, palette *Loops › runs in a new window…* |

## Widgets

Cards and windows with live data: in the right panel, the Overview, the top or bottom bar or the main area. Guide for
your own: [Build your own widget](widgets.md).

| Feature | What it is for | Where |
|---|---|---|
| Built-in widgets | Calendar, Google Tasks, Mail, Weather, Claude Code, OpenAI Codex, OpenRouter, GitLab, Teamwork, Achievements, Transcribe a recording. | Top menu › *Widgets*, palette *Widget: Weather* (one command per widget, *Widget: name*); `/widget` in a conversation |
| Connect | Sign in or give a key for widgets that need one; Google accounts for Calendar, Mail and Tasks. | The widget's card, palette *Connect widget: Weather*, *Connect a Google account (Calendar, Mail, Tasks)* |
| Widget settings | Where it shows, its own options and shortcut. | ⋯ on the card › *Widget settings…*; [Settings › Widgets](settings.md#widgets) |
| Own copy | Copy a built-in widget into your own widgets to change its code. | ⋯ › *Create own copy*, palette *Create own copy of widget: Weather* |
| Your own widgets | Publish changes to your widget so it runs (and syncs). | ⋯ › *Publish changes*, palette *Publish widget: name* ([guide](widgets.md#publishing-a-widget)) |
| Approve code from other computers | A widget's code that came by sync runs only after you approve it on this computer. | Palette *Widgets waiting for approval (n)* ([guide](sync.md#widgets-from-other-computers)) |

## Voice

Guide: [Voice](voice.md).

| Feature | What it is for | Where |
|---|---|---|
| Dictation | Speak into the message box; transcribed locally with Whisper. | *Dictate* under the message box, hold `Ctrl+Space`, palette *Dictate into the conversation (start / stop)* ([guide](voice.md#dictation)) |
| Read aloud | Have answers read to you. | *Read aloud* on an answer, palette *Read the latest answer aloud* / *Read answers aloud* / *Stop reading* ([guide](voice.md#reading-answers-aloud)) |
| Voice modes | *Manual*, *Semi-automatic* (answers are read), *Automatic* (a pause sends, hands-free). | The *Voice* chip under the message box, palette *Voice: Manual* / *Voice: Semi-automatic* / *Voice: Automatic* ([guide](voice.md#voice-modes)) |
| Conversation mode | Speak, pause to send, hear the answer; say *stop* to finish. | Palette *Conversation mode* |
| Wake word | Start listening with a spoken phrase (Hermes' local detector). | Palette *Toggle wake word*, [Settings › Voice](settings.md#voice) |
| Transcribe a recording | A meeting recording to text with speakers; the window can move out of the main window while it transcribes. | Top menu › Widgets › *Transcribe a recording*, palette *Transcribe a recording in a new window…* ([guide](voice.md#transcribe-a-recording)) |
| Settings and test | Speech model, voice, microphone and speaker test. | Palette *Settings › Speech to text*, *Settings › Voice*, *Settings › Microphone and speaker test* |

## Quick capture

A small window from anywhere, even with Kyllene in the background: ask Hermes, make a note or add a task, with a
screenshot or the selected text. Guide: [Quick capture](quick-capture.md).

| Feature | What it is for | Where |
|---|---|---|
| Quick capture | Ask / note / task in a small window; the answer shows there. | System-wide shortcut (switch on in [Settings › Quick capture](settings.md#quick-capture)), tray icon, palette *Quick capture…* |
| Screenshot → Hermes | Take a screenshot and ask about it. | Tray menu, palette *Screenshot → Hermes…* |

## Pet

An animated pet in the corner of the conversation shows what the agent is doing; it can have a mood, comment in a
speech bubble and answer when you talk to it by name. Guide: [Pet](pet.md).

| Feature | What it is for | Where |
|---|---|---|
| Show or hide the pet | Turn the pet on or off (in the terminal too) and set its size. | [Settings › Pet](settings.md#pet) › *Show the pet*, `Alt` + wheel over the pet, palette *Pet: show* / *Pet: hide* ([guide](pet.md#turn-it-on-and-off)) |
| Pick a pet | Adopt one from the public Petdex gallery and switch between your pets. | Settings › Pet › *Petdex* › *Adopt*, *Your pets* › *Show*; palette *Pet…* ([guide](pet.md#install-and-pick-a-pet)) |
| Hatch a new pet | AI draws a pet from your description, or from your own picture of it: pick the image provider and model, four drafts, pick one, hatch (paid image generation, the cost is shown first). *Hatch from my picture…* skips the drafts and makes your picture the pet's look as it is. | Settings › Pet › *Hatch a new one…*, palette *Pet: hatch a new one…* / *Pet: hatch a new one in a new window…* ([guide](pet.md#hatch-your-own-pet-with-ai)) |
| Move and wander | Drag it anywhere (it never covers text), double-click returns it to its corner; let it stroll the window while the agent rests. | On the pet; Settings › Pet › *Let the pet wander the window*, palette *Pet: wander the window* / *Pet: stop wandering* ([guide](pet.md#move-the-pet)) |
| Pet in its own window | The pet on the desktop, on top of other apps: click = a message to the last conversation, double-click hides / shows Kyllene, a bubble says *Working…* / *Your turn*, a letter shows answers that finished while you were away. | `Shift`+click on the pet, palette *Pet: into its own window* / *Pet: back into the app window* ([guide](pet.md#the-pet-in-its-own-window)) |
| Mood | The pet's mood follows how the work goes (grumpy after failures, happy after successes, sleepy when quiet), with a short mark over its head; hearts when you say thanks. | Settings › Pet shows the current *Mood* ([guide](pet.md#mood)) |
| Comments | Short lines in a speech bubble about failures, questions and finished turns: prepared (free) or written by AI, in your language, optionally also on your own messages. The bubble appears beside the pet and stays put; drag it anywhere. | Settings › Pet › *Comments* ([guide](pet.md#comments-in-a-speech-bubble)) |
| Line history | Every line the pet said in this run of the app, with what it reacted to, by group (*Talking to it*, *Your messages*, *Agent's run*, *Out of boredom*). | Hover the pet › *Line history (n)*, right-click the pet › *Line history…*, palette *Pet: line history…* ([guide](pet.md#line-history)) |
| Talk to the pet | Write to it by name (*Boba, what do you think?*) and it answers in its bubble. | In any conversation ([guide](pet.md#talk-to-the-pet-by-name)) |
| Personality | The pet's name and nature, written by you or suggested by AI; they shape its comments. | The pet's ⋯ › *Personality…* in Settings › Pet, or right-click the pet ([guide](pet.md#personality)) |
| Pet brain | *No memory*, *Memory* (a memory note and small skills), *Agent* (its own Hermes profile with tools) or *Combination*. With its own agent, the pet's memory, skills and personality are the agent's. | Settings › Pet › *Pet brain* ([guide](pet.md#pet-brain)) |
| Repair animations | For a hatched pet: each animation with what the pet plays now, when it plays and how long; set its length (free) or draw a new version with an instruction (with images, or with video), then *Use the new one* or *Discard*. The pet keeps its current animations until the new ones are ready. | The pet's ⋯ › *Repair animations…*, right-click the pet, palette *Pet: repair animations…* / *Pet: repair animations in a new window…*; *Animation length* in Settings › Pet ([guide](pet.md#repair-animations-and-animation-length)) |
| Moods of its own | Draw the pet's own animation for a mood (any pet; paid, one image per mood): pick a mood, say what should look different, set its length, compare *Now* and *New*, then *Use the new one* or *Discard*; nothing changes before you use it. *Back to the original* returns a mood to the free adjustment. | The pet's ⋯ › *Generate moods…*, right-click the pet, palette *Pet: generate moods…* / *Pet: generate moods in a new window…* ([guide](pet.md#generate-moods)) |
| Draw with video | *Draw with* › *Images* / *Video* in both dialogs: Hermes' video generator animates the pet's look into one clip, cut into smooth frames (12 per second of the length, up to 96); costs more than images, the estimate is shown first. *Again from the saved video* re-cuts the last clip for free. Needs a video generator in Hermes and `ffmpeg`. | *Repair animations* / *Generate moods* › *Draw with* ([guide](pet.md#draw-with-video)) |
| Animations and moods made elsewhere | Free: save the pet's look and copy the exact prompt (also for a video tool), draw it in any tool, then upload a strip, frames, a GIF or a video (by file name for all at once); it shows as *New* to use or discard. | *Make elsewhere* in *Repair animations* / *Generate moods*, *Make elsewhere – all animations* / *– all moods*; palette *Pet: animations made elsewhere (export / import)…* / *Pet: moods made elsewhere (export / import)…* ([guide](pet.md#animations-and-moods-made-elsewhere)) |
| Change look | Give a hatched pet a new look from a picture (background removed, free); new animations are drawn from it. | The pet's ⋯ › *Change look…*, right-click the pet, palette *Pet: change look…* ([guide](pet.md#change-the-look)) |
| On other computers | The shown pet, its personality, brain, look and own moods follow you with sync; a hatched pet is never hatched twice. | [Sync between computers](sync.md) ([guide](pet.md#on-your-other-computers)) |

## Servers and Gateway

| Feature | What it is for | Where |
|---|---|---|
| Servers | Hermes on another machine over SSH; its conversations work with that server's files. | [Settings › Servers](settings.md#servers); **+** *New conversation on a server* in the left menu |
| Cron jobs on a server | Manage the scheduled jobs of a server. | Palette *Hermes › Cron jobs on server* |
| Gateway | Threads of Hermes' bots (Discord, Telegram…) as normal conversations: what you write goes to the channel too. A thread of an agent on one of your servers whose model has a newer version is labelled *old model · ↑ model*; it is only a note, change that agent's model on the server. | Left menu › *Gateway*; channels are set up in [Hermes › Channels](hermes.md#channels) |

## Safety and approvals

| Feature | What it is for | Where |
|---|---|---|
| Command approvals | Risky commands wait for *Allow once* / *Allow in this conversation* / *Always allow* or deny. Mode *manual*, *smart* or *off*. | Card in the thread; mode in the status bar (*Approvals*) ([status bar](settings.md#the-status-bar)) |
| YOLO | Don't ask before commands in this one conversation. | *YOLO* in the bar under the message box, palette *Don't ask before commands (YOLO) – this conversation* / *Ask before commands again – this conversation* |
| Review file writes | Before Hermes writes a file, see the diff and approve or reject it. | The *writes* chip in the bar under the message box, palette *Review file writes in this conversation* / *Write files without review in this conversation* / *File review as the project*; per project in *Edit project* › *Basics* |
| Safety mode | Which tools the agent may use: all, no terminal, read only, or custom. | The 🛡 chip in the bar under the message box, ⋯ *Conversation tools* › *Safety mode…*, palette *Conversation: safety mode…*; per project in *Edit project* › *Basics* |
| Sensitive data | Warns before keys, passwords or personal data go to a provider the project does not allow. | *Edit project* › *Sensitive data* ([guide](projects.md#the-project-window)) |
| Plugins in open conversations | Activate a newly installed Hermes plugin in conversations that are already open. | Palette *Activate a plugin in open conversations* |

## Notifications and the bell

| Feature | What it is for | Where |
|---|---|---|
| Bell | Everything that needs you or finished: approvals, questions, finished answers, Kanban, widgets, updates, newer model versions; the list stays after a restart. *All* / *Unread*, *Mark all as read*, *Remove read notifications*; a click opens the place. | The bell in the top bar, `Ctrl+Shift+N`, palette *Notifications* / *Mark all notifications as read* |
| Read notifications aloud | The first line of new notifications is read while the app is visible. | Switch in the bell |
| System notifications | Desktop notifications while the window is not focused, per kind. | [Settings › Notifications](settings.md#notifications), palette *Settings › Notifications* |

## Achievements

| Feature | What it is for | Where |
|---|---|---|
| Achievements | Hermes' achievements with tiers and progress. | [Hermes › Achievements](hermes.md#achievements), palette *Hermes › Achievements*; the *Achievements* widget |
| Your own achievements | Create achievements of your own (synced to every device). | Palette *Hermes › New custom achievement*; [Settings › Widgets](settings.md#widgets) |

## Appearance and themes

| Feature | What it is for | Where |
|---|---|---|
| Light / dark | Switch the mode. | Status bar, palette *Light mode* / *Dark mode* |
| Colours and surface | Colour scheme and surface style. | Status bar |
| Themes | Your own look in the theme editor (from the current look or a preset), *Import…* and *Export…*. | [Settings › Appearance](settings.md#appearance), palette *Look: edit theme* / *Look: restore default* |
| Language | English or Czech. | Status bar (`EN` / `CS`) |
| Project look | A project's colour and icon (symbol, emoji, image, or generated by AI). | *Edit project* › *Look* |

## Sync, backups and clean-up

| Feature | What it is for | Where |
|---|---|---|
| Sync between computers | Projects, agents, settings, widgets and layouts follow you to your other computers (GitHub or cloud). | [Settings › Backup & sync](settings.md#backup--sync), palette *Settings › Backup & sync* ([guide](sync.md)) |
| Keep one project or agent here | *Sync with other devices* off keeps a project or an agent only on this computer: the others do not get it and do not see it in their statistics or timeline. | *Edit project* › *Basics* (also when you create a project); an agent in [Hermes › Profiles](hermes.md#profiles) and in the *New profile* wizard ([guide](sync.md#keep-a-project-or-agent-on-one-computer)) |
| Backups | Daily backups of the app settings and projects (not conversations, not passwords) to this computer, git or a cloud. | [Settings › Backup & sync](settings.md#backup) |
| Project storage | Each project on this computer, in GitHub or in a cloud folder. | *Edit project* › *Storage* |
| Automatic deletion | Delete old conversations and archived Kanban cards on a schedule (off by default). | [Settings › Automatic deletion](settings.md#automatic-deletion) |

## Managing Hermes

The **Hermes** window manages Hermes itself without a terminal. Guide: [Manage Hermes in Kyllene](hermes.md).

| Tab | Palette | Guide |
|---|---|---|
| Skills, Download skills | *Hermes › Skills*, *Hermes › Skills › Skill settings (description length)*, *Hermes › Download skills* | [Skills](hermes.md#skills) |
| MCP servers | *Hermes › MCP servers* | [MCP servers](hermes.md#mcp-servers) |
| Plugins | *Hermes › Plugins*, *Plugin settings* | [Plugins](hermes.md#plugins) |
| Cron jobs | *Hermes › Cron jobs*, *Hermes › New cron job from a template*, *Cron results* | [Cron jobs](hermes.md#cron-jobs) · [Cron results](hermes.md#cron-results) |
| Profiles | *Hermes › Profiles*, *Hermes › New profile (wizard)*, *Hermes › Import profile*, *Hermes › Export profile* | [Profiles](hermes.md#profiles) |
| Models & providers | *Hermes › Models & providers*, *Hermes › Models & providers › Subagents* | [Models & providers](hermes.md#models--providers) |
| Password vault | *Hermes › Password vault* | [Password vault](hermes.md#password-vault) |
| Keys, Memory, Logs, System, Config | *Hermes › Keys*, *Hermes › Memory*, *Hermes › Logs*, *Hermes › System*, *Hermes › System in a new window…*, *Hermes › Config* | [Keys](hermes.md#keys) · [Memory](hermes.md#memory) · [Logs](hermes.md#logs) · [System](hermes.md#system) · [Config](hermes.md#config) |
| Hooks | *Hermes › Hooks*, *Hermes › Hooks › Gateway*, *Hermes › Hooks › Outbound webhooks* | [Hooks](hermes.md#hooks) |
| Channels, Webhooks | *Hermes › Channels*, *Hermes › Webhooks* | [Channels](hermes.md#channels) · [Webhooks](hermes.md#webhooks) |
| Statistics, Achievements, Documentation | *Hermes › Statistics*, *Hermes › Achievements*, *Hermes › Documentation* | [Statistics](hermes.md#statistics) · [Achievements](hermes.md#achievements) · [Documentation](hermes.md#documentation) |

Open the window with `Ctrl+Shift+H`, Top menu › Hermes › *Open management*, or palette *Hermes management*. When the
Hermes engine stops, Kyllene restarts it by itself and reconnects the conversations; palette *Start again* restarts
it by hand. After every Hermes update Kyllene checks that everything it uses still works and tells you if not.
Update, doctor and gateway restart run one at a time: reopening the window shows the action that is running, with
its log. A Hermes update or gateway restart does not interrupt running work: it waits until conversations, cron
jobs and subagents finish, shows what it waits for, and *Stop all* interrupts them if you do not want to wait.

| Feature | What it is for | Where |
|---|---|---|
| Lock a skill | Keep a skill as it is: neither the agent nor the curator changes or archives it; you can still edit it yourself. | The lock in the skill's row, [Hermes › Skills](hermes.md#skills) |
| Skill settings | How many characters of each skill's description the model sees in the list of skills (60–1024, default 60): longer helps it pick the right skill but costs tokens in every request. | The gear next to the search in [Hermes › Skills](hermes.md#skills), palette *Hermes › Skills › Skill settings (description length)* |
| MCP catalog | Servers from the official MCP Registry: search, *Load more*, badges for how a server runs (remote, npm, PyPI, Docker) and an *official* publisher. *Install…* asks for the values the server needs and adds it as untrusted (Hermes asks before each of its tools). Nobody reviews the registry, so install only what you trust. | [Hermes › MCP servers](hermes.md#mcp-servers) › *Catalog* |
| MCP server state | What Hermes' gateway is doing with each server right now: *Connected* (with its tool count), *Connecting*, *Did not connect*, *Not connected*, *Off*, *Needs sign-in* (with *Log in* in the row). Edits, switching and tool selection apply without restarting the gateway; *Log out* removes a server's stored sign-in. | [Hermes › MCP servers](hermes.md#mcp-servers) › *Connected* |
| Prices of paid MCP tools | Your price per tool and a spend limit per chat: Hermes shows the price when asking for approval and asks before every further paid call once a chat would go over the limit. | [Hermes › MCP servers](hermes.md#mcp-servers) › *Edit* › *Prices and spend limit* |
| Update plugins | *Update all* updates every user plugin at once; *Automatic plugin updates* lets Hermes check and install updates in the background. | [Hermes › Plugins](hermes.md#plugins) (*Installed*; the switch in the *Providers* row) |
| Plugin settings | Edit a plugin's settings like `hermes plugins config`. | *Settings* on the plugin's row, palette *Plugin settings* |
| Subagents | How delegated sub-agents get their model (*Delegation mode*), and the routes by model or by profile; whether Hermes resumes a subagent that stopped on a failure by itself, and how many steps one subagent may take. | [Hermes › Models & providers](hermes.md#models--providers) › *Subagents*, palette *Hermes › Models & providers › Subagents* |
| Cron results | Finished runs of cron jobs that deliver to *Cron results in Kyllene*, with unread marks; *Continue* carries a result on in a new conversation. | The clock button next to the bell (with the unread count), *Cron results* in a job's detail, palette *Cron results* (own shortcut in [Settings › Shortcuts](settings.md#shortcuts)); [guide](hermes.md#cron-results) |
| Stop a cron job | Stop the run that is going on now; the schedule stays. | *Stop* in the job's detail in [Hermes › Cron jobs](hermes.md#cron-jobs), or under the running row in [Overview › Timeline](#overview-today-and-timeline) |
| Password vault | The logins, cards and addresses Hermes' browser fills in without the model seeing them: list, add, edit, delete; password managers as login sources, unlock, *Lock all*. | [Hermes › Password vault](hermes.md#password-vault), palette *Hermes › Password vault* |

## Updates, help and first start

| Feature | What it is for | Where |
|---|---|---|
| Updates | Kyllene checks once a day; a new version opens *What's new* and *Update and restart*. With a Hermes older than the version was tested with it offers *Update Hermes and Kyllene* (Hermes first, then Kyllene, each step with its own progress bar; *Only Kyllene* beside it while your Hermes is new enough). A `.deb` / `.rpm` install asks for your password; on Windows the `.msi` update asks for the administrator's OK, then Kyllene closes, a small window shows the Hermes update's progress, and the new Kyllene starts by itself. | Top menu › Help › *Check for updates*, palette *Check for updates* (in the released app) |
| Documentation and What's new | These guides and the release notes of every version; the help can move into its own window. | Top menu › Help, palette *Help › Documentation* / *Help › What's new* |
| Report a bug, suggest an improvement | Forms on GitHub. | Top menu › Help, palette *Help › Report a bug* / *Help › Suggest an improvement* |
| About | Version and the Hermes versions it was tested with. | Top menu › Help › *About*, palette *About* ([Settings › About](settings.md#about)) |
| Support development | A tip on Ko-fi, if you like the app. | Top menu › Help › *Support development ☕*, palette *Help › Support development ☕* |
| Restart and quit | *Restart Kyllene* ends every Kyllene process and starts the app again; *Quit Kyllene* ends it with all its helpers. Optionally, closing the window only hides Kyllene in the tray (a one-time note says so). | Top menu › Help, palette *Restart Kyllene* / *Quit Kyllene*, the tray icon's menu; the tray option in [Settings › Quick capture](settings.md#quick-capture) |
| Memory watchdog | Kyllene adds up its own memory once a minute. At the limit (2 GB by default) it frees memory by itself, without asking and without a notice: it trims caches, lightens old messages and closes the hidden quick capture; windows you can see stay. With *Free memory automatically* off, the bell offers *Free memory* instead, which also closes hidden and unused separate windows (a conversation goes back into the main window with its unsent text). | Automatic; palette *Free memory*; the limit and the switch in [Settings › Appearance](settings.md#appearance) |
| Settings | Everything Kyllene itself remembers; can move into its own window (some tabs then point back to the main window). | The gear in the top bar, `Ctrl+,`, palette *Settings* ([guide](settings.md)) |
| First-run guide | A welcome window on the first start: checks Hermes, helps you connect a model and create a first project, then a short tour that highlights each part of the window. Every step can be skipped. | Opens by itself on a fresh install; Top menu › Help › *First-run guide*, palette *Help › First-run guide* |
| First start | Without Hermes, Kyllene offers *Install Hermes Agent*; without a model, *Connect a model*. When Hermes is installed but does not come up, Kyllene tries twice more and then shows *Hermes could not be started* with the details. | Shown by itself ([troubleshooting](README.md#troubleshooting)) |
