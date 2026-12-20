![Audit Tab](audit.jpg)

### 🔍 Audit Engine

- Multi-folder auditing
- Recursive folder scanning
- Optional Folder Exclusions
- File-Type Filtering
- Raw TSV audit output
- Human-readable audit reports
- Deterministic, timestamped output
- Graceful handling of unreadable files
- Open latest audit shortcut
- Audit reports record excluded folders used during scanning

### 📁 Source & Exclusion Management

- Multiple source folders
- Dedicated Excluded Folders panel
- Recursive exclusion support
- Exclusions automatically apply to all child folders
- Full-path tooltips for long folder names
- Exclusions persist between sessions

### 🗂️Folder Picker Search (New)
- Select a starting folder in the picker, enter part of a folder name, then choose Search.
- Search includes the selected folder's subfolders, not the entire drive unless the drive root is selected.
- Matching folders appear in a separate results list with their full paths, making similarly named folders easier to distinguish.
- Double-click a result to choose a single folder.
- When adding audit source folders or excluded folders, use Ctrl+click or Shift+click to select multiple results, or Ctrl+A to select all results. Then click Select Matching Folder(s) to add them together.
- Duplicate entries already in the source or exclusion list are not added again.
- The dedupe destination and audit-file pickers remain single-selection.

![Summary Tab](summary.jpg)

### 📝 Logging & Reporting

- Raw audit logs
- Human-readable audit reports
- Dedupe logs and summaries
- Skipped-file reports
- Audit Summary display and export
- Deterministic file naming
- Excluded-folder reporting in audit headers

![Keeper Rules Tab](keepers.jpg)

### 📑 Keeper Rules

- Dedicated Keeper Rules tab
- Ordered priority list
- Supports Manual and Auto-Mode
- Supports multiple keepers
- Consistent keeper selection across audits
- User-controlled rule management

![Dedupe Tab](dedupe.jpg)

### 🧩 Dedupe Engine

- Multi-stage hashing (size → quick hash → full hash)
- Accurate duplicate detection
- Copy-only dedupe workflow
- Dry Run mode
- Safe STOP functionality
- Fully threaded operations
- Detailed logging and reporting

### 🎛️ Dedupe Modes

#### Manual Mode

- Review duplicate groups before processing
- Automatically pre-selects keepers using configured Keeper Rules
- Select one or more files to keep
- Ideal for RAW+JPEG, edited/original or variant file collections
- Preview support for PDFs, images, text files and Office documents
- Every decision recorded in the log

#### ⚡ Auto-Mode

- One-click automated dedupe
- Automatically honours configured Keeper Rules
- Falls back to standard keeper selection when no rule matches
- Fully logged
- Supports Dry Run mode
- Safe interruption at any time

### ⚠️ DELETE MODE (OPTIONAL)

- Multi-folder duplicate detection
- Keeper-priority rules
- Manual and Auto deduplication modes
- Dry Run support
- Resume support
- Delete Mode (Recycle Bin based duplicate removal with confirmation safeguards)
- Detailed audit and dedupe logging

![About Tab](about.jpg)

### 🛡️ Safety

- Copy-only dedupe workflow
- No silent deletes
- No overwrites
- Destination-folder warning when the dedupe destination is located inside a source folder
- Confirmation before potentially destructive actions
- Skip unreadable files
- Cleanup/reset confirmation
- Predictable and transparent behaviour

### ⚙️ Settings & Persistence

- Source folders restore automatically
- Excluded folders restore automatically
- Audit and dedupe paths restore automatically
- File-Type Filters persist between sessions
- Include Subdirectories persists between sessions
- Keeper Rules persist between sessions
- Workspace Save/Load support
- One-click backup of generated files
- One-click reset of generated files and settings

💛 Donationware
**Everything Deduper is released as Donationware.
Suggested donation: £5
You may use the software freely for personal or professional work.
If you find it useful and would like to support future development:
https://PayPal.Me/carlrwaring
If you cannot use PayPal, please contact me at: everythingdeduper@outlook.com

🤝 Feedback
Bug reports, suggestions and feature requests are always welcome.
Everything Deduper is developed as a hobby project and continues to evolve through real-world use and community feedback.
