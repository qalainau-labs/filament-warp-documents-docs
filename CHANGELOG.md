# Changelog

All notable changes to `qalainau/filament-warp-documents` are documented in this file.

## [1.8.4] - 2026-12-29

### Security

- When each tenant has its own database, a share link could in some cases open without asking for its password. Every link now asks for it. Visitors enter their name and password once more after this update.

### Fixed

- When each tenant has its own database, a share link could be locked although nobody had entered a wrong password for it. This no longer happens.

## [1.8.3] - 2026-12-28

### Fixed

- In a PHP process that stays up (Laravel Octane, queue workers, a test run), the people looked up for a page were kept until the process ended: someone renamed could still show the old name, and in tests an id could show another person. They are now forgotten after every request, queued job and test. `WarpDocuments::flushUsers()` in your `TestCase` is no longer needed.

## [1.8.2] - 2026-12-28

### Fixed

- On a storage disk with `'throw' => false` (Laravel's default), a file that could not be saved was not noticed. A revision or an import could be saved with a missing or cut-off PDF, and an import then deleted the files you uploaded. These now end in an error and nothing is saved.
- A page or a document type template with a very long run of spaces or line breaks could keep the document from opening for everyone. It now opens at once, and code blocks keep their spaces and line breaks.

## [1.8.1] - 2026-12-27

### Security

- A ZIP of documents, a register or an Office file whose list of files would take too much memory is refused before it is opened. A ZIP can hold up to 65,535 files. An Office file refused this way is kept, without its search text.

## [1.8.0] - 2026-12-26

### Security

- A signed-in user who could edit document types could get the address of another file on the same storage disk through the page template. The template now shows only its own images and the ones you upload.
- An Excel register that would use too much memory when unpacked is refused. A register of up to two million cells, counting the empty ones before the last value of a row, still fits when you raise the row limit.
- A page of a document with extremely deep nesting or a very large number of elements no longer keeps the server busy. Such a page shows its text only.
- An Excel register made to use far more memory than its size suggests is refused before it is opened.
- Word, PowerPoint, Excel and OpenDocument files made to use far more memory or time than their size suggests are no longer read for the search text. The document itself is kept.

### Changed

- A page of a document that is longer than about 300 pages of ordinary paragraphs, or than a table of about 1,200 rows with 6 columns, shows its text without the layout. Split such a document, or attach it as a file.
- An Excel register that is damaged in the middle is refused. Before, the rows after the damage were left out without a message.

### Fixed

- A page of a document with lists nested 24 levels deep or more (or quotes 49 levels) was shown empty. It now shows its text.

## [1.7.0] - 2026-12-25

### Changed

- Check in and Submit for approval: the window now writes only what you changed. If a colleague changed the same field (what changed, or major change) after you opened it, nothing is saved, a message tells you, and the window stays open with your input.

### Fixed

- Check in and Submit for approval from a window opened earlier no longer put back the old "what changed" text over a colleague's.
- A disposal (or removing a draft) that runs inside your own database transaction no longer deletes files when the transaction is rolled back; files are removed after the commit. The same applies to a replaced template file of a document type.
- New installations get a shorter index name, so `migrate` no longer fails on MySQL when your connection uses a table prefix of up to four characters, such as `app_`. Existing tables are not changed.

## [1.6.0] - 2026-12-25

### Changed

- Writing a page: if the text was saved from another page (a colleague, or your own second tab) after you opened it, saving no longer overwrites it. Nothing is saved, your text stays in the editor, and a message asks you to copy it, reload and add your changes. Code that calls `Lifecycle::saveDraft()` itself is not affected.

### Fixed

- Share links: a password made only of spaces is refused with a message. Before, the link was created without any password. Links that already exist are not changed; if a link was meant to have a password, check whether opening it asks for one, and revoke it if it does not.

## [1.5.1] - 2026-12-22

### Fixed

- The type of a stored file is read more strictly (upper case, parameters and unusual image types), so only real images and PDFs open in the browser and everything else is downloaded.

## [1.5.0] - 2026-12-07

### Added

- Review comments anchored to text passages in page revisions and to pages or places in PDFs, with optional Warp Markup support for pinning a PDF rectangle.
- `php artisan warp:doctor --database=<connection>` checks the migrations and the rows without a tenant on that database connection instead of the default one, for apps that keep the Warp tables on another connection.

### Fixed

- Spanish, French and Brazilian Portuguese: the review round of a comment (“Review 1”) no longer reads like a revision, a magazine issue or a critical analysis. Korean: the “awaiting approval” and “approved” notices for a revision now read as full sentences.
- German, French, Spanish, Italian and Brazilian Portuguese: messages with a number no longer read wrongly when the number is 1 (for example “1 Personen” instead of one person). The number now comes after the word, as in “Personen: 1”.
- `php artisan warp:doctor` no longer repeats a table's "rows without a tenant" line once for every database on the same MySQL or PostgreSQL server that has a table with the same name (Laravel 12 and later). It now counts only the database the app uses, so the numbers are right too.

## [1.4.0] - 2026-12-05

### Added

- Grouped writes expose a hidden `warp_change` Laravel Context with a source and shared operation UUID for other audit packages (owen-it, spatie), without adding a dependency or changing default output.
- Document health cards for document managers on the dashboard: reviews overdue, expiring soon, not read in time and waiting for approval, each linking to the filtered document list (`->dashboardWidgets()`).
- Fields in page templates: `{number}`, `{title}`, `{revision}`, `{date}`, `{author}`, `{owner}`, `{type}`, `{folder}` and your own (`->templateFields()`) are filled in when a page document is created. Templates without fields are unchanged.
- A template file per document type (for example a Word template) that people download when they create a file document of that type. Run `php artisan migrate` (adds three columns to `warp_documents_types`).
- An audit pack from the master list: one ZIP with the current revision of the chosen documents, the master list (Excel) and a manifest with SHA-256 checksums. Large packs are built on the queue and the person is notified (`->auditPack()`).
- Retention: keep obsolete documents for a set number of years per document type, list and announce the ones that may be disposed of (`warp-documents:retention`), and dispose of them — files and text deleted, a record kept in the history (`->retention()`). Run `php artisan migrate`.
- Read-only share links for people without an account: 7, 30 or 90 days, optional password, download allowed or not, revocable; the visitor types a name and each visit is added to the history (`->shareLinks()`). Run `php artisan migrate`.
- Comments during review: threaded comments on drafts and revisions in review, with replies, *Mark as fixed* and notifications; optionally, approving waits until every comment is fixed (`->reviewComments(blockApproval: true)`). Run `php artisan migrate`.
- `php artisan warp:doctor` checks the installed Warp plugins in one go without changing anything: versions, the Filament and Livewire minimums, assets that were not published with `php artisan filament:assets`, migrations that have not run, saved rows without a tenant, and the queue. `php artisan about` shows a short "Warp" section. With several Warp plugins installed there is still one command and one section.
- Focus rings and selected states stay visible with Windows high contrast (forced colors) and the increase contrast setting: they are drawn with lines instead of colors and shadows only. Nothing changes for other users.

### Fixed

- Importing: a register with a title or an export date above the column names (as other systems often write it) is read from its column-name row instead of being refused, and a tab-separated `.tsv` whose first line has no tabs is still split by tabs.

## [1.3.0] - 2026-12-03

### Added

- When Warp Audit is installed, a bulk import of documents is recorded as one named operation (`warp-documents.import`) instead of many separate changes.

## [1.2.0] - 2026-12-01

### Added

- CSP nonce support: when the app gives responses a nonce with `Vite::useCspNonce()` (a Content Security Policy without `'unsafe-inline'`), the plugin adds it to the small inline script it adds to panel pages and the print page's QR script; the print button uses `addEventListener` instead of an inline `onclick`. Without a nonce everything works as before.

## [1.1.0] - 2026-11-23

### Added

- Replace or remove the standard resources and pages: `documentResource()`, `documentTypeResource()`, `folderResource()`, `myWorkPage()`, `masterListPage()` and `readMatrixPage()` (each with a `getXxx()`). Pass `false` to remove, or a subclass to replace; the URL and route name stay the same, and the authenticated file, rendition and print routes are unchanged.

### Fixed

- **Japanese overdue cell in the read matrix**: an overdue cell read *期限切れ（2025年10月28日 まで）* with a half-width space and an odd "until". It now reads *期限切れ（期限：2025年10月28日）*, like the other languages.
- **The current version could go missing on MariaDB 11**: with two or more approved versions of the same document, eager loading the current version sometimes returned nothing on MariaDB 11, so a reading task disappeared from *My document tasks* (and other lists that load many documents at once) now and then. The current version is now chosen without the grouped join that MariaDB's optimizer got wrong; it is the same version as before (the newest approved one in effect today, the higher ID on the same day).

- Printing a controlled copy now also requires your policy's `update` (like collecting one); someone your policy allows only to view a document no longer sees **Print controlled copy**.
- The master list and the read matrix now ask your policy's `viewAny` (the page) and `view` (each document), and My document tasks leaves out documents your policy hides.
- **"Today" follows the panel's time zone**: the current revision, the effective date, review-overdue and expired flags, reading and review reminders, the master list and CSV file names, and the printed-on date in the stamp were decided with the app's UTC date. With the panel set to e.g. America/New_York, they flipped to the next day during the UTC night. They now use the panel's time zone (`FilamentTimezone`).
- **Page access rules on a replaced page**: when the app replaced a standard page or resource with a subclass (`xxxPage()`/`xxxResource()`), `canAccessUsing()` and `canWriteUsing()` received the subclass as `$page`, so a rule such as `$page !== Projects::class` did not match and a page the app had closed still opened (HTTP 200). `$page` is now always the plugin's own standard class, whatever the app swaps in. A rule that compared `$page` with the app's own subclass must compare with the standard class instead.

## [1.0.4] - 2026-11-20

### Fixed

- **Console error `warpDocuments is not defined`**: on pages where Livewire re-renders a document page inside another Alpine component, the browser console could show `warpDocuments is not defined` before the component's script had arrived. Empty components are now registered up front, and the real ones replace them as soon as they load. No visible change.

## [1.0.3] - 2026-11-19

### Fixed

- Opening or downloading the file (or the PDF rendition) of a version whose file is no longer on the disk answered a server error (500). It now answers "Not found" (404), and no download is recorded.

## [1.0.2] - 2026-11-18

### Security

- The related documents shown by `RelatedDocuments`, the rows of `DocumentsRelationManager`, and the documents you can link there now also ask the `view` ability of your own document policy, in addition to the plugin's own reader rules. A document your policy keeps from a person is no longer listed for them, no longer offered when linking, and cannot be linked by sending its id to the *Link* action directly. Without a policy nothing changes. The list of documents you can link still shows up to 50 matches, even when many of the first ones are refused by your policy.

## [1.0.1] - 2026-11-18

### Security

- A person in one team could read the name of anyone in another team. The document page and *My document tasks* had a public Livewire method `userName($id)` that the browser could call with any user id, and `WarpDocuments::userName()` did not look at the team. The method is no longer callable from the browser, and in a panel with Filament tenancy a name is shown only for people who can enter the current team (`canAccessTenant()`); anyone else shows as blank. Panels without tenancy are unchanged.
- The same fix closes `pageHtml()` and `fileUrl()` on the document page and `fileUrl()` on *Compare revisions*: the browser could call them with the id of any revision (Livewire looks the model up from the id), and `pageHtml()` returned the content of a revision of another document, including a draft the person may not read. They are no longer callable from the browser (your own views that extend these pages can still use them from Blade).
- “Mark as reviewed” now needs the `update` ability of your own document policy as well as being the owner or a manager. An owner whom your policy keeps read-only no longer sees the button, and calling the action directly (or `Lifecycle::markReviewed()`) is refused, so `reviewed_at` no longer changes.
- Every other action that changes a document — check out, check in (save draft), cancel check-out, submit, withdraw, make obsolete, delete, recall a controlled copy, remind readers, add missing readers — now also needs the `update` ability of your own document policy, in addition to being the owner or a manager. For an owner your policy keeps read-only, the buttons are hidden and calling them directly is refused. Approve, send back, acknowledge and print a controlled copy are unchanged: they depend on being an approver or a reader, not on editing the document.

### Fixed

- Working out who may read a restricted document (on the document page's reader tab, for instance) no longer lazy-loads the document type when it was not loaded yet.
- The documents list no longer throws a lazy-loading error (500) in apps that call `Model::preventLazyLoading()` when a document sits in a nested folder: the folder path is now built without lazy-loading the parent folders.
- Filament's global search no longer throws a lazy-loading error (500) in apps that call `Model::preventLazyLoading()` when two or more documents match: the document type is now loaded together with the results.
- My document work ("to read" and "copies to recall" tabs) no longer loads each revision's document and type one by one, which raised an error in apps that call `Model::preventLazyLoading()` or `Model::shouldBeStrict()`.

## [1.0.0] - 2026-11-16

### Added

- First release of Warp Documents: document control for Filament v5 panels.
- Documents with a number, type, folder and owner, kept as revisions. A revision is a file (PDF, Word, Excel, images or anything else) or a page written in the panel. A new revision is a draft that only its author and approvers see; the current revision stays in use until the new one is approved.
- Check-out and check-in, so two people do not revise the same document at once.
- Built-in approval: approvers by person or group, one after another or all at once, send back and resubmit. Nobody approves their own revision. Optional password signatures (`->signatures()`).
- Approval through Warp Flow (`->flowApprovals('documents')` with `ApprovableVersion`), when Warp Flow is installed. Without Warp Flow the built-in approval is used.
- Effective dates, and a SUPERSEDED or OBSOLETE watermark on old revisions. Documents can be made obsolete.
- Readers (everyone, groups or people) confirm “I have read and understood” each new revision; minor corrections need no new confirmation. Due dates, progress and reminders. An optional comprehension check asks a few multiple-choice questions before confirming (`Lifecycle::acknowledge()` takes the answers).
- Periodic reviews from the document type, expiry dates for certificates and licences, and a daily `warp-documents:remind` command (`->reminders()`).
- Redline compare: pages show removed words struck through and added words underlined; files side by side with their details.
- Controlled copies: “Print controlled copy” stamps the PDF with its copy number, holder, printer and date and keeps a register. When a new revision takes effect, the old copies are listed for collection. `->copyCheck()` adds a QR code that opens a public page saying whether that paper is still current.
- Word, Excel and PowerPoint files shown as PDF (`->convertToPdf()` with `LibreOfficeConverter`, `GotenbergConverter` or your own closure, optionally on a queue).
- Search inside files (`->fullTextSearch()`): find a document by a word that is only in its Word, Excel, PowerPoint, OpenDocument, text, RTF or PDF file, on any of the four databases. `php artisan warp-documents:process-files` processes files that are already stored.
- Master list, exportable to Excel and printable, and a read matrix of people × documents (who has read the current revision, who has not, who is overdue) with CSV and Excel export. `Domain\ReadMatrix::build()` gives the same from code.
- Import the documents you already use from a register (Excel or CSV) and a ZIP, or by dropping many files, with a check of every row before anything is saved (`->imports()`, `Lifecycle::import()`).
- Links to your own records: `HasDocuments` on a model and `DocumentsRelationManager` show the current revision of each linked document, listing only documents the person may see.
- *My document tasks* page and `DocumentTasksWidget` for what is waiting for the signed-in person.
- Permissions: who may see each document, `canManageUsing()`, `canCreateUsing()`, `canImportUsing()`, `canViewReadMatrixUsing()`, your app's model policies, and `canAccessUsing()` / `canWriteUsing()` to decide per page from your app's roles.
- Append-only audit trail of every change, approval, confirmation and printed copy, and events for your own code.
- Filament multi-tenancy, and English, Japanese, German, French, Spanish, Italian, Brazilian Portuguese, Korean and Simplified and Traditional Chinese.
