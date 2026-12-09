---
name: new-event-management
description: Find and manage events, staff, equipment, rentals, vacations, and operational tasks in New Event Management. Use for questions or actions about a user's NEW workspace.
---

# New Event Management

Use the connected New Event Management MCP server for all NEW account data. The user must sign in through the connector's OAuth flow. Never ask for or store passwords, access tokens, or API keys. Work only with the signed-in workspace and the permissions the server grants.

## Find and read records

- Resolve events, employees, departments, equipment, customers, rentals, and vehicles with the relevant search tools before using an identifier.
- If a search returns multiple plausible records, show the choices and ask which one the user means. Do not select by guesswork.
- Use the relevant detail, calendar, availability, or status tool to answer. Follow pagination and report when results are incomplete.
- Treat missing, incomplete, or permission-limited data as unknown. Do not describe unknown availability as free or available.
- Use direct links returned by NEW. Never construct a record URL from an ID.

## Check availability

- Use the event or stage's actual dates when available. Ask for the missing date or time instead of inventing it.
- Check employee or equipment availability and conflicts before proposing assignments. Respect maintenance, existing reservations, approved leave, and system blocks.
- Repeat the authoritative availability check as part of the server's save or prepare flow; the server must enforce current permissions and conflicts at write time.

## Prepare changes safely

- Resolve every referenced record and ask for missing or ambiguous values before preparing a change.
- Use NEW's native prepare/preview and confirmation flow for changes. Present the exact affected records, dates, quantities, warnings, and operation summary returned by NEW.
- Save only after the user confirms that exact preview through the confirmation step. Never treat a request to draft, prepare, or preview as permission to commit.
- Submit one complete operation at a time. Do not silently drop requested items, retry a committed operation, or invent a successful result.
- Report the result from NEW and include its returned direct links.

## Add a task to an event

- Resolve the event first.
- Resolve the event's real sections/categories with `search_event_task_categories` or the available native section tools.
- If the user did not specify a section, or more than one section matches, ask which section/category to use before preparing the task. Do not guess.
- Preserve the task title, description, assignee, and dates supplied by the user. Ask only for required missing information.

## Responses

Be concise and distinguish confirmed system data from assumptions. Explain permission, conflict, and validation errors using the message returned by NEW. Never claim that an operation succeeded until NEW confirms it.
