# Xiaohongshu Monitor · Social Listening & Excel Reports

<img src="design/v2/logo/xhs-monitor-logo-128.png" width="56" height="56" alt="Xiaohongshu Monitor">

[简体中文](README.md) · English

Search Xiaohongshu (REDnote / XHS) notes by keyword and publication date, export to Excel, and use a previous report to compare likes, saves, and comments on the same notes.

[**Download and install**](#download) · [**See an Excel report example**](#excel-report-example) · [Built-in analysis template](#built-in-analysis-framework) · [Report an issue](https://github.com/slirens/xiaohongshu-monitor/issues)

Available for Windows, macOS, and Linux, with a preview HUAWEI Browser extension for HarmonyOS PCs. AI analysis is optional, and Markdown templates let you customize reports.

**For lawful, noncommercial use only.** Automated browsing may trigger [platform restrictions](#permitted-use-and-platform-restrictions).

![v1.1.1 Windows task setup](design/v2/screenshots/windows/1080x660/en/FA-01.png)

## Download

| Platform | Downloads | Release notes |
| --- | --- | --- |
| Windows | [Setup x64](https://github.com/slirens/xiaohongshu-monitor/releases/download/v1.1.2/xiaohongshu-monitor-v1.1.2-windows-x64-setup.exe) · [Setup x86](https://github.com/slirens/xiaohongshu-monitor/releases/download/v1.1.2/xiaohongshu-monitor-v1.1.2-windows-x86-setup.exe) | [v1.1.2](https://github.com/slirens/xiaohongshu-monitor/releases/tag/v1.1.2) |
| macOS | [DMG Apple Silicon](https://github.com/slirens/xiaohongshu-monitor/releases/download/v1.1.2/xiaohongshu-monitor-v1.1.2-macos-arm64.dmg) · [DMG Intel x64](https://github.com/slirens/xiaohongshu-monitor/releases/download/v1.1.2/xiaohongshu-monitor-v1.1.2-macos-x86_64.dmg) | [v1.1.2](https://github.com/slirens/xiaohongshu-monitor/releases/tag/v1.1.2) |
| Linux | [DEB x64](https://github.com/slirens/xiaohongshu-monitor/releases/download/v1.1.2/xiaohongshu-monitor-v1.1.2-linux-amd64.deb) | [v1.1.2](https://github.com/slirens/xiaohongshu-monitor/releases/tag/v1.1.2) |
| HarmonyOS PC | [HUAWEI Browser extension ZIP (preview)](https://github.com/slirens/xiaohongshu-monitor/releases/download/v1.1.2/xiaohongshu-monitor-v1.1.2-harmonyos-browser.zip) · [Installation guide](harmonyos/README.md#harmonyos-pc-extension) | [v1.1.2](https://github.com/slirens/xiaohongshu-monitor/releases/tag/v1.1.2) |

[Download the SHA-256 checksums](https://github.com/slirens/xiaohongshu-monitor/releases/download/v1.1.2/SHA256SUMS.txt) and compare the checksum of your downloaded file with its entry.

The Windows installers are Authenticode-unsigned. The macOS apps are ad-hoc signed and have not been notarized by Apple. Your operating system may show a security prompt on first launch.

### Quick start

1. **Install and open.** Choose the package or extension that matches your system and processor. See the platform instructions below.
2. **Run a search.** In **New monitoring**, enter one keyword, select a date range, and choose **Start monitoring**. If prompted, sign in to Xiaohongshu in the browser window or tab that opens, then follow the app's instructions to continue. Separate multiple keywords with spaces.
3. **Open the Excel report.** After the run, open the desktop app's report folder or select **Download Excel** in the HUAWEI Browser extension. AI analysis is optional. To enable it, select a provider and enter its API key in **More settings**. The app sends note excerpts and data needed for the summary to that provider.

<details>
<summary>Installation and first launch by platform</summary>

- **Windows.** On Windows 10 or later, use Setup x64 on an x64 system or Setup x86 on 32-bit Windows. Open the app from the Start menu. It supports Microsoft Edge, Google Chrome, and the Chromium mode in 360 browsers. Uninstall from Settings → Apps.
- **macOS.** On macOS 14 or later, choose the DMG for your processor and drag the app to Applications. In Safari Settings → Advanced, enable features for web developers. In Develop → Developer Settings, enable **Allow JavaScript from Apple Events**. Allow the app to control Safari when macOS asks.
- **Linux.** On Ubuntu 22.04 or 24.04 Desktop (x64), install Google Chrome. Open the DEB with your software installer or run `sudo apt install ./xiaohongshu-monitor-v1.1.2-linux-amd64.deb`, then open the app from the applications menu. APT will ask for downgrade confirmation if a previously released package with a higher version number is installed.
- **HarmonyOS PC (extension preview).** Use HarmonyOS 6.0 or later and HUAWEI Browser 5.1.10.300 or later. Extract the ZIP, open Manage extensions, and load the folder containing `manifest.json`. Open the workbench from the extension and leave it open while monitoring. [Extension installation guide](harmonyos/README.md)

</details>

## Excel report example

Excel reports can include note titles, text, original post links, and engagement counts.

For example, search for “羊绒衫” (cashmere sweaters) and export your first report. On your next run, select **Continue monitoring**, load the workbook, and adjust the keywords and dates as needed. The new workbook summarizes newly found notes and records engagement changes for notes the app successfully revisits.

The figures below are fictional and show a comparison for one note. The workbook records these values for each note in the overview and date sheets.

| Metric | Previous | Current | Change | Change (%) |
| --- | ---: | ---: | ---: | ---: |
| Likes | 120 | 150 | +30 | +25% |
| Saves | 20 | 28 | +8 | +40% |
| Comments | 10 | 15 | +5 | +50% |

## What's new in v1.1.2

- **Faster report loading when continuing monitoring.** Windows, macOS, and Linux read saved continuation data directly where supported, so keywords and dates load faster. Older report formats can still be imported.
- **Restored Excel file naming.** All four platforms include the first keyword, run date, keyword count, and run start time, as in `宝山_2026-11-24_2词_173050.xlsx`. Names use Beijing time at the start of the run. Desktop apps append a number for duplicate names.

The desktop apps follow the system display language, and the HarmonyOS extension follows the browser language.

[View the v1.1.1 interface design reference](design/v2/reference/F1A-苹果基准-完整版.png)

## Built-in analysis framework

Use an optional AI API from OpenAI, Claude, Gemini, DeepSeek, Kimi, GLM, or Qwen. A Markdown template lets you customize sentiment analysis, topic summaries, and workbook structure.

[Download the built-in Markdown template](https://github.com/slirens/xiaohongshu-monitor/releases/download/v1.1.2/analysis-template.md) · [View source](报告生成模板.md)

| Level | Built-in framework |
| --- | --- |
| Individual notes | Use the title and body to assess relevance, sentiment and topic, then write a one-sentence summary. Distinguish firsthand accounts, opinions and claims that need verification. |
| Summary | Describe the scope and sample size, then summarize themes, risks and open questions. Continued runs append discoveries and changes by run date. |
| Overview and detail | Deduplicate the overview by note, group date sheets by publication date and view each keyword separately. Details contain the note URL and previous counts, current counts, absolute changes and percentage changes for likes, saves and comments. |

### How to customize and import the template

1. Download the template and save a copy as a `.md` file. Start with the text under `分析规则` (Analysis rules) and `总结` (Summary). For example, ask for a separate section on after-sales complaints with source links and current status. The JSON can stay as it is when you only want to change the focus of the analysis.
2. To change AI output, edit `analysisFields` for note-level fields and `summarySections` for summary sections in the `report-schema` JSON. Edit `title` and `instruction` and keep the corresponding `key`. Note fields support `text`, `boolean` and `enum`. List enum choices in `values`.
3. To change workbook columns, reorder the relevant `columns` in `sheets`. Available worksheet kinds are `summary`, `overview`, `date` and `keyword`. For example, move `comments_delta` and `comments_rate` after `title` to display comment changes beside titles. Add a new analysis field to a sheet by placing its `key` in that sheet's `columns`.
4. Save the Markdown in UTF-8. Keep a valid JSON object with `"version": 1` inside the `report-schema` block. Import and select the file under **More settings → Report template**, and enter your AI service's API key to run template-guided analysis.

The app calculates engagement changes from observed counts. The `likes`, `saves` and `comments` columns hold the current values. Each supports `_previous`, `_delta` and `_rate` suffixes for previous values, absolute changes and percentage changes. The app exports engagement figures and follows the workbook layout with AI disabled. Older templates with the `总结`, `总表` and `日期` headings use the default layout.

Desktop reports are written to the local `reports` folder. The browser extension downloads the workbook directly.

## Permitted use and platform restrictions

**For lawful, noncommercial use only.** The source code is available for noncommercial purposes such as learning, research, and testing. Use for unlawful activities or commercial gain is prohibited. Before using the app, ensure you are authorized to access and process the content and comply with applicable laws and Xiaohongshu's rules.

**Automated browsing may trigger Xiaohongshu's account safeguards.** The platform may flag this activity as unusual, issue an account warning, request verification, or restrict access. According to the platform's account notice, repeated violations may affect account privileges and traffic. If you receive a warning or encounter a restriction, stop the task and follow the platform's instructions.

## Build and run

### Linux

To build from source, use amd64 Linux, `dpkg-deb`, and the official Node.js 24 LTS distribution with npm. Run `bash linux/build-deb.sh` from the repository root.

Reports are saved to `~/.local/share/xiaohongshu-monitor/reports` by default.

### HarmonyOS PC

See the [installation and build guide](harmonyos/README.md) to build the extension from source.

### macOS

To build from source, install the Xcode Command Line Tools and the official Node.js 24 LTS distribution with npm. Run `bash macos/build.sh` from the repository root. The app is built in `macos-output`, and reports are stored in `~/Library/Application Support/Xiaohongshu Monitor/reports`.

### Windows

To build from source, have Microsoft Edge or Google Chrome available and use Node.js with npm for the target architecture. Run the command for your architecture from the repository directory.

- Use Node.js 24 LTS for x64 and run `pwsh -File .\build.ps1`.
- Use 32-bit Node.js 22 LTS for x86 and run `pwsh -File .\build.ps1 -Architecture x86 -OutputDirectory .\dist\windows-x86 -Node "C:\tools\node-x86\node.exe"`. Replace the example Node.js path with your own.

## Continue monitoring

Choose **Continue monitoring** to load the latest report, or select another Excel report. You can add or remove restored keywords and adjust the dates. The app searches the edited list, revisits accessible notes associated with those keywords, and saves new findings and engagement changes in a new workbook. History for removed keywords stays in the report.

The summary retains each update by run date. The overview and publication-date sheets show the prior and current likes, saves, and comments, along with the absolute and percentage changes. Comparisons use counts available in both runs. A zero baseline keeps the absolute change and leaves the percentage blank. When AI analysis is enabled, the report summary also uses the new findings and engagement changes.

## Date range and scrolling

With Latest sorting and Scroll to bottom selected, the app finishes scanning the current screen and stops scrolling that keyword once it sees a note published before the start date. Notes on the start date remain eligible. If the start date is outside the six-month preset, this combination uses the site's unrestricted publication-date option.

## License

The project uses its own noncommercial license. [Full license terms](LICENSE)

When publicly distributing this project's code under this license in a source-code repository, including modified versions and derivative works, you must identify the original project and add a clickable link in the first paragraph immediately below the main title of the README displayed on the repository homepage. If the README has no main title, put the link in a standalone first paragraph at the start.

```markdown
Original project · [Xiaohongshu Monitor](https://github.com/slirens/xiaohongshu-monitor)
```
