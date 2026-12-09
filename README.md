<div align="center">

![Lode Runner HD — 淘金者高清重製版封面](social-preview.png)

# ⛏️ Lode Runner HD · 淘金者高清重製版

**經典 1983《Lode Runner》高清 HTML5 重製版 — 4 大章節・20 關完整戰役・手機雙手觸控・免安裝即開即玩！**

[![Play Now on GitHub Pages](https://img.shields.io/badge/%E2%96%B6_%E7%AB%8B%E5%8D%B3%E9%96%8B%E7%8E%A9-GitHub_Pages-f5b83d?style=for-the-badge&logo=githubpages&logoColor=111827)](https://nmxmak.github.io/lode-runner-hd/)
![20 Stages](https://img.shields.io/badge/20_%E9%97%9C%E6%88%B0%E5%BD%B9-4_%E5%A4%A7%E7%AB%A0%E7%AF%80-22d3ee?style=for-the-badge)
![Zero Dependencies](https://img.shields.io/badge/%E5%96%AE%E6%AA%94%E9%9B%A2%E7%B7%9A-Zero_Build-4ade80?style=for-the-badge)

👉 **直接喺瀏覽器／手機玩：[https://nmxmak.github.io/lode-runner-hd/](https://nmxmak.github.io/lode-runner-hd/)**

</div>

---

## ✨ 遊戲特色 Features

- **🎨 高反差高清美術（HD Art）**：重繪礦坑背景、立體紅磚與鋼石、閃耀金條，並針對高可讀性採用「雪白電青探險家」對決「螢光毒綠機械守衛」配色，暗底紅磚下依然一眼分清敵我。
- **📱 手機雙手手掣＋一鍵全屏**：
  - **左手方向控制**：可隨時切換 **🕹 虛擬搖桿**／**✚ 大十字方向掣**，支援 **8 向斜推自動對齊爬梯** 與防誤放鋼索保護。
  - **右手獨立挖窿**：錯位大型 **↙ 挖左**／**↘ 挖右** 街機圓掣，單手拇指快速連環斜挖。
  - **⛶ 一鍵全屏／沉浸滿屏**：支援原生 Fullscreen API 與手機 PWA 沉浸滿屏自動降級；橫屏自動切入掌機模式。
- **🗺 4 大章節・20 關完整戰役**：每關皆經自動驗關器通過 **防開局夾殺、防斷頭梯、1–3 層階梯挖可達性** 檢核；內置 **1–20 快速數字跳關格** 與 `localStorage` 通關／最高分存檔。
- **⚖️ 原汁原味 1983 節奏＋3 段變速**：預設校準經典 `1.0×` 速度與開局 `0.85s` 保護時間，可隨時切換 **🐢 慢速 `0.8×` ／ ⚖ 經典 `1.0×` ／ ⚡ 高速 `1.35×`**。
- **🎵 Web Audio 復古動態配樂與音效**：零外部音檔，純 Web Audio 合成 64 步復古配樂（拎齊金塊開逃生梯會自動加速＋加高八度緊湊旋律！）及挖磚、拾金、困敵、過關音效，BGM／SFX 獨立開關。
- **📦 零依賴單檔架構**：全部高清 WebP 貼圖、引擎與音樂內嵌於單一 [index.html](index.html)，無需任何 build 工具即可離線或經 GitHub Pages 即開即玩。

---

## 🗺 20 關戰役一覽 Campaign

| 章節 | 關卡範圍 | 核心玩法與挑戰 |
| :--- | :---: | :--- |
| **第一章 · 古礦入門** | `1 – 5` | 爬梯吊索、誘敵踩頭、經典雙層連挖、空中裂谷、假磚秘道黃金地窖 |
| **第二章 · 機關謎題** | `6 – 10` | 金字塔斜挖、雙塔鋼索、假磚迷陣、深井回廊、誘敵吐金陣 |
| **第三章 · 守衛圍城** | `11 – 15` | 3-2-1 連環階梯挖、懸空鎖鏈、雙層暗道、交叉坑道、紅磚鋼石堡壘 |
| **第四章 · 宗師試煉** | `16 – 20` | 大金字塔掘金、雙子尖塔、假磚深淵、四守衛重鎮、王者黃金聖殿終局 |

---

## 🎮 操作方式 Controls

| 操作 | 手機觸控 | 電腦鍵盤 |
| :--- | :--- | :--- |
| **移動／爬梯／吊索** | 左手虛擬搖桿／十字掣（支援斜推自動爬梯） | `↑ ↓ ← →` 或 `W A S D` |
| **挖左邊紅磚** | 右手 `↙ 挖左` | `Z` / `J` / `Q` |
| **挖右邊紅磚** | 右手 `↘ 挖右` | `X` / `K` / `E` |
| **選擇關卡（1–20）** | 左上角 `關 X/20 ▾` | 點擊左上角關卡掣 |
| **重開／暫停** | 頂部 `↺` / `⏸` | `R` 重開 · `P` / `Esc` 暫停 |
| **全屏／音樂／音效** | 頂部 `⛶` / `🎵` / `🔊` | `F` 全屏 · `B` 音樂 · `M` 音效 |

---

## 🚀 本機運行 Local Run

因為遊戲係純靜態單檔 HTML5，直接雙擊 [index.html](index.html) 或啟動任意靜態伺服器即可開玩：

```bash
git clone https://github.com/nmxmak/lode-runner-hd.git
cd lode-runner-hd
python3 -m http.server 8080
# 打開 http://localhost:8080
```

> **提示**：如想喺 GitHub 倉庫設定顯示本封面圖，可前往 **Settings → General → Social preview → Edit** 上載根目錄嘅 [social-preview.png](social-preview.png)（已裁切為標準 `1280×640` PNG）。

---

## 📄 License

MIT License — see [LICENSE](LICENSE).
