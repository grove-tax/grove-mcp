# Grove: common workflows

Each recipe puts the tools in an order that works. Skip steps the conversation has already covered.

1. [Where everything stands, and who needs follow-up](#1-where-everything-stands-and-who-needs-follow-up)
2. [Follow up with a client](#2-follow-up-with-a-client)
3. [Add to a checklist](#3-add-to-a-checklist)
4. [What's still missing](#4-whats-still-missing)
5. [Get up to speed on a client or engagement](#5-get-up-to-speed-on-a-client-or-engagement)
6. [Start a new client or engagement](#6-start-a-new-client-or-engagement)
7. [Import a Drake or Lacerte backup](#7-import-a-drake-or-lacerte-backup)
8. [Run AI Prep](#8-run-ai-prep)

---

## 1. Where everything stands, and who needs follow-up

1. For a quick answer, call `get_dashboard`. It has counts, what needs the firm, what is waiting on clients, and upcoming due dates, but only the top few rows of each.
2. For the full picture, call `list_engagements` with `sort: "due"` and `limit: 100`, and get the next `page` while `has_more` is true. Narrow it when the question does: `status: "awaiting-documents"` for intake, `preparer: "me"` for their own work, `delivery: "awaiting-client"` for finished returns the client hasn't signed. Each row has the status, due date, last activity, documents uploaded out of the total, and the client's reminder state. Don't call `get_engagement_checklist` for every engagement to find out who is behind.
3. Two more calls show what a status can hide:
   - `list_client_conversations` with `waiting_on_firm: true`: clients who wrote and are waiting for an answer. They need a reply, not a reminder.
   - `list_reminders` with `bucket: "Needs attention"`: clients whose reminder emails failed, or who opted out.
4. Group the answer by whose move it is: **the firm's**, **the client's**, and **clients Grove isn't reaching**. Within the client's group, put first the ones that are due soon, far from complete, and quiet. Give names, dates and links, and say why each needs follow-up. If the list is long, give the totals and the most urgent few, then offer the rest.
5. Offer a next step for the clients you named (workflow 2). Look closer with `get_engagement` or `get_engagement_checklist` only for those.

## 2. Follow up with a client

Call `get_engagement`. Its `client_users` shows, for each client on the engagement, whether they were invited, when they last signed in, and their reminder state. Then pick what fits:

| The client | What fits |
|---|---|
| Is not on the engagement yet | `add_client_contact` (tax returns), then `invite_client_to_portal` |
| Was never invited | `invite_client_to_portal` |
| Was invited but never signed in | `invite_client_to_portal` with `resend: true` |
| Has documents outstanding and is enrolled in reminders | `manage_document_reminders` with `send_now` |
| Has documents outstanding and is not enrolled | `manage_document_reminders` with `enroll`, which emails them on the engagement's schedule. Add `send_now` if they should get one today |
| Needs to hear something specific | `send_client_message`, with the wording agreed first |
| Paused reminders or opted out | No reminder. Give the preparer the client's phone and email from `get_client`, and draft what to say |
| Isn't getting emails (they fail) | Ask for the right address, then `update_client` |

- Reminder emails use the firm's template, so you can't add a personal line. If the preparer wants one, suggest a portal message.
- Before you send, check that the client isn't the one waiting: look at unread messages and at items marked `client_provided`.
- Several clients: list who gets what, get one yes for the list, then send one at a time and report each result, including the refusals.
- When the preparer calls or emails outside Grove, offer to log it with `add_engagement_note` (`type: "call"` or `"email"`), so the team can see it.

## 3. Add to a checklist

1. Call `get_engagement_checklist`, so you don't ask twice for the same thing.
2. Add each document with `add_checklist_item`. Name it so the client knows exactly what to send ("2025 property tax bill for the rental", not "tax bill"). The client sees the name and the details.
3. Adding an item sends nothing. Once **all** the new items are on, ask whether to tell the client. For tax returns, call `notify_client_of_checklist` once: one email covers everything new. Grove refuses it for a client who has never signed in; invite them instead.

To change or remove items, use `update_checklist_item`. When a document came in another way, use `mark_received` (you can pass an optional `note` for internal tracking). When it doesn't apply this year, use `mark_not_applicable` with a reason, not `delete`, so the history stays.

## 4. What's still missing

Call `get_engagement_checklist` and read `status`:

| Status | Meaning |
|---|---|
| `pending` | Not in yet. This is what's missing |
| `client_provided` | The client says they already sent it another way. Help the preparer find it; don't ask the client again |
| `uploaded` | It's in, and waiting for the preparer |
| `completed`, `not_relevant` | Done, or not needed |

`details` tells apart several of the same form (three W-2s from three employers), so use it whenever you list documents. Separate required items from the rest.

If the preparer wants an email for the client, draft it from this list and name each document. Don't invent a deadline, or a reason the document is needed. Then offer the ways it can go out: Grove's own reminder (the firm's wording), a portal message (your draft), or the preparer's own email.

"Who still hasn't sent a 1095-A?" needs one `get_engagement_checklist` call per engagement. Narrow the list first with `list_engagements`, and tell the preparer if it will take a while.

## 5. Get up to speed on a client or engagement

- **A client:** `get_client` for who they are, all their work, what's outstanding, portal access, and recent notes and activity. `list_client_files` for every file Grove has for them, inside and outside engagements.
- **An engagement:** `get_engagement` first. Then only what the question needs: `get_client_info` (taxpayer, spouse, dependents, filing status—tax returns only), `get_interview` (what the client told intake—tax returns only), `get_engagement_notes`, `get_client_messages`, `list_documents`, `get_delivery` (tax returns only).
- Lead with what matters now: what's blocking it, whose move it is, and when it's due. Link to the engagement.

## 6. Start a new client or engagement

1. Look for the client with `list_clients` first. Grove doesn't stop duplicates.
2. `create_client`, if they're new. Nobody is emailed.
3. For a tax return: `create_return` with the form and tax year. Its description says when a firm is charged for a return; tell the preparer before you create one. For other work: `create_engagement` with the `engagement_type` (key such as `bookkeeping`, `payroll`, `extension`, `amendment`, `irs_notice`, or case-insensitive label). Optionally pass `template_id` to seed the checklist from a template, or `parent_engagement_id` and `relation_kind` to link it to another engagement. The result includes `checklist_items_seeded`.
4. To let the client in: `add_client_contact` (tax returns), then `invite_client_to_portal` after a yes.
5. For recurring work (e.g. monthly bookkeeping), use `create_engagement_series` with a template instead of creating each engagement manually.

If the client was in the firm's tax software last year, an import is usually better than a blank return, because it brings last year's details and builds the checklist. To create another engagement of the same type for the same client, pass `additional: true`.

## 7. Import a Drake or Lacerte backup

1. Check that you have `request_upload_url`, before you ask for the file or promise an upload link. If you don't, stop here: this firm imports in Grove, under **Create Return**, then the tax software. Say that, and help with the export if they need it: [Drake](./file-formats/drake.md), [Lacerte](./file-formats/lacerte.md). Imports from other tax software, and from last year's PDF, always start in Grove.
2. Find out the software and its version. `tax_year` is the year of the program that made the backup, not the year being prepared: a Drake 2025 backup is `tax_year: 2025`, and Grove creates 2026 returns from it. If you don't know the version, ask. A wrong year makes returns for the wrong season.
3. Call `request_upload_url` with the source and file name.
4. Get the file to `upload_url`. If you have shell access and the preparer gave you the path, run the `curl` command in `instructions`. Otherwise show them the command exactly as it is, and wait until they say it finished. The link works once, for two hours. Treat it as a secret.
5. Call `upload_return` with the `storage_path`. It can take several minutes.
6. Read `status`:
   - `completed`: list the returns with their links.
   - `partially_completed`: list what came in, and send the preparer to the import history in Grove for the rest.
   - `processing`: it's still running. This isn't a failure. Call `get_import_status` with the `jobId`. **Never call `upload_return` again for the same file**; that starts a second import. After three or four checks, stop and send the preparer to the import history in Grove.

## 8. Run AI Prep

1. Check that you have `get_ai_prep_runs`. If you don't, AI Prep isn't available over this connection; link the preparer to the return in Grove. If you do, call it: it says whether a run can start, where the draft can go, and which documents are still outstanding.
2. Tell the preparer the destination and what's missing. Starting confirms the return is ready without those documents, and the run uses paid AI time. Wait for a yes.
3. Call `start_ai_prep_run`. Runs take a while: say so, give the link, and check back when asked instead of polling.
4. If the run has questions, show them to the preparer word for word and send back **their** answers with `answer_ai_prep_questions`. The answers shape the return, so don't answer for them, even when the answer looks obvious.
