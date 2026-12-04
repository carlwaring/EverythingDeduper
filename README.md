# **Everything Deduper v1.6**

A fast, safe and intuitive Windows utility for auditing and deduplicating files across one or more folder structures.

Everything Deduper uses a clear **Audit → Review → Dedupe** workflow that prioritises safety, transparency and user control. Designed for large collections of documents, images, music, archives and mixed file types, it helps identify duplicate files without risking your originals. It can audit multiple source folders while selectively excluding specific folders from scanning if required.

\---

## ✨ Features at a Glance

### 🔍 Audit Engine

* Multi-folder auditing
* Recursive folder scanning
* Optional Folder Exclusions
* Raw TSV audit output
* Human-readable audit reports
* Deterministic, timestamped output
* Graceful handling of unreadable files
* Open latest audit shortcut
* Audit reports record excluded folders used during scanning

### 🧩 Dedupe Engine

* Multi-stage hashing (size → quick hash → full hash)
* Accurate duplicate detection
* Copy-only dedupe workflow
* Dry Run mode
* Safe STOP functionality
* Fully threaded operations
* Detailed logging and reporting

### 🎛️ Dedupe Modes

#### Manual Mode

* Review duplicate groups before processing
* Automatically pre-selects keepers using configured Keeper Rules
* Select one or more files to keep
* Ideal for RAW+JPEG, edited/original or variant file collections
* Preview support for PDFs, images, text files and Office documents
* Every decision recorded in the log

#### ⚡ Auto-Mode

* One-click automated dedupe
* Automatically honours configured Keeper Rules
* Falls back to standard keeper selection when no rule matches
* Fully logged
* Supports Dry Run mode
* Safe interruption at any time

### 📑 Keeper Rules

* Dedicated Keeper Rules tab
* Ordered priority list
* Supports Manual and Auto-Mode
* Consistent keeper selection across audits
* User-controlled rule management

### 📝 Logging \& Reporting

* Raw audit logs
* Human-readable audit reports
* Dedupe logs and summaries
* Skipped-file reports
* Audit Summary display and export
* Deterministic file naming
* Excluded-folder reporting in audit headers

### 🛡️ Safety

* Copy-only dedupe workflow
* No silent deletes
* No overwrites
* Destination-folder warning when the dedupe destination is located inside a source folder
* Confirmation before potentially destructive actions
* Skip unreadable files
* Cleanup/reset confirmation
* Predictable and transparent behaviour

### ⚙️ Settings \& Persistence

* Source folders restore automatically
* Excluded Folders restore automatically
* Audit and dedupe paths restore automatically
* Keeper Rules persist between sessions
* One-click backup of generated files
* One-click reset of generated files and settings

\---

## 📦 Installation

Everything Deduper is distributed as a single portable executable.

1. Download **EverythingDeduper.exe** from the Releases page
2. Place it anywhere
3. Run it

All generated files remain in the application folder.

* No installer
* No dependencies
* No registry changes

An optional ZIP package includes documentation.

\---

## 🚀 Usage

### 1\. Audit

1. Open the **Audit** tab
2. Add one or more source folders
3. Click **Start Audit**
4. Review the Audit Summary or open the audit report

### 2\. Review

* Inspect duplicate groups
* Review logs and summaries
* Confirm proposed actions

### 3\. Dedupe

1. Open the **Deduper** tab
2. Select an audit file
3. Choose a destination folder
4. Select **Manual Mode** or **Auto-Mode**
5. Click **Start Dedupe**

Manual Mode supports multiple keepers.

Auto-Mode applies Keeper Rules automatically before falling back to standard selection logic.

\---

## 🧹 Cleanup

The **Cleanup** button removes all files created by Everything Deduper:

* Audit logs
* Dedupe logs
* Audit summaries
* Skipped-file reports
* Hash cache
* Settings file

A fresh settings file will be created automatically on the next launch.

\---

## 🧪 Stability \& Performance

* Fully threaded operations
* Deterministic behaviour
* Predictable log output
* Clean shutdown
* Consistent settings persistence
* Responsive user interface during long operations

\---

## 💛 Donationware

Everything Deduper is released as **Donationware**.

Suggested donation: **£5**

You may use the software freely for personal or professional work.

If you find it useful and would like to support future development:

https://PayPal.Me/carlrwaring

\---

## 🤝 Feedback

Bug reports, suggestions and feature requests are always welcome.

Everything Deduper is developed as a hobby project and continues to evolve through real-world use and community feedback.

