# Drake: backup files

## Which year

A Drake program year is the year of the data inside it, and Grove creates returns for the year after:

| Program | Client files | `tax_year` to pass | Grove creates |
|---|---|---|---|
| Drake 2024 | `.D24` | 2024 | 2025 returns |
| Drake 2025 | `.D25` | 2025 | 2026 returns |

The pattern continues each year. If the wording is unclear, ask which version of Drake made the backup.

When this was written, Grove read Drake 2024 and 2025 backups. It checks the years inside the file and refuses a backup it can't read, saying which years it takes. Go by that message.

## What to upload

A **Selective Backup**. Drake saves it as a `.7z`, and Grove also takes a `.zip`. It can be up to 200 MB.

## How the preparer exports one

1. In Drake, open **Tools > File Maintenance > Backup**.
2. Choose where to save it. The Desktop is fine.
3. Choose **Selective Backup** at the top, not Full Backup.
4. On the left, check **Tax Returns** only. Leave Letters, Setup, Macros and Templates unchecked.
5. Choose the clients, or **Select All**, and click **Backup**.

Preparers often rename the file, so don't judge the software or the year by its name. Ask.

## Common problems

- **The wrong year.** Pass the program's year, not the year being prepared.
- **A Full Backup.** It includes program files and can be too large. If the file is unusually big, ask whether they chose Selective Backup.
- **A password.** Grove can't open a password-protected backup. Ask them to export it again without one.

The backup holds Drake's own client data, not the client's W-2s and other documents. Don't try to open or read it yourself; Grove does that.
