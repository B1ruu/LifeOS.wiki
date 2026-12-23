# LifeOS

[Open LifeOS](https://lifeos-orpin-psi.vercel.app/) · [Source code](https://github.com/B1ruu/LifeOS) · [v1.0.0 release notes](https://github.com/B1ruu/LifeOS/blob/main/docs/RELEASE_NOTES_v1.0.0.md)

LifeOS brings tasks, projects, habits, finances, notes, and bookmarks into one personal workspace. Open the app in your usual browser to get started. No account is required, and you can work offline after the first load.

**Your workspace stays in this browser.** LifeOS has no cloud sync. Export a backup before clearing site data or moving to another browser or device.

## Plan your first day

1. In **Projects**, create a project such as *Launch a portfolio*.
2. In **Tasks**, link *Choose three projects to showcase* to the portfolio and set it due today. Open **Overview** to see it alongside today’s habits and upcoming deadlines.
3. Save a reference link in **Vault** and attach it to the same project. Pin it if you’ll need it often.
4. In **Habits**, schedule a recurring writing session. Check it off after each session, then use **Analytics** to review the week.

Press **Ctrl+K** on Windows or Linux, or **Cmd+K** on macOS, to switch sections, search offline, or create an item.

## Find your way around

| Section | What you can do |
| --- | --- |
| Overview | Review overdue work, today’s priorities, and project progress. |
| Tasks | Find undated tasks in **All**, reopen work in **Completed**, or restore items from **Archived**. |
| Projects | Open a project to see its status, progress, and linked tasks. |
| Habits | Set schedules and review check-ins, streaks, and weekly completion. |
| Finance | Record transactions or import a CSV, manage recurring entries, set budgets, and track savings goals. |
| Vault | Search notes and bookmarks by tag, pin favorites, and link resources to projects. |
| Analytics | Pick a date range to review tasks, habits, and finances together. |
| Settings | Adjust preferences, check storage, and export or restore your workspace. |

## Back up or move a workspace

Open **Settings → Disaster Recovery Protocols → Export Workspace State**. Save the downloaded JSON file somewhere private. A Finance CSV covers transactions only. Use the JSON backup to move the whole workspace.

In the destination browser, choose **Import JSON Backup**, select the file (up to 25 MB), and review the record counts and warnings before continuing.

- **Merge backup** keeps records unique to the current workspace and adds or updates records by ID.
- **Replace workspace** clears the current workspace and restores the snapshot. Export the current workspace first if you might need it again.

If the app looks empty, check that you opened the same site in the original browser profile. If you still have access there, export a fresh backup before making changes. See the [privacy and backup guide](https://github.com/B1ruu/LifeOS/blob/main/docs/PRIVACY_AND_BACKUP.md) for details.

## Run LifeOS locally

Install Git, Node.js, and npm. No API keys, environment variables, or backend services are required.

```bash
git clone https://github.com/B1ruu/LifeOS.git
cd LifeOS
npm install
npm run dev
```

Open the local URL printed by Vite. The local app has its own workspace, separate from the hosted app.

LifeOS uses React and TypeScript. Dexie stores records in IndexedDB, and a service worker lets the production app reload offline. Vite builds the static site into `dist/`.

### Verify changes

Run `npm run verify` for type checks, linting, unit and integration tests, and a production build. Run the browser suites separately.

```bash
npx playwright install chromium firefox webkit
npm run test:e2e
npm run test:e2e:prod
```

The production suite checks the web app manifest, service worker, and offline reload. For storage changes, review [migration and backup compatibility](https://github.com/B1ruu/LifeOS/blob/main/docs/MIGRATION_AND_COMPATIBILITY.md). Before shipping, follow the [release checklist](https://github.com/B1ruu/LifeOS/blob/main/docs/RELEASE_CHECKLIST.md).

## Report a problem

[Open an issue](https://github.com/B1ruu/LifeOS/issues) with your browser, steps to reproduce the problem, and what you expected to happen. Use sample data and remove personal details from screenshots. **Never attach a personal backup to a public issue.**