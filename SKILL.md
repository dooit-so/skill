---
name: dooit
description: >-
  Run the user's Dooit task board — plan their day, capture and schedule tasks,
  and work a weekly review. Use when the user asks what's on their plate, wants
  something added to their to-do list, asks you to reschedule or clear their
  day, mentions their board, tasks or projects, or wants help planning a week.
  Works through Dooit's remote MCP server — reads the real board and writes to
  it, in the user's own timezone.
---

# Dooit — run the user's task board

Dooit is a minimal, keyboard-first personal task manager. Every task is in
one of the user's statuses, may belong to a project, and can carry a due date
or a recurring rule. The statuses are the user's own and shared by all their
projects: Todo, where new work lands, any they added (a Backlog, Doing,
Waiting, Someday…), and two fixed ones that close the list – Scheduled, which
holds every open task dated after today, and Done. That is the whole model:
there are no kanban columns and no goals. The user may keep saved filters
in the app's sidebar (sets of statuses and projects); there are no filter
tools – read the same with `list_tasks`.

It is one person's board — no teams, no assignees, no sprints. You are that
person's hands: everything they can do by clicking, you can do by calling, on
the same data, with their permissions.

## Setup (once)

The user needs a Dooit Premium account (app.dooit.so; $5/month or $50/year).
The MCP connection is a Premium feature: on a free account every tool, reads
included, answers `[PREMIUM_REQUIRED]`. Connect the remote MCP server:

- **Claude Code:** `claude mcp add --transport http dooit https://app.dooit.so/mcp`
- **Claude Desktop / claude.ai / ChatGPT:** add a custom connector with URL
  `https://app.dooit.so/mcp`
- **Cursor / VS Code / others:** standard remote MCP config, same URL

OAuth sign-in, no API keys. If a tool answers that no Dooit account exists for
this login, the user authenticated with an identity that has never opened the
app — ask them to open app.dooit.so once, then retry.

## The two rules that prevent most mistakes

**1. Call `get_board` first, every conversation.** It returns today's date in
the user's timezone plus their statuses, in their order, and their projects,
which every write needs. Ids are account-scoped and unguessable. Never invent
one, and never reuse one you remember from an earlier session — projects get
archived and statuses get renamed. A status can also be named: names are
unique per account, any case, so `status: "Doing"` works wherever a
`statusId` does.

**2. Dates are the user's, not yours.** Everything is ISO `YYYY-MM-DD`
interpreted in the user's IANA timezone. Derive "tomorrow" and "next Friday"
from the `today` field `get_board` returns — never from your own clock, and
never from UTC. Getting this wrong silently files work on the wrong day.

## Statuses and dates

`get_board` gives each status a `type`: `"todo"` (the default), `"custom"`
(one of the user's own), `"scheduled"` or `"done"`, and `inFocus`, whether the
app's Focus mode shows it. Read the names – they say how the user works. A
status kept out of Focus (a Someday, say) holds work put away on purpose.

- **Scheduled is set by a date, never by hand.** A date after today files an
  open task there. On its day it moves to the status `whenDue` names (Todo
  unless the user picked another), and so does a scheduled task whose date is
  cleared. Asking for Scheduled without a date after today is refused.
- **Other statuses keep their tasks.** A task in Doing with today's date, or
  no date, stays in Doing; only a date after today moves it out.
- **Nothing is ever overdue.** An unfinished task whose date has passed gets
  today's date at the user's day change – routines too, which keep their rule.
  What was due yesterday is in today's list.

## The jobs and their tools

**"What's on my plate?"** — `get_agenda`. One call returns `dueToday` (today's
list: everything dated today or earlier), `upcoming` (the next 7 days) and
`unscheduled` (every open task with no date, in status order). Don't
reconstruct this from several `list_tasks` calls; it is cheaper and it is the
shape the user thinks in. Like the app's All page, it leaves out the tasks of
projects marked complete; `list_tasks` with that `projectId` still reaches
them. An unscheduled task in a status out of Focus is put away – don't pull it
into a day unless the user asks.

**"Show me X"** — `list_tasks` filters by project (`projectId`, or `noProject`
for loose tasks), status (`statusId`), completion (`done`), archive
state (`includeArchived`) and date range (`dueOnOrBefore` / `dueOnOrAfter`),
with a `limit`. It returns terse rows without descriptions, open tasks in
board order (top to bottom within each status; Scheduled soonest first).
`day: "today"` (or an ISO date) returns one day's list instead, in its own
order — today's list, or that day's list for a later date. Reach for
`get_task` when the user asks about one task's detail.

**"Add this"** — `create_task` with `name`, and optionally `description`,
`projectId`, `status` (a name) or `statusId`, `schedule`, and a place
(below). Defaults are no project, no date, and Todo, at the bottom of it.
Worth knowing:

- **Scheduling routes the task for you.** A date after today puts it in
  Scheduled; when that date arrives it moves to the `whenDue` status. Don't
  also pass a status to mimic that – the date does it.
- **"Someday" is a status, if the user has one.** For work put away for
  sometime, use the status they keep for it (often out of Focus) and no
  `schedule`. If they have none, Todo with no date is the honest place; don't
  invent a status name.
- **Recurring rules are structured, and carry their own prose.** Pass
  `schedule: { type: "recurring", recurringRule: { granularity, interval,
  anchor, … }, recurringText: "Every Monday" }`. `recurringText` is what the
  user reads on the card, so write it the way they said it.
- **Descriptions are Markdown (GFM).** Headings, lists, task lists
  (`- [ ]`), links, code — they render in the app exactly as you'd expect,
  and `get_task` returns the description as Markdown too.
- **A task's files live in its description.** An image is
  `![name](https://app.dooit.so/files/fl-…/name.webp?…)`, any other file (a
  PDF, a recording) a link `[name.pdf](https://app.dooit.so/files/fl-…?…)`.
  `get_task` signs each link so it opens for an hour; call it again for fresh
  ones. You can't upload files through the tools, but you can keep them:
  `description` on `update_task` replaces the whole text, so carry every file
  link from `get_task` over as it is, or that file leaves the task.

**"Move / rename / reschedule"** — `update_task`. Only the fields you pass
change. `schedule: null` clears the date or recurrence; `projectId: null` pulls
the task out of its project. `status` or `statusId` moves it alongside other
changes, and wins over the date's routing in the same call.

**"Move it to Doing"** — `set_status` with the task's `id` and the status's
name, any case. It leaves the date as it is. `"Done"` ticks the task off, as
`set_task_done` does. Scheduled can't be set this way: give the task a date
after today with `update_task` instead.

**"Put it first / move it up / order my day"** — a task has a place in two
orders, so first work out which one the user means:

- **`columnPosition`** — its place within its status, as the user's Plan
  view stacks them. Read it with `list_tasks` + `statusId`.
- **`dayPosition`** — its day: today's list (everything due today or earlier),
  or that day's list for a later date. Read it with `list_tasks` +
  `day`. Open, dated tasks only.

"My day" and "today's list" mean `dayPosition`; a project or a status means
`columnPosition`. When it's unclear, set both — unless the task has no date,
in which case it only has its place in its status. Each takes `"top"`,
`"bottom"`, or `{ aboveTaskId }` / `{ belowTaskId }` with an id from the
matching read, on `update_task` or `create_task`. Naming a neighbour also
moves the task into that neighbour's status or day, the same as dragging it
there, so "put X right after Y" is one call; don't add a `statusId` or
`schedule` that disagrees with it. Done is ordered by completion time and
Scheduled by date, so neither takes a position.

To set a whole order — "today: A, then B, then C" — use `move_tasks` with the
ids in that order and a place for the block, e.g. `dayPosition: "top"`. It is
all or nothing and counts as one write. If a day move would give a repeating
task a new date, the call fails asking for `keepRecurring`: ask the user
whether the rule stays (`true` moves just this occurrence, `false` makes it a
one-off), then retry. Never answer that for them.

**"Done"** — `set_task_done` with `done: true` (or `false` to reopen). It's
idempotent, so a double-call is harmless. Completing a recurring task moves it
on to its next date, in Scheduled – don't create the next one yourself.

**"Get rid of it"** — `archive_task` by default. It's a reversible soft-delete:
the task leaves the board and comes back with `restore: true`. Reach for
`delete_task` only when the user has explicitly said permanent; it refuses the
first call and requires `confirm: true` on the second, and that gate exists so
you ask a human, not so you retry.

**"Organize this"** — `create_project` (emoji defaults to 📁) and
`update_project` for name, emoji, description or done state. Projects are
buckets, not milestones — one per ongoing area of work, not one per deliverable.

## Operating doctrine

1. **Reads are cheap — use them.** Read the board before you plan, and re-read
   after a batch of writes rather than assuming your model of it is still
   right. Reads aren't rate limited.
2. **Batch thoughtfully, not blindly.** Writes are capped at 30/minute per
   account. That's plenty for a person planning a week with you, and not enough
   to import a backlog — if the user wants a bulk import, tell them so rather
   than half-finishing one.
3. **Don't reorganize unasked.** Renaming projects, re-emojiing, bulk-moving
   tasks between statuses, or archiving "stale" tasks are the kinds of tidy-up that feel
   helpful and read as vandalism on someone's personal system. Propose; don't
   perform.
4. **Say what you did.** After a batch, name the tasks you touched. The user's
   board is the source of truth and they'll be looking at it.
5. **Surface, don't nag.** If today's list is long – unfinished work rolls
   into it from earlier days – say so once, plainly, with the count, then let
   the user decide.

## Named plays

- **"Plan my day"** — `get_agenda`, then propose a shortlist: today's list
  first, then a couple of unscheduled items worth pulling in, from statuses in
  Focus rather than ones put away. Schedule only what the user agrees to, then
  — if they want an order — set it with one `move_tasks` call
  (`dayPosition: "top"`).
- **"Clear my day"** — pull today's open tasks, then `update_task` to push what
  the user picks to a real date. Don't blanket-move; ask what actually moves.
- **"Weekly review"** — `list_tasks` with `done: true` and a `dueOnOrAfter` of
  Monday for what got finished, `get_agenda` for today's list and what's
  coming, and the unscheduled pile for what didn't move. Then help the user
  date next week's work.
- **"Capture this"** — from a conversation, a doc or a meeting: one
  `create_task` per real commitment, with the context in `description` so the
  task still makes sense in a week. Ask which project before guessing.

## Failure modes

Errors name their own next step; two are typed and mean different things:

- `[PREMIUM_REQUIRED]` — the account is on the free plan (or its Premium
  lapsed), and the MCP connection is Premium only, reads included. **Do not
  retry.** Tell the user they can upgrade to Dooit Premium ($5/month or
  $50/year) from the account menu in the app, then reconnect.
- `[RATE_LIMITED]` — wait the stated seconds, then retry.

A "not found" almost always means a stale id: re-run `get_board` or
`list_tasks` and retry with a current one. An invalid-status error means the
`statusId` isn't one of this user's statuses – same fix. An unknown status
name lists the ones there are. Scheduled refused means the task has no date
after today: give it one with `update_task`.
