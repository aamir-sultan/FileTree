# FileTree
:Cherry: FileTree for better organization of the directories and files

```
FileTree/
├── Inbox/                  # Landing zone, sort weekly
├── Me/                     # SYNCED: small, irreplaceable, personal
│   ├── Docs/               # Official records by category
│   │   ├── Academic/  Family/  Letters/  Medical/  Professional/  Travel/
│   │   ├── Identity/       # IDs/ Display_Pictures/ Document_Set/
│   │   ├── Legal/          # Contracts/ Licenses_and_Certificates/ Marriage/
│   │   └── Financial/      # Acquisitions/ Assets/ Earning/ Investments/ Loans/ Salary/ Taxes/
│   ├── Notes/              # Obsidian vault (structure lives inside it)
│   ├── Writings/           # What I authored: Papers/ Poetry/ Slides/ Thesis/
│   ├── Library/            # What others wrote, by subject: ASIC/ UVM/ Python/ Fiction/ ...
│   ├── Learning/           # My coursework and practice, one folder per course
│   ├── Projects/           # Active/ Archive/
│   └── Backups/            # Archives that must always be retained
├── Work/                   # Notes/ Presentations/ Projects/ Shared/
├── Media/                  # NOT synced: Images/ Memes/ Movies/ Music/ Shows/ Trainings/
├── Resources/              # NOT synced
│   ├── Drivers/
│   ├── Images/             # OS and boot ISOs
│   ├── Softwares/          # Android/ Linux/ Windows/
│   ├── WSL/
│   ├── System/             # Fonts/ Icons/ Themes/ Cursors/ Wallpapers/ Schemas/ Scripts/ ...
│   ├── Templates/          # Code/ Excel/ Latex/ Markdown/ Slides/
│   └── Misc/
└── README.md
```

---

## Rules

1. **Synced vs not synced.** `Me/` is the only synced folder. It holds small files that
   cannot be replaced. Anything large or that can be downloaded again (movies, course
   videos, ISOs, installers) goes in `Media/` or `Resources/`.
2. **Mine vs others'.** Things I wrote go in `Me/Writings/`. Things others wrote go in
   `Me/Library/<Subject>/`. Sort by subject, never by format (no `Slides/` or `Specs/`
   folders inside Library).
3. **One home per thing.** If a folder already exists somewhere, don't create a second one
   (Poetry, Projects, Guides).
4. **No secrets in plain files.** Passwords, recovery codes and private keys belong in a
   password manager or an encrypted container, not in `Docs/`.
5. **Empty the Inbox weekly.**

## Naming

- Folders: `Title_Case`, underscores instead of spaces, no numbering prefixes.
- Dated files: `YYYY-MM-DD_Context_Title.ext`
