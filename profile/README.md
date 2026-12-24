<div align="center">
  <img src="https://raw.githubusercontent.com/axima-io/.github/main/assets/axima-logo.png" width="120" alt="Axima" />
  <h1>Axima</h1>
  <p>可驗證的上下文壓縮 · AI Agent 工具 · WebGPU 渲染</p>
  <p><em>Verifiable context compression · AI agent tooling · WebGPU rendering</em></p>
</div>

Axima 是一個由 [Alan Chan (@alanchan-io)](https://github.com/alanchan-io) 維護的開源實驗系列，仍在學習與迭代中。核心想法很簡單：壓縮不應該是黑箱——保留了什麼、丟棄了什麼、為什麼，都應該可以核對與還原。

*Axima is an open-source experiment series maintained by [Alan Chan (@alanchan-io)](https://github.com/alanchan-io), still learning and iterating. The core idea is simple: compression should not be a black box — what was kept, what was dropped, and why should be verifiable and reversible.*

## 三條技術線 / Three lines

- **可驗證壓縮 / Verifiable compression** — 確定性、CJK 準確的上下文壓縮，附保真度量測與可逆還原。入口：[axima-compress](https://github.com/axima-io/axima-compress)、[axima-agent-flux](https://github.com/axima-io/axima-agent-flux)
- **Agent 生態 / Agent ecosystem** — 一組 `axima-agent-*` 小模組：快取、成本、評估、流程、護欄等，各自獨立、零依賴。入口：[axima-agent](https://github.com/axima-io/axima-agent)
- **WebGPU 渲染 / WebGPU rendering** — PrismRT 渲染模組與即時示範。入口：[Axima-RT](https://github.com/axima-io/Axima-RT)（[live demo](https://axima-io.github.io/Axima-RT/)）

## 快速開始 / Quick start

```bash
pip install axima
```

總入口與完整模組索引：[axima-io/Axima](https://github.com/axima-io/Axima) · 文件中心：[Axima-DOCS](https://github.com/axima-io/Axima-DOCS) · 線上試玩：[壓縮 demo](https://axima-io.github.io/Axima-DOCS/demo.html)

*Start at [axima-io/Axima](https://github.com/axima-io/Axima) for the full module index, or try the [browser demo](https://axima-io.github.io/Axima-DOCS/demo.html).*

## 點參與 / Get involved

**熱烈歡迎新手！** 唔使識晒先入嚟——維護者都係邊學邊做。由最細嗰步開始就得：

- **傾偈、問問題**：[Discussions](https://github.com/orgs/axima-io/discussions)
- **搵嘢做**：[good first issues](https://github.com/search?q=org%3Aaxima-io+label%3A%22good+first+issue%22+is%3Aopen&type=issues)——細任務，啱第一次貢獻
- **點貢獻**：[CONTRIBUTING](https://github.com/axima-io/.github/blob/main/CONTRIBUTING.md)——報 bug、改文件、加測試、小功能都可以；可以用 AI 輔助，跟返倉庫規則就得
- **成員規則**：[GOVERNANCE](https://github.com/axima-io/.github/blob/main/GOVERNANCE.md)——尊重他人，其餘自由。貢獻過、相處得嚟，會邀請入團體一齊做

*Beginners warmly welcome — the maintainer is learning too. Start small: say hi in [Discussions](https://github.com/orgs/axima-io/discussions), pick a [good first issue](https://github.com/search?q=org%3Aaxima-io+label%3A%22good+first+issue%22+is%3Aopen&type=issues), or read [CONTRIBUTING](https://github.com/axima-io/.github/blob/main/CONTRIBUTING.md). Rules are light: respect other people, freedom otherwise ([GOVERNANCE](https://github.com/axima-io/.github/blob/main/GOVERNANCE.md)). Contributors who stick around get invited to join the org.*

## 說明 / Notes

- 各模組倉庫都在這個組織下，舊連結會自動跳轉到新位置。
- 全部模組以純標準庫打包、零依賴為目標，並附 CI 測試。
- 個人網站：[alanchan-io.github.io](https://alanchan-io.github.io)

*All module repositories live in this organization. Old links redirect automatically.*

## 語言與導航 / Languages & navigation

- [繁體中文](https://github.com/axima-io/.github/blob/main/README.zh-TW.md) · [English](https://github.com/axima-io/.github/blob/main/README.en.md)
- [CONTRIBUTING](https://github.com/axima-io/.github/blob/main/CONTRIBUTING.md) · [GOVERNANCE](https://github.com/axima-io/.github/blob/main/GOVERNANCE.md) · [CODE_OF_CONDUCT](https://github.com/axima-io/.github/blob/main/CODE_OF_CONDUCT.md) · [SECURITY](https://github.com/axima-io/.github/blob/main/SECURITY.md) · [SUPPORT](https://github.com/axima-io/.github/blob/main/SUPPORT.md)
