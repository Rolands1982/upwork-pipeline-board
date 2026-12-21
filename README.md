# Upwork pipeline board

A one-page lead pipeline for Upwork, built as a [Claude](https://claude.ai) artifact. An hourly Claude scan writes matching jobs to the board. You mark each job (want a draft, skip with a reason, applied, hired or lost), and the board keeps the status for the next scan.

## What it does

- Tracks jobs by status: to decide, drafting, applied, won or lost, skipped.
- Adds a job by pasting its Upwork link. The board opens the job through the Upwork connector, scores it and writes a short summary.
- Writes a proposal draft on request. You review and send every proposal yourself: nothing is sent from the board.
- Quick filter buttons at the top (Power Platform, Power Automate, Power Apps, Copilot Studio, Claude Code) show only the board's jobs that mention that tool in the title, summary or draft. Power Platform also covers Power Apps, Power Automate, Dataverse and Copilot Studio. Click again to clear.
- Records skip reasons, so later scans learn which jobs to score lower.

## How it runs

The page uses the Claude artifact runtime (`window.claude.use(...)`):

| Capability | Used for |
|---|---|
| `db` | The `jobs` collection (doc id = Upwork job id) and the private `config/settings` document |
| `user` | Checks whether the viewer may edit |
| `mcp` | Upwork connector, read-only: `upwork__list_accounts`, `upwork__find_jobs` |
| `sample` | Claude scores jobs and writes drafts |

It only works inside Claude. Opened on its own, the page shows the empty layout.

## Private settings

Your own scoring rules, proposal templates, proof points and rates are not in this code. They live in the artifact's database, in the document `config/settings`:

```json
{
  "rules": "How to score a job 0-10, hard skips, what counts as priority...",
  "draft_guide": "Proposal templates, writing rules, proof points, bid rules..."
}
```

Without that document, the board uses the generic defaults in `index.html`.

## Job document fields

`title`, `url`, `status` (new, draft, ready, applied, viewed, interview, hired, lost, skipped), `score`, `priority`, `tag`, `template`, `budget`, `client`, `proposals`, `note`, `found`, `draft`, `bid`, `skip_reason`, `skip_note`, `applied_at`, `manual`, `needs_enrich`.
