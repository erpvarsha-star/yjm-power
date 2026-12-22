# Architecture

## Parts
| Part | Where | In this repo |
|---|---|---|
| Phone app (installable web app) | GitHub Pages, from `main` | Yes |
| Backend (`Code.gs`, `Index.html`, `Staff.html`) | Apps Script bound to the Sheet | No |
| Database | Private Google Sheet "Master Execution & Delegation OS" | No |

## Files
- `index.html`: the whole app (HTML, CSS, JavaScript)
- `sw.js`: offline cache, network first. Raise the `V` number on every release
- `manifest.json`: app name and icon
- `logo-*.png`: current icon. `action-*.png` and `icon-*.png` are older icons

## Data flow
Phone app -> Apps Script web app (POST, JSON with a private key) -> Google Sheet.
The connection (web app URL and key) is stored only on the phone, set up with a
setup link or code from `emailSetupLink` in the script editor.

## Rules
- A task for yourself goes to the CEO Action Queue
- A task for someone else goes to the Delegated Tracker, status Pending
- A delegated task with no date gets a follow-up date 3 days out
- Saving sends nothing to staff. WhatsApp or Email is a separate tap
- Staff reply through a private link: Done / Working / Stuck

## Backend actions the app uses
`state`, `commit`, `ceo_update`, `delegate_ceo`, `del_update`, `rec_update`,
`owner_update`, `task_edit`, `task_delete` (both 4.2), `mark_sent`, `send_email`, `set_setting`, `discard_inbox`, `briefing`

## Publishing
- App changes: merge into `main`; GitHub Pages publishes it. Reopen the app on the phone.
- Script changes: paste in the editor, save, then Deploy > Manage deployments > pencil >
  Version: New version > Deploy. Do not create a "New deployment" (it changes the URL).
- Name or icon changes: remove the home screen icon and add the app again.

## If something fails
| Problem | Do this |
|---|---|
| App cannot save | Text is kept on screen. Check internet, then check My tasks / Delegated before saving again |
| Backend down | Type tasks straight into the Sheet |
| App lost its connection | Run `emailSetupLink`, then paste the code on the Connect screen |
| Bad app release | Revert that merge on GitHub and raise the `V` number in `sw.js` |

## Cost
No paid service is needed. Google Sheets, Apps Script and GitHub Pages free use.
