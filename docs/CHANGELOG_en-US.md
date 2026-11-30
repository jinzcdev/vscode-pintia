# Change Log

[中文文档](../CHANGELOG.md)

---

## [0.14.1] - 2026/11/30

### Documentation

- Updated the README and walkthroughs: screenshots now use GitHub raw URLs, with docs for the answer timer and test-result diff
- Polished walkthrough copy in both languages, unified command names as `PTA`, and corrected command, setting, and keyboard shortcut references
- Fixed typos in snippet descriptions and localized snippet names and descriptions

### Changes

- Added Chinese snippets via `snippets/snippets.zh-cn.json`, loaded through `%snippets.path%` according to the UI language
- Switched publishing to OIDC trusted publishing; long-lived VS Marketplace / Open VSX tokens are no longer required

## [0.14.0] - 2026/11/24

### Features

- **Testing**
    - Added pass/fail detection on the test result page: when the problem provides expected output, actual output is compared ignoring trailing whitespace and trailing blank lines, with Passed / Failed / Not checked states
    - Added a side-by-side line diff for failed samples, including line numbers, red/green highlighting and a "whitespace-only difference" hint
    - Merged default, in-problem and custom samples into a single entry; the secondary list labels each sample's source and supports multi-select. Multi-line inputs show a multi-line preview, so samples sharing the same first line are distinguishable
    - Added _Run all test cases_, shown even when there is only one sample; batch results are displayed together on one page with per-case updates and cancellation
    - Test samples are deduplicated by input, with priority Default > In problem > Custom
    - Batch testing uses bounded concurrency (at most 2) and a submit interval, plus exponential backoff retries for HTTP 429

### Changes

- **Dependencies**
    - Upgraded markdown-it 15, katex 0.19, @vscode/markdown-it-katex 1.1.2 and markdown-it-replace-link 1.2.2
    - Pinned TypeScript to 5.6.3 to prevent dependency refreshes from unexpectedly upgrading to TypeScript 6

### Fixes

- The test result page now keeps the actual output when the judging status is not NEUTRAL instead of replacing it with the status text; samples without expected output are marked Not checked rather than failed

## [0.13.2] - 2026/11/19

### Bug Fixes

- **Explorer**
    - Fixed the activity bar icon occasionally rendering as a book icon by unifying the three view icons, so VS Code's icon fallback always uses the PTA logo

## [0.13.1] - 2026/11/19

### Bug Fixes

- **Problem Notes**
    - Fixed an issue where formatting a note left an unsaved `Untitled-*` temporary document in the editor

## [0.13.0] - 2026/11/17

### Features

- **Problem Notes**
    - Added an _Add Note_ CodeLens that inserts a note block at the end of the code block; each problem file allows only one note block, and adding another one shows a prompt
    - Added a _Format Note_ CodeLens and the `PTA: Format Note Block` command, which formats the note using your configured Markdown formatter
    - Markdown inside the note block is highlighted as Markdown, matching `.md` files

### Changes

- **Editor Shortcuts**
    - Added `AddNote` and `Timer` to the default value of `pintia.editor.shortcuts`; items and their order remain configurable
    - Deduplicated configured items and filtered unknown ones to avoid rendering the same button twice
- **Explorer**
    - Added icons to the problem set, history and favorites views, and removed the redundant collapse button from their title bars

## [0.12.1] - 2026/11/06

### Features

- **Anonymous usage telemetry**
    - Record feature/command usage, the search-to-preview funnel, reference-code and preview search-engine clicks, and search index size/duration
    - Added the `pintia.telemetry.enabled` setting (enabled by default; respects VS Code's global telemetry setting)
    - Added the "Data & Privacy" section and [PRIVACY_en-US.md](./PRIVACY_en-US.md)

### Changes

- Raised the minimum supported VS Code version to 1.75.0 (required by `@vscode/extension-telemetry`)

### Fixes

- Fixed internal npm registry URLs in `package-lock.json` so GitHub Actions can install dependencies

## [0.11.0] - 2026/10/24

### Features

- **Answer Timer**
    - Start, pause and resume the timer for the current problem from the status bar; closing the problem file pauses it automatically with a prompt
    - Record the elapsed time at the moment of an AC submission and show a congratulation notification; non-AC submissions are not recorded
    - Added timer buttons to the editor CodeLens, with a confirmation when switching to another problem
    - Added an answer-time statistics page: grouped by problem set, with per-problem trend charts and AC details, expandable rows, links to problem preview, and silent refresh after an AC

- **Problem Preview**
    - Added previous/next problem navigation to the preview page

- **Explorer**
    - Automatically reveal and expand the corresponding problem set tree node when opening a problem file

### Bug Fixes

- **Stability**
    - Fixed submission polling that never terminated when the API kept failing, leaving the progress notification stuck; polling is now bounded and always ends on success, failure or timeout
    - Fixed the sign-in prompt lingering for 3 minutes when a WeChat account is not bound to Pintia; the extension now reports it clearly and stops waiting

- **Webview Security**
    - Added `Content-Security-Policy` and `localResourceRoots`, and escaped interpolated values such as nicknames, test samples, compiler output and problem set names
    - Fixed raw HTML passing through when problem titles were rendered as Markdown

- **Data Persistence**
    - Favorites and view history are now written atomically ("temp file + rename") on every change, so they survive VS Code exiting without awaiting extension disposal

- **Settings & Editor**
    - Fixed the mismatch between the declared scope of `pintia.*` settings and how they were read/written, and removed setters that wrote to incorrect keys
    - Fixed `changeWorkspaceFolder` writing `/c:/...` on Windows by using `Uri.fsPath`
    - Fixed CodeLens producing an invalid range when a file has no `code=end` marker

- **Explorer**
    - Fixed paging nodes re-requesting problem summaries and a shared mutable default node object
    - Fixed duplicate `/exams` requests for _My Problem Sets_ and a race caused by not awaiting exam creation

- **Localization**
    - Localized all Webview, dialog and status bar strings, and fixed the sign-in confirmation options not using localized text

## [0.10.0] - 2026/10/08

### Features

- **Problem Search Index**
    - Adopted the v2 index format with cursor-based incremental sync: only newly added problems are fetched, and a problem type is reset when the remote total drops, greatly reducing the number of requests
    - Rate-limited index requests to one page per second to lower the chance of hitting the server's rate limit (429)
    - The legacy index file is kept as a migration source only, so you can always roll back to an older version of the extension

### Bug Fixes

- **File Naming** ([Issue #25](https://github.com/jinzcdev/vscode-pintia/issues/25))
    - Fixed nested directories (and Git's `could not open directory` warnings) when a problem or problem set name contains `/` or `\` — problem set folder names were never sanitized
    - Fixed sanitization running before Chinese transliteration, which let illegal characters produced from full-width punctuation (`／＼：？《》＊｜`) bypass it
    - Added the `pintia.file.invalidCharReplacement` setting (default `_`) to customize the replacement character; leave it empty to remove those characters

- **Network Requests** ([Issue #24](https://github.com/jinzcdev/vscode-pintia/issues/24))
    - Fixed the Explorer re-fetching _My Problem Sets_ on every refresh (requests grew linearly with the number of problem sets) and frequently hitting 429; it now uses a 5-minute local cache, invalidated by the Refresh command, after sign-in, and when clearing the cache

- **Settings**
    - Corrected the fallback defaults of `pintia.autoCheckIn`, `pintia.previewProblem.openAndCodeIt`, `pintia.defaultLanguage` and `pintia.editor.shortcuts` so that they match what the Settings UI shows

- **Packaging & Stability**
    - Fixed compiled test artifacts (~1.1 MB) being shipped inside the VSIX, noticeably reducing the extension size
    - Fixed a module circular dependency in the Webview layer that could crash the extension on startup depending on load order

## [0.9.2] - 2026/05/23

### Bug Fixes

- **Problem Sets**
    - Fixed 403 errors triggered by unstarted or ready problem sets in the Explorer ([Issue #22](https://github.com/jinzcdev/vscode-pintia/issues/22))
    - Silently handle expected 403 responses and prevent lazy-load retries from making the Explorer unusable

## [0.8.0] - 2025/03/15

### Features

- **Problem Preview**
    - Added more operation buttons to include less frequently used actions
    - Added functionality to copy the original problem content

- **File Naming** [Issue #14](https://github.com/jinzcdev/vscode-pintia/issues/14)
    - Support for custom file name templates, including problem ID, problem tags, problem name, problem set ID, etc.
    - Support for converting Chinese problem names to Pinyin
    - Support for custom problem set folder names
- **Editor Shortcuts**
    - Added shortcuts for submitting answers (`Cmd/Ctrl+Shift+J`) and testing code (`Cmd/Ctrl+Shift+K`) in PTA source files
    - Added **Start Coding** (`Cmd/Ctrl+Enter`) shortcut in the problem preview page

## [0.7.0] - 2024/12/27

### Features

- **Problem Sets**
    - Support for "My Problem Sets" ([Issue #4](https://github.com/jinzcdev/vscode-pintia/issues/4))

- **Authentication**
    - Added Cookie login method, allowing users to log in using a Cookie with the key PTASession

- **Custom Testing**
    - Automatically detect input samples in problems and quickly submit tests

- **User Interface**
    - Updated and optimized the styles of the problem preview page, submission page, and test page
    - Added **Refresh Problem** and **View Last Submission** buttons on the problem preview page
    - Display code performance requirements in the problem preview

- **Code Editing**
    - Optimized the format of the header comments when creating new source code

- **Command Palette**
    - Added commands to clear problem view history and favorite problems

- **History View**
    - Added a button to favorite problems

- **Internationalization**
    - Support for switching between Chinese and English languages

### Fixes

- **Problem Sets**
    - Automatically create problem sets without corresponding exams ([Issue #6](https://github.com/jinzcdev/vscode-pintia/issues/6))
    - Automatically filter out non-programming problem sets

- **User Interface**
    - Fixed style issues on the submission page when there are markdown notes in the source code

---

## [0.6.1] - 2024/12/05

### Fixed

- Fixed markdown parsing errors

---

## [0.6.0] - 2024/12/04

### Added

- Added local problem preview history and plugin configuration items
- Optimized the prefix number of "Favorites" problems

---

## [0.5.7] - 2024/12/01

### Updated

- The plugin name has been changed to `Pintia (拼题A)`

### Fixed

- Fixed the issue where the locked icon was not displayed for unlocked problem sets in the problem set list
- Fixed the issue where the `Copy` string was included in the content copied by the Copy button
- Code on the submission page now supports copying
- Some latex formulas in problems cannot be parsed
- Line break issue in problem preview

---

## [0.5.6] - 2024/11/28

### Fixed

- Fixed the code style issue in the webview of the submission page

---

## [0.5.5] - 2024/11/24

### Added

- Added configuration item `pintia.codeColorTheme` for code preview themes, supporting themes: `atom-one`, `github`, `a11y`, `stackoverflow`, `kimbie`

### Updated

- The webview title of the problem preview now displays the problem name

### Fixed

- Modified the style of the problem preview
- Fixed the issue where images could not be displayed in certain situations
- Corrected the problem's jump link

---

## [0.5.4] - 2023/09/10

### Bug

- The structure of the 'organization' field in the problem model changes

---

## [0.5.3] - 2023/06/08

### Bug

- Fixed the issue that there is no the last submitted code on the problem view.

---

## [0.5.2] - 2023/05/09

### Bug

- Fixed the API for getting problem information and the last submission

---

## [0.5.0] - 2023/02/28

### Added

- Added the **My Favorites**. You can click the button on the right side of the problem to add it to your favorites (only stored locally)
- Added configuration item `pintia.searchIndex.ignoreLockedProblemSets`: whether to filter unlocked problem sets when searching for problems

### Changed

- Show `viewWelcome` component when user is not logged in to guide user to use the plugin
- When a user is already logged in, clicking Login will bring up a `Confirm` prompt

---

## [0.4.0] - 2023/02/15

### Added

- Add **notebook** feature. Now, you can type `ptanote` in the code editor to generate a **note block**, where you can enter your notes, and the next time you preview the problem, the notes will be parsed and previewed in Markdown

---

## [0.3.1] - 2023/01/25

### Changed

- When creating a problem source file, the problem set folder is automatically created in the workspace directory and the corresponding configuration is added to settings

---

## [0.3.0] - 2023/01/24

### Added

- Add the Walkthroughs to instruct how to use this extension. Type `Get Started: Open Walkthroughs...` in the Command Palette
- Add problem search and its corresponding command `Pintia: Search Problem`
- Automatically switch between English and Chinese according to the language of VS Code
- Add `Preview` shortcut command in the code editor to re-preview a problem
- Common templates for Java (BufferReader, Scanner)
- Add search engine and `Solution` link for quick search in problem preview

### Changed

- Fix bug when submitting tests
- Change `Line Comment` to `Block Comment`, when adding custom test samples

---

## [0.2.1] - 2022/11/29

### Changed

- Fix the name error of 'Output' view (Pinta -> PTA (Pintia))
- Change the default language of the `README` to Chinese

## [0.2.0] - 2022/09/17

### Added

- Highlight the code of preview
- Add the command `Pintia: Change Workspace Folder`

### Changed

- Fix the error of parsing markdown
- Improve the style under the theme of **Light/Dark High Contrast**

---

## [0.1.4] - 2022/09/09

### Added

- Add [snippets](https://github.com/jinzcdev/vscode-pintia#15-snippets) of C/CPP template

### Changed

- Fix the last submitted code can't be copied
- Change the icon of Pintia

---

## [0.1.3] - 2022/08/26

### Added

- Show the last submitted code in the preview of problems

### Fixed

- Fix that images not showing

---

## [0.1.2] - 2022/07/29

### Added

- Add `CHANGELOG_zh-CN.md`

### Changed

- Optimize the size of the package
- Fix the issue where the message "Waiting for login" is still displayed when login is cancelled.

---

## [0.1.1] - 2022/07/28

### Changed

- Fix the issue that user's session cannot be saved (i.e., you had to log in again when opening VS Code)

### Removed

- Remove the tip for users to cancel signin

---

## [0.1.0] - 2022/07/27

### Added

- Sign in/out to Pintia(PTA) with WeChat QRCode
- Show public problems in explorer
- Preview the problem in the VS Code
- Submit/Test solutions to Pintia
- Add multiple custom test samples in editor
- Check in the education supermarket of Pintia
