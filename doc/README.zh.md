> [!NOTE]
> 此 README 由 [SKILL](https://github.com/pardnchiu/skill-readme-generate) 生成，英文版請參閱 [這裡](../README.md)。

***

<p align="center">
<strong>CO-LOCATED GO TESTS WITH SCOPED COVERAGE AND REAL-BUG FIXING!</strong>
</p>

<p align="center">
<a href="../LICENSE"><img src="https://img.shields.io/github/v/tag/pardnio/skill-go-test-generate?include_prereleases&style=for-the-badge" alt="Version"></a>
<a href="https://github.com/pardnio/skill-go-test-generate/releases"><img src="https://img.shields.io/github/license/pardnio/skill-go-test-generate?include_prereleases&style=for-the-badge" alt="License"></a>
</p>

***

> Claude Code 技能，針對指定資料夾為 exported API 生成 co-located Go black-box 測試，執行並修復至全綠，對確定的 source bug 做最小修正，並報告 scoped 覆蓋率

## 目錄

- [功能特點](#功能特點)
- [技術堆疊](#技術堆疊)
- [架構](#架構)
- [授權](#授權)

## 功能特點

> `git clone https://github.com/pardnio/skill-go-test-generate ~/.claude/skills/go-test-generate` · [完整文件](../SKILL.md)

- **資料夾範圍黑箱測試** — 為必填目標資料夾的 exported 函式生成 external `<pkg>_test` 測試，與 source 同目錄。
- **僅 Git-Clean 候選** — 跳過具 staged / unstaged / untracked 變動的檔案，僅針對穩定 API 生成測試。
- **FRESH / AUGMENT / SKIP 模式** — 無測試源檔新建、既有 external 測試檔追加去重、內部白箱測試檔則跳過。
- **執行修復含 Source Bug 分流** — 最多 3 輪修復；測試側錯誤修測試，確定的 crash 或契約違反做最小 source 修正並標記 `SOURCE MODIFIED`。
- **Scoped 覆蓋率報告** — 以 `mktemp` 對資料夾產生 profile 而不觸碰 working tree，報告 total + per-func 覆蓋率。

## 技術堆疊

<a href="https://skillicons.dev">
  <img src="https://skillicons.dev/icons?i=md,bash,git,go,github&theme=light" />
</a>

## 架構

```mermaid
graph TB
    A[使用者觸發 /go-test-generate &lt;dir&gt;] --> B[SKILL.md 契約]
    B --> C[Phase 0-5 流程]
    C --> D[&lt;dir&gt;/&lt;file&gt;_test.go]
    C --> E[scoped 覆蓋率報告]
```

## 授權

本專案採用 [MIT LICENSE](../LICENSE)。
