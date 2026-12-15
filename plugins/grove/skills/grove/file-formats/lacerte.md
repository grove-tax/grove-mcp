# Lacerte: backup files

## Which year

A Lacerte program year is the year of the data inside it, and Grove creates returns for the year after: a Lacerte 2025 backup is `tax_year: 2025`, and Grove creates 2026 returns. If the wording is unclear, ask which version of Lacerte made the backup.

When this was written, Grove read Lacerte 2024 and 2025 backups. It checks the years inside the file and refuses a backup it can't read, saying which years it takes. Go by that message.

## What to upload

**A `.zip` of the whole backup folder.** Lacerte saves a folder, not a single file, so the folder has to be zipped first. The zip can be up to 200 MB.

## How the preparer exports one

1. Create a new, empty folder. The Desktop is fine.
2. In Lacerte, select the clients, then choose **Client > Backup**.
3. Choose the folder from step 1 and click **OK**.
4. Zip the folder: right-click it and choose the compress or zip option.

Don't rename the files inside the folder. Grove uses them to tell clients apart.

## If the preparer gives you the folder

With shell access, and when they ask you to, you can zip it yourself:

```bash
cd "<parent folder>" && zip -r "<folder>.zip" "<folder>"
```

In PowerShell: `Compress-Archive -Path "<folder>" -DestinationPath "<folder>.zip"`.

## Common problems

- **The wrong thing is zipped.** Grove needs the whole folder, not one file from inside it.
- **The wrong year.** Pass the program's year, not the year being prepared.
- **A password.** Grove can't open a password-protected backup. Ask them to export it again without one.

The backup holds Lacerte's own client data, not the client's W-2s and other documents. Don't try to open or read it yourself; Grove does that.
