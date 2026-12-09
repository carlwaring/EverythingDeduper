## Everything Deduper v1.8

A fast, safe and intuitive Windows utility for auditing and deduplicating files across one or more folder structures.

Everything Deduper uses a clear **Audit → Review → Dedupe** workflow that prioritises safety, transparency and user control. Designed for large collections of documents, images, music, archives and mixed file types, it helps identify duplicate files without risking your originals.

### ✨ Features at a Glance

#### 🔍 Audit Engine

* Multi-folder auditing
* Recursive folder scanning
* Optional Folder Exclusions
* File-Type Filtering
* Raw TSV audit output
* Human-readable audit reports
* Deterministic, timestamped output
* Graceful handling of unreadable files
* Open latest audit shortcut
* Audit reports record excluded folders used during scanning

#### 🧩 Dedupe Engine

* Multi-stage hashing (size → quick hash → full hash)
* Accurate duplicate detection
* Copy-only dedupe workflow
* Dry Run mode
* Safe STOP functionality
* Fully threaded operations
* Detailed logging and reporting

#### 🎛️ Dedupe Modes

##### Manual Mode

* Review duplicate groups before processing
* Automatically pre-selects keepers using configured Keeper Rules
* Select one or more files to keep
* Ideal for RAW+JPEG, edited/original or variant file collections
* Preview support for PDFs, images, text files and Office documents
* Every decision recorded in the log

##### ⚡ Auto-Mode

* One-click automated dedupe
* Automatically honours configured Keeper Rules
* Falls back to standard keeper selection when no rule matches
* Fully logged
* Supports Dry Run mode
* Safe interruption at any time

#### 📁 Source \& Exclusion Management

* Multiple source folders
* Dedicated Excluded Folders panel
* Recursive exclusion support
* Exclusions automatically apply to all child folders
* Full-path tooltips for long folder names
* Exclusions persist between sessions

#### 📑 Keeper Rules

* Dedicated Keeper Rules tab
* Ordered priority list
* Supports Manual and Auto-Mode
* Supports multiple keepers
* Consistent keeper selection across audits
* User-controlled rule management

#### 💾 Workspace Management

* Save Workspace files (.edstate)
* Load Workspace files (.edstate)
* Restore complete working configurations
* Portable workspace files
* Includes source folders, exclusions, filters, Keeper Rules and audit settings

#### 📝 Logging \& Reporting

* Raw audit logs
* Human-readable audit reports
* Dedupe logs and summaries
* Skipped-file reports
* Audit Summary display and export
* Deterministic file naming
* Excluded-folder reporting in audit headers

### ⚠️ DELETE MODE (OPTIONAL)

* Multi-folder duplicate detection
* Keeper-priority rules
* Manual and Auto deduplication modes
* Dry Run support
* Resume support
* Delete Mode (Recycle Bin based duplicate removal with confirmation safeguards)
* Detailed audit and dedupe logging

#### 🛡️ Safety

* Copy-only dedupe workflow
* No silent deletes
* No overwrites
* Destination-folder warning when the dedupe destination is located inside a source folder
* Confirmation before potentially destructive actions
* Skip unreadable files
* Cleanup/reset confirmation
* Predictable and transparent behaviour

#### ⚙️ Settings \& Persistence

* Source folders restore automatically
* Excluded folders restore automatically
* Audit and dedupe paths restore automatically
* File-Type Filters persist between sessions
* Include Subdirectories persists between sessions
* Keeper Rules persist between sessions
* Workspace Save/Load support
* One-click backup of generated files
* One-click reset of generated files and settings

### 📦 Installation

Everything Deduper is distributed as a single portable executable.

* Download **EverythingDeduper.exe** from the Releases page
* Place it anywhere
* Run it

All generated files remain in the application folder.

* No installer required
* No registry changes

An optional ZIP package includes documentation.

