# Grove: tools by job

A map for choosing a tool. Each tool's own description has its arguments, limits and results, and it is always more up to date than this page. If a tool here isn't in your list, this firm doesn't have it.

**Tool names:** This page uses the canonical engagement-first names (such as `list_engagements`). The older `*_return*` names (`list_returns`, etc.) still work and do the same thing. Both names appear in `tools/list`.

**Marks:** ✏️ changes something in Grove. ✉️ can email the client, so the preparer has to have said yes to it.

## Find work and people

| Tool | Use it for |
|---|---|
| `get_dashboard` | What needs the firm today: counts, top rows, due dates |
| `list_engagements` | All the firm's work, with filters, sorting and pages. It lists all engagement types: tax returns, bookkeeping, payroll, extensions, amendments and more |
| `list_clients` | Find a client by name or email |
| `search_workspace` | Find something when you don't know if it's a client, an engagement, a message or a file |
| `get_activity_feed` | What has happened across the firm |
| `list_reminders` | Scheduled reminder emails, and the ones that need attention |
| `list_team` | Preparers and their ids, for assigning or filtering |
| `whoami` | Who you're connected as, and in which firm |

## Read one engagement

| Tool | Use it for |
|---|---|
| `get_engagement` | The overview: status, dates, progress, who the clients are, and whether they've signed in. Start here |
| `get_engagement_checklist` | Documents requested, and what's in |
| `get_client_info` | Who is on the return: names, last four of the SSN, filing status, contact details. Tax returns only |
| `list_documents` | Files on the engagement (not their contents). `needs_match` shows files waiting for the preparer to categorize |
| `get_interview` | What the client told Grove's intake interview. Tax returns only |
| `get_engagement_notes`, `get_engagement_activity` | Internal notes and to-dos; what happened and when |
| `get_client_messages` | The conversation with the client on this engagement |
| `get_delivery` | Whether the finished return was sent, viewed and signed. Tax returns only |

## Change one engagement

| Tool | Use it for |
|---|---|
| ✏️ `update_engagement` | Name, preparers, document deadline, lock. `set_preparers` replaces the whole list, so include everyone who stays. For non-tax engagements, `set_due_date` and `clear_due_date` change the due date |
| ✏️ `update_engagement_status` | Set the status. The client's portal reflects it. This pins it, so Grove stops moving the engagement by itself. Use `clear_override` to unpin it, or `pin: false` to set it without pinning |
| ✏️ `add_checklist_item`, `update_checklist_item` | Ask for a document; mark one received or not applicable; edit or delete. The client sees the checklist but isn't emailed. `mark_received` accepts an optional `note` |
| ✏️ `update_document` | Rename, refile, mark reviewed, link to a checklist item, show to or hide from the client. `show_to_client` shares the file with them |
| ✏️ `comment_on_document` | Internal comments on a file |
| ✏️ `add_engagement_note`, `update_engagement_note` | Notes, to-dos, and call or email logs. The client never sees them |
| ✏️ `archive_engagement` | Archive or restore. Archiving ends the client's access. Call it without `confirm` first, and show the preparer what would be cancelled |

## Clients

| Tool | Use it for |
|---|---|
| `get_client` | One client: their work, what's outstanding, contact details, notes |
| `list_client_files` | Every file Grove has for them, inside and outside engagements |
| ✏️ `create_client`, `update_client`, `add_client_note` | Add or edit a client; leave a note that stays with them from year to year |
| ✏️ `create_return` | A blank tax return. It can lead to a charge for the firm; the description says when |
| ✏️ `create_engagement` | Start bookkeeping, payroll, an extension, an amendment, an IRS notice response, or other non-tax work. Pass `engagement_type` as a key (`bookkeeping`, `payroll`, `extension`, `amendment`, `irs_notice`, `tax_resolution`, `quarterly_estimates`, `onboarding`, `other`) or its label (case-insensitive). Optionally pass `template_id` to seed the checklist from a template, `parent_engagement_id` and `relation_kind` (`extends`, `amends`, `concerns`) to link to a parent. Returns `checklist_items_seeded`. Pass `additional: true` to create another engagement of the same type for the same client |

## Reach a client

| Tool | What the client gets |
|---|---|
| ✏️ `add_client_contact` | Nothing yet. It puts them on the return so they can be invited. Tax returns only |
| ✉️ `invite_client_to_portal` | An email with a sign-in link, and access to the engagement |
| ✉️ `notify_client_of_checklist` | One email listing the new checklist items. Tax returns only |
| ✉️ `manage_document_reminders` | Reminder emails about outstanding documents, now (`send_now`) or on a schedule (`enroll`) |
| ✉️ `send_client_message` | Your message in their portal, and an email with a link if they haven't read it after about 15 minutes |
| `list_client_conversations` | Nothing. Finds conversations: unread, or waiting on the firm |
| ✏️ `update_client_conversation` | Nothing. Marks a conversation read or unread, or renames it |

## Engagement templates and series

| Tool | Use it for |
|---|---|
| `list_engagement_templates` | Templates available for the firm, with their type, checklist item count, due-date offset and recurrence settings |
| `list_engagement_series` | Recurring engagement series (e.g. monthly bookkeeping) |
| ✏️ `create_engagement_series` | Start a new recurring series from a template. Pass `template_id`, `client_id`, `first_period_start`. Pass `spawn_first_period: true` to create the first period immediately. Pass `additional: true` to create another series for the same client and template |
| ✏️ `manage_engagement_series` | Control a series: `op: spawn_next` creates the next period, `pause` and `resume` control scheduling, `end` stops the series (requires `confirm: true`; past periods survive but the series cannot be restarted) |

## Only for firms that have them on

| Tool | Use it for |
|---|---|
| ✏️ `request_upload_url`, `upload_return` | [Import a Drake or Lacerte backup](./workflows.md#7-import-a-drake-or-lacerte-backup) |
| `get_import_status` | Follow an import that is still running |
| `get_ai_prep_runs` | Whether a run can start, the runs so far, and their open questions |
| ✏️ `start_ai_prep_run`, `answer_ai_prep_questions`, `stop_ai_prep_run` | [Run AI Prep](./workflows.md#8-run-ai-prep). Starting a run, or answering its questions, spends paid AI time |
| ✏️ `create_prep_attachment_upload`, `attach_prep_file` | Attach a Lacerte starting file or a source document to a return for AI Prep |
