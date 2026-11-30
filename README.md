# 拼题A (Pintia) for VS Code

> 在 VS Code 中练习拼题 A 编程类习题

<img style="width: 65%; max-width: 75%;" src="https://raw.githubusercontent.com/jinzcdev/vscode-pintia/main/docs/imgs/vscode-pintia-logo.png" alt="Pintia Logo">

[![VS Code](https://vsmarketplacebadges.dev/version-short/jinzcdev.vscode-pintia.svg?label=VS%20Code&style=flat&color=blue)](https://marketplace.visualstudio.com/items?itemName=jinzcdev.vscode-pintia)
[![Open VSX](https://img.shields.io/open-vsx/v/jinzcdev/vscode-pintia?label=Open%20VSX&style=flat&color=purple)](https://open-vsx.org/extension/jinzcdev/vscode-pintia)
[![Downloads](https://vsmarketplacebadges.dev/downloads-short/jinzcdev.vscode-pintia.svg?label=Downloads&style=flat&color=green)](https://marketplace.visualstudio.com/items?itemName=jinzcdev.vscode-pintia)
[![Installs](https://vsmarketplacebadges.dev/installs-short/jinzcdev.vscode-pintia.svg?label=Installs&style=flat&color=green)](https://marketplace.visualstudio.com/items?itemName=jinzcdev.vscode-pintia)
[![English Document](https://img.shields.io/badge/Docs-English-blue?style=flat)](./docs/README_en-US.md)
[![License](https://img.shields.io/github/license/jinzcdev/vscode-pintia?label=License&style=flat&color=orange)](./LICENSE)

‼️ 国内可访问 [Gitee 镜像仓库](https://gitee.com/jinzcdev/vscode-pintia). ‼️

⬇️ 安装 Pintia: [Visual Studio Marketplace](https://marketplace.visualstudio.com/items?itemName=jinzcdev.vscode-pintia), [VS Code (推荐)](https://code.visualstudio.com/) or [Install from VSIX](https://github.com/jinzcdev/vscode-pintia/releases/latest)

## 0. 运行条件

- [VS Code 1.75.0+](https://code.visualstudio.com/)

## 1. 功能

### 1.1 登录/登出

<img style="width: 65%;" src="https://raw.githubusercontent.com/jinzcdev/vscode-pintia/main/docs/imgs/signin.png" alt="登录">

- 只需在 PTA 侧边栏的 `题目集` 视图中点击 `登录拼题A`，即可登录拼题A。（目前，支持 **微信二维码**、**Cookie** 登录）。
- 你也可以使用以下命令来登录/退出。
    - **PTA: Sign In**
    - **PTA: Sign Out**

---

### 1.2 预览题目

<img style="width: 85%;" src="https://raw.githubusercontent.com/jinzcdev/vscode-pintia/main/docs/imgs/preview.png" alt="预览问题">

- 点击问题，即可查看问题描述

    > ⭐️ **注意：**
    >
    > - 你可以通过修改配置项 `pintia.workspaceFolder` 来指定存储题目文件的工作区路径。默认值为 **\$HOME/.pintia/codes**
    > - 你可以通过 `PTA: Change the Default Language` 命令来更换默认语言

---

### 1.3 编辑器快捷键

<img style="width: 65%;" src="https://raw.githubusercontent.com/jinzcdev/vscode-pintia/main/docs/imgs/shortcuts.png" alt="编辑器快捷键">

- 该插件支持 5 个编辑器快捷键（可通过配置项 `pintia.editor.shortcuts` 选择显示哪些按钮以及它们的顺序）
    - `提交/Submit`：向拼题 A 提交你的答案
    - `测试/Test`：用 **自定义的测试样例** 或 **默认样例** 测试你的答案
    - `预览题目/Preview`: 在源文件中打开习题预览
    - `添加笔记/AddNote`：在代码块底部插入笔记块
    - `计时/Timer`: 开始、暂停或继续本题的计时

---

### 1.4 自定义测试样例

<img style="width: 85%;" src="https://raw.githubusercontent.com/jinzcdev/vscode-pintia/main/docs/imgs/snippets.png" alt="自定义测试样例">

- 你可以把你的代码放在 `@pintia code=start` 和 `@pintia code=end` 之间（在编辑区中输入 `ptacode` 来快速添加）
- 另外，你可以把你的 **自定义测试样例** 放在 `@pintia test=start` 和 `@pintia test=end` 之间（输入 `ptatest` 可以快速添加），并点击 `Test custom sample {i}` 以快速测试你的代码。
- 点击 `Test` 后，你可以选择「运行全部测试用例」、从默认/题目内/自定义样例中多选、直接输入测试数据或从文件读取；结果页会对提供期望输出的样例判定 Passed/Failed，并在失败时展示逐行 Diff。

> ⭐️ **Note:** 在点击 `submit` 或 `test` 提交你的代码时，只有在包裹在 `@pintia code=start` 和 `@pintia code=end` 之间的代码会被提交给拼题 A 判题器。

---

### 1.5 搜索题目

点击 `题目集` 视图顶部的 `搜索` 图标，或者打开命令面板，使用 `PTA: Search Problem` 快捷命令。

<img style="width: 85%;" src="https://raw.githubusercontent.com/jinzcdev/vscode-pintia/main/docs/imgs/search-whole.png" alt="搜索题目">

---

### 1.6 笔记功能

点击 `Preview` 右侧的 `添加笔记` CodeLens（或在代码编辑区键入 `ptanote`）即可在代码块最下方生成笔记块，在其中输入你的笔记，下次预览题目时，笔记会以 Markdown 的形式解析并预览。每个题目文件只允许有一个笔记块；重复点击 `添加笔记` 会给出提示。笔记块内的 Markdown 语法会像 `.md` 文件一样高亮；点击笔记块上方的 `格式化笔记` CodeLens（或执行 `PTA: 格式化笔记块` 命令），会用你为 Markdown 配置的格式化器整理笔记内容。

<img style="width: 85%;" src="https://raw.githubusercontent.com/jinzcdev/vscode-pintia/main/docs/imgs/note.png" alt="笔记">

> ⭐️ **Note:** 笔记块保存在你的题目源文件中，并会随代码一起提交到拼题 A。提交代码后，重新点击编辑器的 `Preview`，或者下次预览本题时，会显示你的笔记。

---

### 1.7 题目收藏

你可以将鼠标悬停在题目集或预览历史中的题目上，点击右侧的收藏按钮将其加入收藏。该功能不依赖于官方的服务，因此只能将收藏的题目存储在本地。后续会考虑使用其他方式实现数据的同步。

---

### 1.8 代码片段

你可以在代码编辑器中输入以下前缀来快速生成相应的代码块，如下所示。

| 前缀            | 说明                                                                                           |
| --------------- | ---------------------------------------------------------------------------------------------- |
| ptacode         | 把你的代码放在 `@pintia code=start/end` 中，当你点击 `Submit` 按钮时，插件会自动识别它         |
| ptatest         | 将你的自定义测试样例放在 `@pintia test=start/end` 中，当你点击 `Test` 按钮时，插件会自动识别它 |
| ptacpp_stdc++   | 获取头文件为 `bits/stdc++.h` 的 cpp 模板                                                       |
| ptacpp_iostream | 获取带有 `iostream` 头文件的 cpp 模板                                                          |
| ptaclang        | 获取带有头文件 `stdio.h` 的 clang 模板                                                         |
| ptajava_buffer  | 获取带有 `BufferedReader` 的 java 模板                                                         |
| ptajava_scanner | 获取带有 `Scanner` 的 java 模板                                                                |
| ptanote         | 生成 `@pintia note=start/end` 笔记块                                                           |

---

### 1.9 答题计时

- 在题目源文件中点击 `Timer` CodeLens，或点击状态栏的计时器，即可开始、暂停或继续本题的计时；关闭正在计时的题目文件会自动暂停并提示。
- 只有提交时本题正在计时、且提交结果为 Accepted，才会记录本次用时并弹出通知。
- 点击 PTA 侧边栏的 `答题耗时统计` 图标（或执行 `PTA: 答题耗时统计` 命令），可以按题目集查看每题的趋势图与 AC 明细。

---

## 2. 插件命令

使用 `Ctrl+Shift+P` （in Windows) 或 `Command+Shift+P` (in MacOS) 打开命令面板并输入 `pta` 可快速使用插件的相关命令。

| 命令                               | 描述                | 备注                                                                           |
| ---------------------------------- | ------------------- | ------------------------------------------------------------------------------ |
| `pintia.openPintiaHome`            | 打开拼题A主页       |                                                                                |
| `pintia.clearCache`                | 清除题目缓存        | 发现题目集信息与官方不同时可使用该命令                                         |
| `pintia.signIn`                    | 登录                |                                                                                |
| `pintia.signOut`                   | 退出登录            |                                                                                |
| `pintia.refreshExplorer`           | 刷新题目列表        | 同时拉取最新的题目集信息                                                       |
| `pintia.changeDefaultLanguage`     | 修改默认编程语言    | 可设置拼题 A 官方所支持的所有语言                                              |
| `pintia.changeWorkspaceFolder`     | 修改工作区文件夹    |                                                                                |
| `pintia.checkIn`                   | 签到拼题 A 教育商店 | 建议在配置项中设置成自动签到                                                   |
| `pintia.reportIssue`               | 问题反馈            |                                                                                |
| `pintia.searchProblem`             | 搜索题目            | 默认忽略 ZOJ 题目集，可在配置项中修改                                          |
| `pintia.refreshProblemSearchIndex` | 刷新题目搜索索引    | **增量**同步本地 JSON 索引（`~/.pintia/search_index.v2.json`），仅拉取新增题目 |
| `pintia.openWorkspace`             | 打开 Pintia 工作区  |                                                                                |
| `pintia.addNote`                   | 添加笔记            | 在代码块末尾插入笔记块                                                         |
| `pintia.formatNote`                | 格式化笔记块        | 使用 Markdown 格式化器整理笔记内容                                             |
| `pintia.toggleTimer`               | 开始/暂停/继续计时  | 也可点击状态栏的计时器                                                         |
| `pintia.timerMenu`                 | 计时器操作          | 结束本次计时等低频操作                                                         |
| `pintia.showTimerStats`            | 答题耗时统计        |                                                                                |
| `pintia.clearViewedProblems`       | 清除题目预览历史    |                                                                                |
| `pintia.clearFavoriteProblems`     | 清除我的收藏夹      |                                                                                |
| `pintia.welcome`                   | 查看插件使用指南    |                                                                                |
| `pintia.openExtensionRepo`         | 打开插件仓库        |                                                                                |

## 3. 插件主要配置

| 设置名称                                     | 描述                                                                                                                                        | 默认值                                              |
| -------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------- |
| `pintia.workspaceFolder`                     | 工作区文件夹的路径（存储题目源文件）。                                                                                                      | `""`                                                |
| `pintia.defaultLanguage`                     | 设置答题时默认使用的编程语言。                                                                                                              | `C++ (g++)`                                         |
| `pintia.previewProblem.openAndCodeIt`        | 指定是否在预览题目时自动打开代码编辑器，开启时建议不要将 `pintia.previewProblem.defaultOpenedMethod` 设置为 `总是询问`。                    | `false`                                             |
| `pintia.previewProblem.defaultOpenedMethod`  | 指定预览题目时打开代码编辑器的方式，默认为 `总是询问`。                                                                                     | `Always ask`                                        |
| `pintia.paging.pageSize`                     | 指定当题目集较大时候，是否对题目列表分页。pageSize 为 0 表示不分页。                                                                        | `100`                                               |
| `pintia.showLocked`                          | 指定是否显示未解锁的题集（一些教材题目集）。                                                                                                | `true`                                              |
| `pintia.autoCreateProblemSetFolder`          | 指定创建题目源文件时是否自动创建其习题集文件夹并将源代码文件放入相应的文件夹中。                                                            | `true`                                              |
| `pintia.editor.shortcuts`                    | 自定义编码时的编辑器快捷键。                                                                                                                | `["Submit", "Test", "Preview", "AddNote", "Timer"]` |
| `pintia.enableStatusBar`                     | 指定是否显示 PTA 状态栏。                                                                                                                   | `true`                                              |
| `pintia.timer.enableStatusBar`               | 指定计时时是否在状态栏显示计时器。                                                                                                          | `true`                                              |
| `pintia.codeColorTheme`                      | 指定代码着色主题。                                                                                                                          | `atom-one`                                          |
| `pintia.autoCheckIn`                         | 指定是否在激活插件时自动签到 PTA 教育商店。                                                                                                 | `true`                                              |
| `pintia.file.problemFileNameFormat`          | 设置题目文件的命名格式。支持变量：`{label}`（题目标签）、`{title}`（题目标题）、`{pid}`（题目ID）、`{psid}`（题目集ID）。                   | `{label} {title}`                                   |
| `pintia.file.replaceSpaceWithUnderscore`     | 指定是否将题目文件名中的空格替换为下划线。启用后，"A1001 Hello World" 将变为 "A1001_Hello_World"。                                          | `false`                                             |
| `pintia.file.convertChineseCharacters`       | 将题目文件名中的中文字符转换为拼音，中文标点符号转换为英文标点，可避免某些编译器无法编译或调试源文件。                                      | `false`                                             |
| `pintia.file.customProblemSetName`           | 自定义题目集文件夹名称。接受一个 JSON 字符串，将题目集 ID 映射到自定义名称并具有最高优先级。                                                | `{}`                                                |
| `pintia.file.invalidCharReplacement`         | 用于替换文件名与题集文件夹名中非法字符（`<>:"/\|?*`）的字符。设为空字符串表示直接删除这些字符；若该值本身包含非法字符或空白，将回退为 `_`。 | `_`                                                 |
| `pintia.searchIndex.ignoreZOJ`               | 指定搜索题目时，是否忽略 **_ZOJ Problem Set_** 题集。                                                                                       | `true`                                              |
| `pintia.searchIndex.ignoreLockedProblemSets` | 指定搜索题目时，是否忽略 **_未被解锁的_** 题集。                                                                                            | `true`                                              |
| `pintia.searchIndex.autoRefresh`             | 指定是否在激活插件时自动刷新题目搜索索引（不推荐，增量刷新仍可能较耗时）。                                                                  | `false`                                             |
| `pintia.problemHistoryListSize`              | 指定题目预览历史列表的大小。                                                                                                                | `200`                                               |
| `pintia.telemetry.enabled`                   | 指定是否发送匿名使用数据以改进插件；同时遵循 VS Code 的全局遥测设置。                                                                       | `true`                                              |

### 题目搜索索引（开发者）

搜索索引以 **JSON v2** 形式持久化（含游标元数据，支持增量刷新）。为兼容已发布旧版插件，采用双文件：

| 路径                             | 说明                                                                    |
| -------------------------------- | ----------------------------------------------------------------------- |
| `~/.pintia/search_index.v2.json` | **新版**唯一读写的本地索引                                              |
| `~/.pintia/search_index.json`    | **旧版**扁平索引；新版仅作一次性迁移源，**永不写入/删除**（回退安全垫） |
| `resources/search_index.json`    | 扩展内置 v2 种子（本地无索引时复制到 `search_index.v2.json`）           |

升级时若仅有旧版 `search_index.json`，会迁移生成 `search_index.v2.json` 并保留原文件。回退旧版后仍可读原 v1 文件正常搜索（数据可能略旧，可在旧版执行 Refresh，或再升级使用 v2）。

`Refresh Problem Search Index` 命令会按题集/题型 **游标增量** 拉取新题，避免每次全量重建触发限流。

**离线构建种子索引**（不参与 VSIX 打包，仅供开发者本地生成 `resources/search_index.json`）：

```bash
# 需要 Pintia Cookie
PINTIA_COOKIE="your_cookie" npm run build:search-index

# 全量重建并指定输出路径
PINTIA_COOKIE="..." npm run build:search-index -- --output ./resources/search_index.json --mode full
```

## 4. 数据与隐私

本扩展使用 Azure Application Insights 收集匿名使用数据，用于改进题目搜索、题目预览与整体使用体验。默认开启，并遵循 VS Code 的全局遥测设置；你也可以通过 `pintia.telemetry.enabled` 单独关闭。任一开关关闭时都不会发送数据。

- **收集**：匿名安装 ID、功能/命令名称与次数、操作耗时、搜索索引规模、预览来源、外链类型（参考代码/搜索引擎/题目/题集）、是否登录与登录方式、扩展与 VS Code 版本、操作系统与界面语言。
- **不收集**：PTA Cookie、用户名/邮箱/用户 ID、搜索关键词、题目标题/题面、源代码、测试输入/输出、文件路径、URL、提交 ID、错误消息或堆栈。
- **关于机器标识**：遥测库会附带 VS Code 的匿名机器标识（`user_Id`），我们无法单独关闭该字段。
- 数据发送到 Azure Application Insights，仅用于聚合统计，不用于广告或出售，可能涉及跨境传输。详细说明见 [PRIVACY.md](./PRIVACY.md)。

关闭方式：将 VS Code 的 `telemetry.telemetryLevel` 设为 `off`，或将 `pintia.telemetry.enabled` 设为 `false`。

## 5. 需要帮助？

在遇到任何问题时，你可以先查看 [故障排除](https://github.com/jinzcdev/vscode-pintia/wiki/Troubleshooting) 和 [常见问题](https://github.com/jinzcdev/vscode-pintia/wiki/FAQ)。

如果问题仍然无法解决，可随时 [创建一个新的 Issue](https://github.com/jinzcdev/vscode-pintia/issues/new/choose)。

## 6. 更新日志

请参考 [CHANGELOG](./CHANGELOG.md) | [英文文档](./docs/CHANGELOG_en-US.md)
