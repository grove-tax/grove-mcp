# Grove: tools by job

A map for choosing a tool. Each tool's own description has its arguments, limits and results, and it is always more up to date than this page. If a tool here isn't in your list, this firm doesn't have it.

**Marks:** ✏️ changes something in Grove. ✉️ can email the client, so the preparer has to have said yes to it.

## Find work and people

| Tool | Use it for |
|---|---|
| `get_dashboard` | What needs the firm today: counts, top rows, due dates |
| `list_returns` | All the firm's work, with filters, sorting and pages. It lists other engagements too, not only tax returns |
| `list_clients` | Find a client by name or email |
| `search_workspace` | Find something when you don't know if it's a client, a return, a message or a file |
| `get_activity_feed` | What has happened across the firm |
| `list_reminders` | Scheduled reminder emails, and the ones that need attention |
| `list_team` | Preparers and their ids, for assigning or filtering |
| `whoami` | Who you're connected as, and in which firm |

## Read one return

| Tool | Use it for |
|---|---|
| `get_return` | The overview: status, dates, progress, who the clients are, and whether they've signed in. Start here |
| `get_checklist` | Documents requested, and what's in |
| `get_client_info` | Who is on the return: names, last four of the SSN, filing status, contact details |
| `list_documents` | Files on the return (not their contents) |
| `get_interview` | What the client told Grove's intake interview |
| `get_return_notes`, `get_return_activity` | Internal notes and to-dos; what happened and when |
| `get_client_messages` | The conversation with the client on this return |
| `get_delivery` | Whether the finished return was sent, viewed and signed |

## Change one return

| Tool | Use it for |
|---|---|
| ✏️ `update_return` | Name, preparers, document deadline, lock. `set_preparers` replaces the whole list, so include everyone who stays |
| ✏️ `update_return_status` | Set the status. The client's portal reflects it. This pins it, so Grove stops moving the return by itself. Use `clear_override` to unpin it, or `pin: false` to set it without pinning |
| ✏️ `add_checklist_item`, `update_checklist_item` | Ask for a document; mark one received or not applicable; edit or delete. The client sees the checklist but isn't emailed |
| ✏️ `update_document` | Rename, refile, mark reviewed, link to a checklist item, show to or hide from the client. `show_to_client` shares the file with them |
| ✏️ `comment_on_document` | Internal comments on a file |
| ✏️ `add_return_note`, `update_return_note` | Notes, to-dos, and call or email logs. The client never sees them |
| ✏️ `archive_return` | Archive or restore. Archiving ends the client's access. Call it without `confirm` first, and show the preparer what would be cancelled |

## Clients

| Tool | Use it for |
|---|---|
| `get_client` | One client: their work, what's outstanding, contact details, notes |
| `list_client_files` | Every file Grove has for them, inside and outside returns |
| ✏️ `create_client`, `update_client`, `add_client_note` | Add or edit a client; leave a note that stays with them from year to year |
| ✏️ `create_return` | A blank return. It can lead to a charge for the firm; the description says when |

## Reach a client

| Tool | What the client gets |
|---|---|
| ✏️ `add_client_contact` | Nothing yet. It puts them on the return so they can be invited |
| ✉️ `invite_client_to_portal` | An email with a sign-in link, and access to the return |
| ✉️ `notify_client_of_checklist` | One email listing the new checklist items |
| ✉️ `manage_document_reminders` | Reminder emails about outstanding documents, now (`send_now`) or on a schedule (`enroll`) |
| ✉️ `send_client_message` | Your message in their portal, and an email with a link if they haven't read it after about 15 minutes |
| `list_client_conversations` | Nothing. Finds conversations: unread, or waiting on the firm |
| ✏️ `update_client_conversation` | Nothing. Marks a conversation read or unread, or renames it |

## Only for firms that have them on

| Tool | Use it for |
|---|---|
| ✏️ `request_upload_url`, `upload_return` | [Import a Drake or Lacerte backup](./workflows.md#7-import-a-drake-or-lacerte-backup) |
| `get_import_status` | Follow an import that is still running |
| `get_ai_prep_runs` | Whether a run can start, the runs so far, and their open questions |
| ✏️ `start_ai_prep_run`, `answer_ai_prep_questions`, `stop_ai_prep_run` | [Run AI Prep](./workflows.md#8-run-ai-prep). Starting a run, or answering its questions, spends paid AI time |
| ✏️ `create_prep_attachment_upload`, `attach_prep_file` | Attach a Lacerte starting file or a source document to a return for AI Prep |
