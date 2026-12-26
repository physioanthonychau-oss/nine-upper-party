# 9 UPPER 瞎掰王 · 香港派對連線版

參考 `hk-party-hub-builder` 單檔零後端架構製作的香港地道《9 UPPER 瞎掰王》網頁遊戲：支援 **多人手機即時連線（QR Code + MQTT-over-WSS）** 及 **單機輪傳模式（Pass-and-Play）**，單一 `index.html` 可直接部署至 GitHub Pages 免費長期遊玩。

## 主要功能

- **嚴格角色分流（Admin vs. Participant）**：
  - 直接開啟網址 → **主持人控制台／投影大螢幕**（`#adminShell`）
  - 掃描 QR Code（`#join=<6位房號>-<節點編號>`）→ **鎖定玩家手機終端**（`#participantShell` / `#authGate`），完全隔離主持權限與答案。
- **低延遲 MQTT-over-WSS 多人同步**：
  - 預設亞太區 EMQX 節點（`wss://broker.emqx.io:8084/mqtt`），並自動故障切換至 Port-443 備用節點（Eclipse / HiveMQ），兼容學校 Wi-Fi 及 5G。
  - 內建 iOS/Android 喚醒與斷網自動重連（`visibilitychange` + `online`）、操作暫存自動補送，以及 **12 小時同房原位一鍵重連**。
- **完整香港《9 UPPER》玩法**：
  - 每局自動輪換 **🤔 諗樣**、秘密派發 **😇 老實人**（唯一透過私密頻道 `to-player/<id>` 收到真相＋9 秒速記重點）及 **😈 9upper**（內建吹水靈感生成器）。
  - 手機端支援防偷窺遮罩、現場起哄彈幕，以及靈魂卡 **「✋ 收皮啦！」**（一撳爆出全屏港漫印章＋震屏＋音效即刻打斷發言）。
  - 支援 **收皮反殺王（+50）** 隱藏成就、主持人反作弊執法扣分條（`-100`）、雙同步計分及終極頒獎台。
- **參考 9upper-online 風格的 60 張原創全球不透明名詞題卡 ＋ 自訂題庫管理器**：
  - 不局限於香港，涵蓋 **心理與行為、經濟與社會、語言與文化、自然與醫學、歷史與法制、科技與設計** 6 大領域。
  - 每張題卡均設 **難度分級（1/3～3/3）**、**3 個聯想方向（1 真 2 假，開估前隨機洗牌不洩露真方向）**，以及可於開局切換的 **長版詳細／短版燒腦答案**。
  - 支援即時新增／刪除自訂題卡、本地自動儲存及 JSON 匯出／匯入。

## 如何遊玩與部署

1. **即時開玩**：直接用瀏覽器打開 `index.html`，或透過本機靜態伺服器（如 `python3 -m http.server 8080`）開啟。
2. **免費部署至 GitHub Pages**：
   - 將本資料夾推送至 GitHub Public Repository 的 `main` 分支。
   - 在 GitHub Repo 的 **Settings → Pages → Source** 選擇 `Deploy from a branch`（`main` / `/ (root)`）。
   - 部署完成後，大螢幕打開網頁網址，朋友用手機掃描畫面上的 QR Code 即可即時連線！
