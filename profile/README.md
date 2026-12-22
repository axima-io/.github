<div align="center">
  <img src="https://raw.githubusercontent.com/alanchan-io/Axima/main/assets/axima-logo.png" width="120" alt="Axima" />
  <h1>Axima</h1>
  <p>可驗證的上下文壓縮 · AI Agent 工具 · WebGPU 渲染</p>
  <p><em>Verifiable context compression · AI agent tooling · WebGPU rendering</em></p>
</div>

Axima 是一個由 [Alan Chan (@alanchan-io)](https://github.com/alanchan-io) 維護的開源實驗系列，仍在學習與迭代中。核心想法很簡單：壓縮不應該是黑箱——保留了什麼、丟棄了什麼、為什麼，都應該可以核對與還原。

*Axima is an open-source experiment series maintained by [Alan Chan (@alanchan-io)](https://github.com/alanchan-io), still learning and iterating. The core idea is simple: compression should not be a black box — what was kept, what was dropped, and why should be verifiable and reversible.*

## 三條技術線 / Three lines

- **可驗證壓縮 / Verifiable compression** — 確定性、CJK 準確的上下文壓縮，附保真度量測與可逆還原。入口：[axima-compress](https://github.com/alanchan-io/axima-compress)、[axima-agent-flux](https://github.com/alanchan-io/axima-agent-flux)
- **Agent 生態 / Agent ecosystem** — 一組 `axima-agent-*` 小模組：快取、成本、評估、流程、護欄等，各自獨立、零依賴。入口：[axima-agent](https://github.com/alanchan-io/axima-agent)
- **WebGPU 渲染 / WebGPU rendering** — PrismRT 渲染模組與即時示範。入口：[Axima-RT](https://github.com/alanchan-io/Axima-RT)（[live demo](https://alanchan-io.github.io/Axima-RT/)）

## 快速開始 / Quick start

```bash
pip install axima
```

總入口與完整模組索引：[alanchan-io/Axima](https://github.com/alanchan-io/Axima) · 文件中心：[Axima-DOCS](https://github.com/alanchan-io/Axima-DOCS) · 線上試玩：[壓縮 demo](https://alanchan-io.github.io/Axima-DOCS/demo.html)

*Start at [alanchan-io/Axima](https://github.com/alanchan-io/Axima) for the full module index, or try the [browser demo](https://alanchan-io.github.io/Axima-DOCS/demo.html).*

## 說明 / Notes

- 目前各模組的倉庫暫時仍放在 [@alanchan-io](https://github.com/alanchan-io) 個人帳號下，這個組織頁面是系列的門面與索引；搬遷會分階段進行，不會一次過改動所有連結。
- 全部模組以純標準庫打包、零依賴為目標，並附 CI 測試。
- 個人網站：[alanchan-io.github.io](https://alanchan-io.github.io)

*Repositories currently live under [@alanchan-io](https://github.com/alanchan-io); this organization is the series' front door and index. Migration, if it happens, will be staged so links keep working.*
