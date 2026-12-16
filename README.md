🇩🇪 **German description:** [BeamMyMails auf bit-field.de](https://linux.bit-field.de/BeamMyMails.de.html)

# BeamMyMails

**Select the emails you need. Take them with you.**

BeamMyMails is a small Python command-line tool for exporting selected emails from a local Thunderbird mail archive.

Instead of copying an entire Thunderbird profile or carrying a huge mail archive on a laptop, you can select the folders and date range you actually need.

The exported emails are stored as individual `.eml` files. The original folder hierarchy is preserved, making the exported archive easy to navigate and use.

## Why BeamMyMails?

There are good reasons to take only selected emails with you when travelling:

- A complete mail archive can be unnecessarily large.
- You may not need all your correspondence while away.
- There is also a matter of discretion: if you show something on your laptop to a customer, you don't want them to accidentally catch a glimpse of correspondence with another customer.

BeamMyMails helps you prepare a smaller, separate mail archive for exactly this purpose.

## Features

- List Thunderbird mail folders.
- Export emails from selected folders or entire folder trees.
- Restrict exports to a date range.
- Exclude explicitly specified folders, including their subfolders.
- Export emails as individual `.eml` files.
- Preserve the original folder hierarchy in the export.
- Import exported `.eml` files into a Thunderbird-compatible folder structure.
- Work with local Thunderbird mail data in both `Mail` and `ImapMail` directories.

No folders are excluded by default. You decide exactly what should be included and what should be left out.

## Requirements

- Linux
- Python 3.11 or newer
- A local Thunderbird mail archive

No additional Python packages are required.

## Installation

Download or clone the repository and unpack it into a directory of your choice.

Check your Python version:

```bash
python3 --version
```

No additional Python packages are required.

## Usage

### List mail folders

Display the available Thunderbird mail folders:

```bash
python3 BeamMyMails.py list
```

### Export selected emails

You can specify the starting point relative to the configured Thunderbird mail directory or provide an absolute path to a particular mail folder.

For example, export emails from a folder called `Handwerker`, starting on 1 January 2025:

```bash
python3 BeamMyMails.py export \
    --startpoint "Handwerker" \
    --from_date 2025-01-01 \
    --out ~/mail_export
```

The end date defaults to today.

You can also specify an absolute path, for example when selecting a folder from a Thunderbird IMAP account.

### Export nested folders

When you select a folder that contains subfolders, BeamMyMails processes the entire folder tree. The hierarchy is retained in the exported archive.

This makes it possible to export a complete subject area without having to select every subfolder individually.

### Exclude folders

You can explicitly exclude individual folders. Exclusion paths are relative to the selected Thunderbird mail root.

```bash
python3 BeamMyMails.py export \
    --startpoint "Handwerker" \
    --from_date 2025-01-01 \
    --out ~/mail_export \
    --exclude "Handwerker/Spam" \
    --exclude "Handwerker/Trash"
```

An excluded folder and all its subfolders are skipped.

The exclusion mechanism deliberately uses exact paths rather than folder names. A folder called `Spam` might contain important messages in one account, while another folder with the same name might be irrelevant.

## Example workflow: Exporting a nested folder

The following example shows how to export the Thunderbird folder `Drucker`, including its nested subfolders `Saturn` and `MK4S`.

First, list the available mail folders and identify the folder you want to export:

![BeamMyMails – listing Thunderbird folders](Bilder/BMM-list.png)

Then export the selected folder. BeamMyMails processes its nested subfolders and preserves the folder hierarchy in the exported archive:


![BeamMyMails – exporting the Drucker folder tree](Bilder/BMM-export.png)


### Further commands

BeamMyMails also provides commands for working with Thunderbird profiles and importing exported `.eml` files.

For a complete list of commands and options:

```bash
python3 BeamMyMails.py --help
```

## Data and privacy

BeamMyMails works locally with your existing Thunderbird mail files.

- No cloud service.
- No external server.
- No transfer of your emails to third parties.

You choose which emails are exported and where the resulting archive is stored.

For IMAP accounts, BeamMyMails works with the mail data available locally in Thunderbird. It is not a replacement for a server-side mailbox backup.

## License

MIT License. See the `LICENSE` file.


