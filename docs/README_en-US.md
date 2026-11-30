# Pintia

> Solve PTA problems in VS Code

<img style="width: 65%; max-width: 75%;" src="https://raw.githubusercontent.com/jinzcdev/vscode-pintia/main/docs/imgs/vscode-pintia-logo.png" alt="Pintia Logo">

[![VS Code](https://vsmarketplacebadges.dev/version-short/jinzcdev.vscode-pintia.svg?label=VS%20Code&style=flat&color=blue)](https://marketplace.visualstudio.com/items?itemName=jinzcdev.vscode-pintia)
[![Open VSX](https://img.shields.io/open-vsx/v/jinzcdev/vscode-pintia?label=Open%20VSX&style=flat&color=purple)](https://open-vsx.org/extension/jinzcdev/vscode-pintia)
[![Downloads](https://vsmarketplacebadges.dev/downloads-short/jinzcdev.vscode-pintia.svg?label=Downloads&style=flat&color=green)](https://marketplace.visualstudio.com/items?itemName=jinzcdev.vscode-pintia)
[![Installs](https://vsmarketplacebadges.dev/installs-short/jinzcdev.vscode-pintia.svg?label=Installs&style=flat&color=green)](https://marketplace.visualstudio.com/items?itemName=jinzcdev.vscode-pintia)
[![Chinese Document](https://img.shields.io/badge/Docs-Chinese-blue?style=flat)](../README.md)
[![License](https://img.shields.io/github/license/jinzcdev/vscode-pintia?label=License&style=flat&color=orange)](../LICENSE)

‼️ If you are in China, you can visit [Gitee](https://gitee.com/jinzcdev/vscode-pintia). ‼️

⬇️ Install Pintia from [Visual Studio Marketplace](https://marketplace.visualstudio.com/items?itemName=jinzcdev.vscode-pintia), [VS Code (recommended)](https://code.visualstudio.com/) or [Install from VSIX](https://github.com/jinzcdev/vscode-pintia/releases/latest).

## 0. Requirements

- [VS Code 1.75.0+](https://code.visualstudio.com/)

## 1. Features

### 1.1 Sign In/Out

<img style="width: 65%;" src="https://raw.githubusercontent.com/jinzcdev/vscode-pintia/main/docs/imgs/signin.png" alt="Sign in">

- Click `Sign in PTA` in the `Problems` view of the PTA sidebar to **sign in** with your Pintia account. (Currently, **WeChat QR code** and **Cookie** sign-in are supported.)
- You can also use the following commands to sign in/out:
    - **PTA: Sign In**
    - **PTA: Sign Out**

---

### 1.2 Preview a Problem

<img style="width: 85%;" src="https://raw.githubusercontent.com/jinzcdev/vscode-pintia/main/docs/imgs/preview.png" alt="Preview Problem">

- Directly click on the problem to see the problem description.

    > :star: **Note:**
    >
    > - You can specify the path of the workspace folder to store the problem files by updating the setting `pintia.workspaceFolder`. The default value is：**\$HOME/.pintia/codes**.
    > - You can change the default language by triggering the command: `PTA: Change the Default Language`.

---

### 1.3 Editor Shortcuts

<img style="width: 65%;" src="https://raw.githubusercontent.com/jinzcdev/vscode-pintia/main/docs/imgs/shortcuts.png" alt="Editor Shortcuts">

- The extension supports 5 editor shortcuts (aka Code Lens). Use `pintia.editor.shortcuts` to choose which buttons are shown and in what order:
    - `Submit`: Submit your answer to Pintia.
    - `Test`: Test your answer with customized test cases or default ones.
    - `Preview`: Open the problem preview in source files.
    - `AddNote`: Insert a note block at the bottom of the code block.
    - `Timer`: Start, pause, or resume timing for this problem.

---

### 1.4 Custom Test Samples

<img style="width: 85%;" src="https://raw.githubusercontent.com/jinzcdev/vscode-pintia/main/docs/imgs/snippets.png" alt="Custom Test Samples">

- You can put your codes between `@pintia code=start` and `@pintia code=end` (enter `ptacode` to quickly add them).
- Also, you can put your custom test samples between `@pintia test=start` and `@pintia test=end` (enter `ptatest` to quickly add them).
  And then click `Test custom sample {i}` to quickly test your code.
- Clicking `Test` lets you run all test cases, multi-select default/in-problem/custom samples, type test data directly, or read it from a file. When expected output is available, the result page reports Passed/Failed and shows a line-by-line diff for failures.
    > :star: **Note:** Only the code wrapped between `@pintia code=start` and `@pintia code=end` will be submitted to Pintia judge when you try to submit your codes by clicking `submit` or `test`.

---

### 1.5 Search for Problems

Click the `Search` icon at the top of the `Problems` view or open the `Command Palette` to use shortcut command `PTA: Search Problem`.

<img style="width: 85%;" src="https://raw.githubusercontent.com/jinzcdev/vscode-pintia/main/docs/imgs/search-whole.png" alt="SearchProblem">

---

### 1.6 Notebook

click the `Add Note` CodeLens to the right of `Preview` (or type `ptanote` in the code editor) to insert a **note block** at the bottom of your code block, where you can enter your notes. The next time you preview the problem, the notes will be parsed and previewed in Markdown. Each problem file can contain only one note block; clicking `Add Note` again shows a hint. Markdown inside the note block is highlighted just like in a `.md` file; click the `Format Note` CodeLens above the block (or run the `PTA: Format Note Block` command) to format it with your configured Markdown formatter.

<img style="width: 85%;" src="https://raw.githubusercontent.com/jinzcdev/vscode-pintia/main/docs/imgs/note.png" alt="Note">

> :star: **Note:** Your note block lives in the problem source file and is submitted to PTA along with the code. After submitting the code, re-click `Preview` in the editor, or the next time you preview problems, your notes will be displayed on the preview page of the problem.

---

### 1.7 Collect Problems

Hover over a problem in the problem sets or preview history and click the favorite button on the right to add it to `My Favorites`. This feature does not depend on the official service, so favorites are stored locally only. Synchronization will be considered later using other methods.

---

### 1.8 Snippets

You can enter the following prefixes in code editor to generate the corresponding code blocks quickly, as follows:

| Prefix          | Description                                                                                                                                  |
| --------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| ptacode         | Put your code in `@pintia code=start/end` and the extension will automatically recognize it when you click the `Submit` button.              |
| ptatest         | Put your custom test samples in `@pintia test=start/end` and the extension will automatically recognize it when you click the `Test` button. |
| ptacpp_stdc++   | Get the template of cpp with header file of `bits/stdc++.h`                                                                                  |
| ptacpp_iostream | Get the template of cpp with header file of `iostream`                                                                                       |
| ptaclang        | Get the template of clang with header file of `stdio.h`                                                                                      |
| ptajava_buffer  | Get the template of java with `BufferedReader`                                                                                               |
| ptajava_scanner | Get the template of java with `Scanner`                                                                                                      |
| ptanote         | Generate `@pintia note=start/end` block                                                                                                      |

---

### 1.9 Answer Timer

- Click the `Timer` CodeLens in a problem source file, or the timer in the status bar, to start, pause or resume timing for the problem; closing a problem file that is being timed pauses it automatically with a prompt.
- A session is recorded (with a notification) only when that problem was being timed at submission time and the submission is Accepted.
- Click the `Answer Time Statistics` icon in the PTA sidebar (or run `PTA: Answer Time Statistics`) to view per-problem trend charts and AC details grouped by problem set.

---

## 2. Commands

Use `Ctrl+Shift+P` (in Windows) or `Command+Shift+P` (in MacOS) to open the command panel and enter `pintia` for quick access to the `Pintia Extension`'s related commands.

| Command                            | Description                   | Note                                                                                                                |
| ---------------------------------- | ----------------------------- | ------------------------------------------------------------------------------------------------------------------- |
| `pintia.openPintiaHome`            | Open PTA's Home               |                                                                                                                     |
| `pintia.clearCache`                | Clear Cache                   | Use this command if the problem set information is different from the official one.                                 |
| `pintia.signIn`                    | Sign In                       |                                                                                                                     |
| `pintia.signOut`                   | Sign Out                      |                                                                                                                     |
| `pintia.refreshExplorer`           | Refresh Problem Lists         | Also fetches the latest problem set information.                                                                    |
| `pintia.changeDefaultLanguage`     | Change Default Language       | Set any language supported by Pintia.                                                                               |
| `pintia.changeWorkspaceFolder`     | Change Workspace Folder       |                                                                                                                     |
| `pintia.checkIn`                   | Check In PTA                  | It is recommended to set it to auto check-in in the settings.                                                       |
| `pintia.reportIssue`               | Report Issue                  |                                                                                                                     |
| `pintia.searchProblem`             | Search Problem                | By default, ZOJ problem sets are ignored, which can be modified in the settings.                                    |
| `pintia.refreshProblemSearchIndex` | Refresh Problem Search Index  | **Incrementally** sync the local JSON index (`~/.pintia/search_index.v2.json`), fetching only newly added problems. |
| `pintia.openWorkspace`             | Open Pintia Workspace         |                                                                                                                     |
| `pintia.addNote`                   | Add Note                      | Insert a note block at the end of the code block.                                                                   |
| `pintia.formatNote`                | Format Note Block             | Format the note with your configured Markdown formatter.                                                            |
| `pintia.toggleTimer`               | Start / Pause / Resume Timer  | You can also click the timer in the status bar.                                                                     |
| `pintia.timerMenu`                 | Timer Menu                    | End the current timing and other low-frequency actions.                                                             |
| `pintia.showTimerStats`            | Answer Time Statistics        |                                                                                                                     |
| `pintia.clearViewedProblems`       | Clear Problem Preview History |                                                                                                                     |
| `pintia.clearFavoriteProblems`     | Clear My Favorites            |                                                                                                                     |
| `pintia.welcome`                   | Open Tutorial                 |                                                                                                                     |
| `pintia.openExtensionRepo`         | Open PTA Repo                 |                                                                                                                     |

## 3. Main Settings

| Setting Name                                 | Description                                                                                                                                                                                                       | Default Value                                       |
| -------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------- |
| `pintia.workspaceFolder`                     | Specify the path of the workspace folder to store the problem files.                                                                                                                                              | `""`                                                |
| `pintia.defaultLanguage`                     | Default language for solving the problems.                                                                                                                                                                        | `C++ (g++)`                                         |
| `pintia.previewProblem.openAndCodeIt`        | Specify whether to automatically open the code editor when previewing a problem. It is recommended not to set `pintia.previewProblem.defaultOpenedMethod` to `Always ask` when enabled.                           | `false`                                             |
| `pintia.previewProblem.defaultOpenedMethod`  | Specify the method of opening the code editor when previewing a problem.                                                                                                                                          | `Always ask`                                        |
| `pintia.paging.pageSize`                     | Specify whether to page the problem list when the problem set is too large. It is not paged when pageSize is 0.                                                                                                   | `100`                                               |
| `pintia.showLocked`                          | Show locked problems.                                                                                                                                                                                             | `true`                                              |
| `pintia.autoCreateProblemSetFolder`          | Specify whether to automatically create a problem set folder and place source code files in this directory when coding a problem.                                                                                 | `true`                                              |
| `pintia.editor.shortcuts`                    | Customize the shortcuts in editors.                                                                                                                                                                               | `["Submit", "Test", "Preview", "AddNote", "Timer"]` |
| `pintia.enableStatusBar`                     | Specify whether the Pintia status bar is displayed.                                                                                                                                                               | `true`                                              |
| `pintia.timer.enableStatusBar`               | Show the timer in the status bar while timing a Pintia problem.                                                                                                                                                   | `true`                                              |
| `pintia.codeColorTheme`                      | Specify the code color theme.                                                                                                                                                                                     | `atom-one`                                          |
| `pintia.autoCheckIn`                         | Specify whether to automatically check in Pintia's education supermarket when the Pintia Extension is activated.                                                                                                  | `true`                                              |
| `pintia.file.problemFileNameFormat`          | Set the naming format of the problem file. Supports variables: `{label}` (problem label), `{title}` (problem title), `{pid}` (problem ID), `{psid}` (problem set ID).                                             | `{label} {title}`                                   |
| `pintia.file.replaceSpaceWithUnderscore`     | Specify whether to replace spaces in problem file names with underscores. When enabled, "A1001 Hello World" will become "A1001_Hello_World".                                                                      | `false`                                             |
| `pintia.file.convertChineseCharacters`       | Convert Chinese characters in the problem file name to pinyin and Chinese punctuation to English punctuation to avoid compilation or debugging issues with some compilers.                                        | `false`                                             |
| `pintia.file.customProblemSetName`           | Customize the problem set folder name. Accepts a JSON string that maps the problem set ID to a custom name and has the highest priority.                                                                          | `{}`                                                |
| `pintia.file.invalidCharReplacement`         | The character used to replace characters that are invalid in file or folder names (`<>:"/\|?*`). Set it to an empty string to remove them; a value containing invalid characters or whitespace falls back to `_`. | `_`                                                 |
| `pintia.searchIndex.ignoreZOJ`               | Specify whether to ignore the problem set, **_ZOJ Problem Set_**, in the problem search index.                                                                                                                    | `true`                                              |
| `pintia.searchIndex.ignoreLockedProblemSets` | Specify whether to ignore locked problem sets in the problem search index.                                                                                                                                        | `true`                                              |
| `pintia.searchIndex.autoRefresh`             | Specify whether to automatically refresh the problem search index when the Pintia Extension is activated. It is not recommended, as problem sets change infrequently while fetching the index is time-consuming.  | `false`                                             |
| `pintia.problemHistoryListSize`              | Specify the size of the problem preview history list.                                                                                                                                                             | `200`                                               |
| `pintia.telemetry.enabled`                   | Send anonymous usage data to help improve the extension; respects VS Code's global telemetry setting.                                                                                                             | `true`                                              |

## 4. Data & Privacy

This extension uses Azure Application Insights to collect anonymous usage data in order to improve problem search, preview and the overall experience. Collection is enabled by default and respects VS Code's global telemetry setting. You can also disable it for this extension with `pintia.telemetry.enabled`; if either switch is off, no data is sent.

- **Collected**: anonymous installation ID, feature/command names and counts, operation durations, search index size, preview source, external link kind (reference code/search engine/problem/problem set), sign-in state and method, extension and VS Code versions, OS and UI language.
- **Not collected**: PTA cookie, username/email/user ID, search keywords, problem titles/statements, source code, test input/output, file paths, URLs, submission IDs, error messages or stack traces.
- **About machine identifiers**: the telemetry library also sends VS Code's anonymous machine identifier (`user_Id`); this field cannot be disabled separately.
- Data is sent to Azure Application Insights for aggregate statistics only, not for advertising or sale, and may involve cross-border transfer. See [PRIVACY_en-US.md](./PRIVACY_en-US.md) for details.

To disable: set VS Code's `telemetry.telemetryLevel` to `off`, or set `pintia.telemetry.enabled` to `false`.

## 5. Want Help?

When you meet any problem, you can check out the [Troubleshooting](https://github.com/jinzcdev/vscode-pintia/wiki/Troubleshooting) and [FAQ](https://github.com/jinzcdev/vscode-pintia/wiki/FAQ) first.

If your problem still cannot be addressed, feel free to [file an issue](https://github.com/jinzcdev/vscode-pintia/issues/new/choose).

## 6. Release Notes

Refer to [CHANGELOG](./CHANGELOG_en-US.md) | [中文文档](../CHANGELOG.md)
