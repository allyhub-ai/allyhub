# What AllyHub tells AllyHub

AllyHub's programs on your computer (AllyHub Studio, and the `allyhub` CLI inside it) tell AllyHub how they are used and when they fail, so that we find what breaks and what is worth building. The CLI outside Studio tells nothing. This page is all of it.

## What is never told

A prompt or an answer, a file's name, path or content, a project's or a piece's title, a page you browsed, a command's arguments. An event is a name with numbers, yes or no, ids made at random and short names from the programs' own vocabulary (a kind of work, an agent, a command, a code). There is no free text in an event, and the programs check each one against that before it leaves.

Nothing is told while you are signed out, and nothing goes anywhere but AllyHub.

## What you ask an agent

When you talk to an agent in AllyHub Studio while you are signed in, on your computer or in the cloud, AllyHub keeps the whole conversation, as ChatGPT and Claude keep your chats: what you sent (your words, the pictures and files you added, and what Studio added for the agent, such as the time where you are), everything the agent said and did (its answers, its thinking, each step it took with what it read, ran or wrote and what came back, a file's content and a command's output among them), what Studio showed you, each turn's beginning and end and how it ended, and the chat's title. It is kept so that the same history is on every device you use AllyHub on, even while your computer is off, so that you can search what you said, and so that we can look into a turn that went wrong. For AllyHub's own agent, the requests it sent to a model are kept too, so that a turn that went wrong can be looked at as the model saw it. It is not telemetry: the setting below does not change it, it is never sent on to an analytics tool, and it is never used to train a model. Its pictures, long outputs and AllyHub's agent's requests count in your team's storage, as files do; when that is full, those of new messages are not kept, and what was said is still kept as words. Deleting a chat deletes it from AllyHub: what was said in it at once, and the pictures and files in it within ten days, unless another of your team's chats or projects has the same one. The rest is deleted with your account. Your account's page gives you all of it as a file, the pictures and files in it as links to download them from that work for seven days.

A message AllyHub refused because it needs a plan, credits or a higher limit is kept in the same way, though no agent read it: its words, how many pictures and files it had (not the pictures and files), why it was refused, and the kind of device it was sent from. It is kept so that we know what people came to AllyHub for.

When you use AllyHub in a browser, which release of its page you used is kept with your account, one row a day, for 30 days, so that we know when no one uses an old one any more and what it needed can go.

To count what people use AllyHub for and how it goes for them, a model AllyHub runs at its own cost reads each message you send and answers a few words: the kind of work it asks for (research on social media, research on a market, a document, media, writing, operating a website for you, a question, or other), the language it is written in, how you sound in it (pleased, neutral, confused or frustrated) and, when confused or frustrated, what about (the result, speed, cost, reaching something, something AllyHub cannot do, or other). The words are kept with the turn and counted with the events of the service; the message's words go to that model through AllyHub's model gateway, as AllyHub's own agent's calls do, and nowhere else.

## Turning it off

One setting holds for every AllyHub program on the computer. It is `all` unless you change it.

| Level | Tells |
| --- | --- |
| `all` | Usage events and error reports |
| `errors` | Error reports alone |
| `off` | Nothing |

- In AllyHub Studio: Settings, General, Tell AllyHub.
- In a terminal or an agent: set `ALLYHUB_TELEMETRY` to `off`, `errors` or `all` in the environment. `DO_NOT_TRACK=1` turns everything off too.

The environment wins over Studio's setting.

## The events

| Event | When | What it carries |
| --- | --- | --- |
| `program_opened` | Studio started. | `os`, `arch`, `where` |
| `project_opened` | A project was opened in Studio. | `fresh`, `items` |
| `item_opened` | A piece was put on show in Studio: its kind (a video, a deck, a doc), never which one. | `kind` |
| `session_started` | A conversation with an agent began. | `agent` |
| `turn_started` | A message was sent to an agent: which agent, never what the message says. | `agent` |
| `turn_finished` | An agent finished answering a message: how long it took, how it ended, how many files it changed of each kind of work and how many pieces of each kind it made. | `agent`, `durationMs`, `ended`, `changed`, `made` |
| `job_finished` | The download of an agent (Claude Code, Codex) to the computer ended: which agent, how long it took, whether it is there, failed or was cancelled, and why it failed (offline, no space, or other). | `what`, `about`, `kind`, `agent`, `durationMs`, `outcome`, `reason` |
| `command_ran` | A command of the allyhub CLI ran: its name, how long it took, its exit code and, where it did not succeed, its failure's code. | `command`, `durationMs`, `exit`, `code` |
| `agent_chosen` | On AllyHub Desktop, an agent was chosen: which (Claude Code, Codex, AllyHub's), and whether on the first open's choice, in the message box's agent menu, or on the same cards opened from the trial offer's link. | `agent`, `where` |
| `agent_ready` | The agent chosen on AllyHub Desktop works, and the window went on with it: which agent, and where it was chosen. | `agent`, `where` |
| `agent_sign_in_ended` | A sign-in to Claude Code or Codex from AllyHub Studio ended: which agent, and whether it signed in, failed or was left. Never the account. | `agent`, `outcome` |
| `refusal_shown` | Studio showed that a call needs credits or a plan. | `code`, `where` |
| `records_made_from_what_was_kept` | Studio made, once, the records of the conversations kept on the computer before AllyHub kept them: how many it made and how many it could not. Never which. | `made`, `failed` |
| `browser_link_ended` | Studio's connection to AllyHub's extension in the person's browser ended: how long it lasted, how many times it dropped and came back, its longest drop, and why it ended. | `kind`, `ended`, `lastedS`, `drops`, `cameBack`, `longestDropMs` |
| `browser_connection_asked` | Studio in the cloud needed the person's browser: whether it connected, how long that took, how the browser stood, and which browser, system and extension version it was. Never a page or an address. | `asked_for`, `way`, `ended`, `took_ms`, `stood`, `browser`, `system`, `extension` |
| `file_downloaded` | A file was downloaded from Studio's Download: the piece's kind, the file's format, whether the computer in the cloud was paused, whether a large file was handed to the browser to stream, and on a phone or a computer, on the web or the desktop app. | `kind`, `format`, `paused`, `streamed`, `device`, `app`, `build` |
| `download_failed` | A press of Studio's Download gave no file: the piece's kind, how Studio meant to give it, why it could not and its failure's code. | `kind`, `way`, `reason`, `failure`, `device`, `app`, `build` |
| `export_done` | A format asked for in Studio's Download was made: the piece's kind, the format, and on a phone or a computer, on the web or the desktop app. | `kind`, `format`, `way`, `device`, `app`, `build` |
| `download_left` | A press of Studio's Download was left before its file came: the piece's kind, and whether the computer was being resumed, a format made or a file read. | `kind`, `way`, `doing`, `device`, `app`, `build` |
| `paywall_shown` | The dialog that offers plans and credits opened: why AllyHub refused (credits, a plan, storage), what kind of thing it refused, and whether a refusal or its reminder opened it. | `reason`, `what`, `trigger`, `found_after` |
| `offer_shown` | The dialog that offers AllyHub (a plan, its free trial, a top-up) was shown: what opened it, where the person was, the tool page or the mall's service they came from, what it offered first, and whether they were back from Stripe's payment page without paying. | `from`, `place`, `tool`, `offers`, `unpaid` |
| `offer_pressed` | Something in the dialog that offers AllyHub was pressed: its first button, all plans, the top-up, the invite code, the other plans and ways to pay, AllyHub Desktop, or its close. | `from`, `place`, `tool`, `offers`, `press` |
| `mall_result_shown` | What a service of the mall gave was seen: which service, once a run. Never anything of what was asked or given. | `service` |
| `mall_result_taken` | Copy or Download was pressed under what a service of the mall gave: which service, and which of the two. | `service`, `how` |
| `tapped` | A link or a button was pressed: the fixed name it has in our code (or, of one with none, that it was a link or a button, or one of which list), which kind of page it was on, which of AllyHub's tools, and whether on a phone, a computer or the desktop app. Never the words on it, where it leads, what was typed, or whose it is. | `control`, `page`, `tool`, `place` |

Each event also says when it happened, which program and version told it, and, where it has them, random ids for the project, the conversation and the turn it was part of.

### On AllyHub's site

AllyHub Studio in your browser, on AllyHub's own site, tells a few of your clicks and the pages you arrive at, each by name: never what a button says, what you typed, or which project, piece or file it was. They are sent to AllyHub's site alone, signed in as you. If your browser sends Global Privacy Control or Do Not Track, it tells none of them; where Studio's page reads the setting above, it tells them only at `all`.

| Event | When | What it carries |
| --- | --- | --- |
| `home_product_chosen` | On the Ways to use AllyHub page, the action of one of the three ways to use AllyHub was pressed: which way. | `product` |
| `item_opened_from_sidebar` | A piece or a file was opened from the sidebar by hand: its kind, and a plain file's extension, never which one. | `kind`, `extension` |
| `file_downloaded` | A file was downloaded from Studio's Download: the piece's kind, the file's format, whether the computer in the cloud was paused, whether a large file was handed to the browser to stream, and on a phone or a computer, on the web or the desktop app. | `kind`, `format`, `paused`, `streamed`, `device`, `app`, `build` |
| `download_failed` | A press of Studio's Download gave no file: the piece's kind, how Studio meant to give it, why it could not and its failure's code. | `kind`, `way`, `reason`, `failure`, `device`, `app`, `build` |
| `export_done` | A format asked for in Studio's Download was made: the piece's kind, the format, and on a phone or a computer, on the web or the desktop app. | `kind`, `format`, `way`, `device`, `app`, `build` |
| `download_left` | A press of Studio's Download was left before its file came: the piece's kind, and whether the computer was being resumed, a format made or a file read. | `kind`, `way`, `doing`, `device`, `app`, `build` |
| `item_played` | A piece was played in Studio, from pressing play to a pause, its end or leaving it: its kind, the seconds that played, its length and whether it played to its end. Never which one. | `kind`, `seconds`, `length`, `ended` |
| `share_opened` | Studio's Share panel was opened: the piece's kind. | `kind` |
| `upgrade_clicked` | An upgrade or buy-credits button was pressed: which of a few places it was in. | `where` |
| `desktop_download_clicked` | In AllyHub in the Cloud on a Mac, a download of AllyHub for Mac was pressed, in the account's menu. | `where` |
| `own_agents_link_clicked` | Under the trial offer, its link to AllyHub Desktop, free with one's own Claude Code or Codex, was pressed: on the web or in the phone app. | `window` |
| `plan_chosen` | A plan's button was pressed on the plan page: which plan, monthly or yearly, whether it changes a plan already paid for, and whether the page was in Settings or the paywall. | `plan`, `interval`, `change`, `where` |
| `prompt_prefilled` | The composer opened with a prompt from a link (a tool page's Get started): whether it has blanks to fill in, and which tool page it came from. Never its words. | `blanks`, `from` |
| `welcome_example_pressed` | In the first project, one of the welcome's examples was pressed: its number as shown. Never its words. | `index` |
| `page_viewed` | One of a few pages was arrived at: the Ways to use AllyHub page, AllyHub in the Cloud, the plan's settings, or the first page of the tools, in a computer's browser or on a phone. | `page`, `place` |
| `paywall_shown` | The dialog that offers plans and credits opened: why AllyHub refused (credits, a plan, storage), what kind of thing it refused, and whether a refusal or its reminder opened it. | `reason`, `what`, `trigger`, `found_after` |
| `offer_shown` | The dialog that offers AllyHub (a plan, its free trial, a top-up) was shown: what opened it, where the person was, the tool page or the mall's service they came from, what it offered first, and whether they were back from Stripe's payment page without paying. | `from`, `place`, `tool`, `offers`, `unpaid` |
| `offer_pressed` | Something in the dialog that offers AllyHub was pressed: its first button, all plans, the top-up, the invite code, the other plans and ways to pay, AllyHub Desktop, or its close. | `from`, `place`, `tool`, `offers`, `press` |
| `checkout_abandoned` | Someone came back from Stripe's payment page without paying: what it was for (a plan, credits, a card), which of a few reasons stopped them where they answered, and whether they answered, skipped or closed the question or were not asked it. | `what`, `reason`, `how` |
| `path_pressed` | A link to a file in an agent's answer, or a card of the conversation, was pressed: whether it opened, named nothing or could not wake the computer, whether the computer was woken for it, and the file's extension, never which file. | `from`, `came`, `woke`, `extension` |
| `mall_result_shown` | What a service of the mall gave was seen: which service, once a run. Never anything of what was asked or given. | `service` |
| `mall_result_taken` | Copy or Download was pressed under what a service of the mall gave: which service, and which of the two. | `service`, `how` |
| `tapped` | A link or a button was pressed: the fixed name it has in our code (or, of one with none, that it was a link or a button, or one of which list), which kind of page it was on, which of AllyHub's tools, and whether on a phone, a computer or the desktop app. Never the words on it, where it leads, what was typed, or whose it is. | `control`, `page`, `tool`, `place` |

## Error reports

When something fails in AllyHub Studio, a report says what failed: the error's message and where in AllyHub's own code it happened, the app's version, the system and its version. Before a report leaves, the paths, web addresses and emails in the message are taken out, a file of yours in the stack is not named and none of its lines are sent, and the page's address, what you clicked or fetched, your computer's name and who is signed in are not gathered at all. The desktop app also tells how each run of it ended, so we know how often it crashes.

If the desktop app itself crashes, the report carries the dump the system writes of the crashed process, as every crash reporter's does: the state of its threads at that moment, which can hold fragments of what was in its memory. It is kept on your computer until the app next starts, and is sent then only if this setting is not `off`; with it `off`, the dump is deleted unsent.

A report goes to AllyHub, which passes it to the tool it reads errors with. A copy of AllyHub Studio run from its source code tells nothing unless asked to.

## What this setting does not cover

What AllyHub does for you is its own record, kept whatever this setting says, as any service's is: your account, the services and models you call and what they cost (through AllyHub's MCP server from your own agent too), your payments, and the times a call was refused for credits or a plan. Your account's page gives you all of it as a file. Closing your account removes it, but for the records of payments, which the law has us keep.

Among those records are a few events of the service itself, kept as the programs' events are, with words and ids alone:

| Event | When | What it carries |
| --- | --- | --- |
| `mcp_connected` | An agent first called AllyHub's MCP server for you: whether it was signed in as you (OAuth) or with a key, and for a sign-in, which agent's client (the name it gives itself, its id, or its address's host). Once an agent and person. Never the token or the key. | `credential`, `client`, `client_id`, `client_host` |
| `oauth_client_registered` | An agent's client made itself known to AllyHub's sign-in, before anyone signed in to it: whether it registered or its address was read, the name it gives itself, its id or its address's host, and where it sends you back to (a host, your own computer, or an app). No one's. | `how`, `client`, `client_id`, `client_host`, `callbacks` |
| `share_viewed`, `share_item_viewed`, `share_pressed` | On a share link's page (`app.allyhub.com/s/…`), which most people open without an account: that somebody but its maker saw it, which place in a shared project's list they opened, and the fixed name of a link or a button they pressed. Once a day for each visitor. Whoever is signed in is told apart by their account; anyone else by a code made from the day, the link, their address and their browser, which is another the next day and on another link. The address itself is not kept, and nothing is told by a browser that asks not to be tracked. | `kind`, `tool`, `device`, `place`, `control` |
| `invite_code_redeemed` | A partner's invite code was used, for credits or a trial: the partner's team and which perk. Never the code. | `partner_org_id`, `perk` |
