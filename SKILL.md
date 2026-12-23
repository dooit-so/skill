---
name: dooit
description: >-
  Plan the user's Dooit tasks – their lists and their Today. Use when the user
  asks what's on their plate, wants something added to their to-do list, asks
  you to plan, reschedule or clear their day, mentions their tasks or lists,
  or wants help planning a week. Works through Dooit's remote MCP server –
  reads the user's real tasks and writes to them, in the user's own timezone.
---

# Dooit – plan the user's tasks

Dooit is a minimal, keyboard-first personal task manager made of **lists**
and **Today**. That is the whole model: there are no statuses, no saved
filters, no kanban columns and no goals.

- **A task is in one list, or in none.** The user's lists have a sidebar
  order, and each list has its own order.
- **All** shows every task, with a list or without, in one order. A list
  shows its part of it.
- **A task may have a date** (and a repeat). That's all a date does: it
  doesn't move the task out of its list.
- **Today** shows every task dated today or earlier, from every list, in an
  order of its own that the user sets. A task the user dates today joins the
  end of it.
- **Nothing is ever overdue.** An open task dated before today stays on Today.
- **Done tasks leave the app's lists at once.** `list_tasks` still returns the
  ones ticked off today. A repeating task ticked off is done for today; the
  next day it comes back open, dated its next occurrence.

The tools call lists "projects" in their names and ids (`list_projects`,
`projectId`) – it's the same thing.

It is one person's tasks – no teams, no assignees, no sprints. You are that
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
app – ask them to open app.dooit.so once, then retry.

## The two rules that prevent most mistakes

**1. Call `list_projects` first, every conversation.** It returns today's date
in the user's timezone and their lists, with the ids writes need. Ids are account-scoped and unguessable. Never invent one,
and never reuse one you remember from an earlier session.

**2. Dates are the user's, not yours.** Everything is ISO `YYYY-MM-DD`
interpreted in the user's IANA timezone. Derive "tomorrow" and "next Friday"
from the `today` field – never from your own clock, and never from UTC.
Getting this wrong silently files work on the wrong day.

## The jobs and their tools

Every task comes back as a terse row: `id`, `name`, `list` (`{ id, name }`,
or `null` for no list), `date` (`null` when it has none), `repeats` (the rule in words), `done`, and
`doneOn` once it's ticked off.

**"What's on my plate?"** – `list_tasks` with `list: "today"`. It returns
Today in its order: the open tasks and the ones ticked off today
(`done: true`). Pass `done: false` for the open ones only.

**"Show me X"** – `list_tasks` with `list` set to a list id gives that list in
its order, as the app shows it, and `list: "all"` every task as the app's All
does. Leave `list` out for every task grouped by list: the ones without one,
then each list in sidebar order, completed ones too. `done: true` gives ticked-off tasks instead – earlier days' too, latest
first. `dateFrom` / `dateTo` keep the tasks dated in a range ("this week").
Reach for `get_task` when the user asks about one task's detail.

**"Add this"** – `create_task` with `name`, and optionally `description`,
`projectId`, `date`, `repeat` and a `position`. Defaults are no list, no
date, at the bottom. Worth knowing:

- **No date is an honest answer.** Work for sometime has no
  date. Don't invent a date to make a task look planned.
- **Ask which list before guessing** when it isn't obvious; no list is the
  right answer when the user doesn't care.
- **Repeats are structured, and carry their own prose.** Pass `repeat: {
  rule: { granularity, interval, anchor, … }, text: "Every Monday" }`. `text`
  is what the user reads on the task, so write it the way they said it. A
  `date` with it is the first occurrence.
- **Descriptions are Markdown (GFM).** Headings, lists, task lists
  (`- [ ]`), links, code – they render in the app, and `get_task` returns the
  description as Markdown too.
- **A task's files live in its description.** An image is
  `![name](https://app.dooit.so/files/fl-…/name.webp?…)`, any other file a link
  `[name.pdf](https://app.dooit.so/files/fl-…?…)`. `get_task` signs each link
  so it opens for an hour; call it again for fresh ones. You can't upload
  files through the tools, but you can keep them: `description` on
  `update_task` replaces the whole text, so carry every file link from
  `get_task` over as it is, or that file leaves the task.

**"Put it on today / take it off today / move it to Friday"** – `update_task`
with `date`: `"today"` puts it on Today, an ISO date moves it to that day, and
`null` takes the date off (and the task off Today). On a repeating task a date
moves just its next occurrence and keeps the rule; `repeat: null` makes it a
one-off, and `date: null` clears both.

**"Move it to Work"** – `update_task` with `projectId` puts it at the end of
that list; `projectId: null` takes it out of its list. Its date doesn't change.

**"Put it first / order this list / put X after Y"** – `position`, on
`create_task`, `update_task` and `move_tasks`. It orders lists, never Today,
and never changes a date:

- `"top"` or `"bottom"` – an end of the task's own list.
- `{ aboveTaskId }` / `{ belowTaskId }` – next to another task, with an id from
  a read. That also moves the task into the neighbour's list, the same as
  dragging it there. Next to a task without a list, it leaves its own.

To set a whole order – "Work: A, then B, then C" – use `move_tasks` with the
ids in that order and one `position` for the block: `"top"` when they're all
in one list already, or next to a task to gather them into its list. It is all
or nothing and counts as one write. Today's order is the user's own – the
tools can't change it, so if they ask, say so.

**"Done"** – `set_task_done` with `done: true` (or `false` to reopen). For an
ordinary task it's idempotent, so a double call is harmless. A repeating task
is ticked off for today and comes back on its next date the next day – call
it once, and don't create the next one yourself.

**"Get rid of it"** – `archive_task` by default. It's a reversible delete:
the task leaves its list and Today and comes back with `restore: true`, for 30
days. Reach for `delete_task` only when the user has explicitly said
permanent; it refuses the first call and requires `confirm: true` on the
second, and that gate exists so you ask a human, not so you retry.

**"Organize this"** – `create_project` makes a list (emoji defaults to 📁),
and `update_project` changes its name, emoji, description or done state.
Completing a list keeps its tasks: they stay in it, off All and Today until
it's open again. Lists are areas, not milestones – one per ongoing area of life or work.

## Operating doctrine

1. **Reads are cheap – use them.** Read the lists before you plan, and re-read
   after a batch of writes rather than assuming your model of them is still
   right. Reads aren't rate limited.
2. **Batch thoughtfully, not blindly.** Writes are capped at 30/minute per
   account. That's plenty for a person planning a week with you, and not enough
   to import a backlog – if the user wants a bulk import, tell them so rather
   than half-finishing one.
3. **Don't reorganize unasked.** Renaming lists, re-emojiing, bulk-dating
   tasks, or archiving "stale" ones are the kinds of tidy-up that feel helpful
   and read as vandalism on someone's personal system. Propose; don't perform.
4. **Say what you did.** After a batch, name the tasks you touched. The app is
   the source of truth and the user will be looking at it.
5. **Surface, don't nag.** If Today is long – unfinished work stays on it from
   earlier days – say so once, plainly, with the count, then let the user
   decide.

## Named plays

- **"Plan my day"** – `list_tasks` with `list: "today"`, then the lists for
  undated work worth pulling in. Propose a shortlist; put only what the user
  agrees to on Today with `update_task` and `date: "today"`.
- **"Plan my week"** – `list_tasks` with `dateFrom` today and `dateTo` six days
  on for what's already dated, and the lists for the rest. Propose which tasks
  go on which day, keeping busy days light. With the user's yes, date each one
  with `update_task`.
- **"Clear my day"** – read Today, then move what the user picks to a later
  date (`update_task` with `date`) or take the date off (`date: null`). Don't
  blanket-move; ask what actually moves.
- **"Weekly review"** – `list_tasks` with `done: true` for what got finished
  (each row has `doneOn`), `list: "today"` and the week ahead for what's
  coming, and the lists for what didn't move. Then help the user plan next
  week.
- **"Capture this"** – from a conversation, a doc or a meeting: one
  `create_task` per real commitment, with the context in `description` so the
  task still makes sense in a week. No date unless one was said; no list
  unless it's clear.

## Failure modes

Errors name their own next step; two are typed and mean different things:

- `[PREMIUM_REQUIRED]` – the account is on the free plan (or its Premium
  lapsed), and the MCP connection is Premium only, reads included. **Do not
  retry.** Tell the user they can upgrade to Dooit Premium ($5/month or
  $50/year) from the account menu in the app, then reconnect.
- `[RATE_LIMITED]` – wait the stated seconds, then retry.

A "not found" or "No list with id" almost always means a stale id: re-run
`list_projects` or `list_tasks` and retry with a current one. A refused
`position` says why: tasks in different lists need a neighbour rather than
`"top"` or `"bottom"`, and an archived task has to be restored first.
