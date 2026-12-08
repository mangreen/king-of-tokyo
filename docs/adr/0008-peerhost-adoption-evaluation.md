# ADR-0008：採用 peerhost 的評估（2026-12-09）

- 狀態：**評估紀錄（只讀程式比對，沒有改動 king-of-tokyo 的程式，也沒有實測 peerhost）。**
- 相關：[ADR-0007](0007-p2p-host-authoritative.md)；peerhost 的 [採用指南](https://github.com/mangreen/peerhost/blob/main/docs/adopting.md)、[ADR-0003 中繼託管與授權](https://github.com/mangreen/peerhost/blob/main/docs/adr/0003-relay-hosting-and-authorization.md)
- 起因：survive-the-island 專案把房主權威連線核心抽成 `peerhost`，希望 king-of-tokyo「最少改動」採用。這份是採用前的差距評估。

## 1. 結論

**現在換成 peerhost 會讓功能倒退，所以暫不改程式。** king-of-tokyo 的連線層（M5–M10）比 peerhost 目前的連線層完整；要先讓 peerhost 補齊（survive-the-island 的 M4／M5），再換。

使用者決定（2026-12-09）：

- 採用試驗先寫這份評估，peerhost 補齊後再換。
- 最終方向：peerhost 的中繼部署後，**所有部署在 GitHub Pages 的遊戲都連向同一個中繼**（比較見 peerhost ADR-0003 的「共用一個、各遊戲獨立設定」）。所以換上之後，king-of-tokyo 的中繼協定要能被那個中繼服務，並用自己的遊戲代號與限額設定。

## 2. 功能對照（依程式與文件閱讀；「有」不代表在 peerhost 實測過）

| 項目                                                     | king-of-tokyo 現況                                   | peerhost 現況（M3）                 | 換上前要補的                   |
| -------------------------------------------------------- | ---------------------------------------------------- | ----------------------------------- | ------------------------------ |
| WebSocket 中繼、房號登記、不透明轉發                     | 有（`/relay`，中繼協定 v3，`apps/server/src/relay`） | 有（`apps/relay`，另一套事件名稱）  | 協定對照；中繼要能同時服務兩種 |
| 握手、工作階段憑證、重連接回座位                         | 有（`Gateway`、token 由房主簽發）                    | 有（token、resume）                 | 語意對照                       |
| 限流、閒置踢除                                           | 有                                                   | 有（心跳、閒置、每 IP、流量預算）   | 無缺口                         |
| 玩家暱稱／名單                                           | 聊天與大廳自有                                       | 有（meta／roster）                  | 無缺口                         |
| **WebRTC 直連**（中繼→直連無縫切換、順序標記、ICE 逾時） | 有（M7，`direct/`、`rtcConnector.ts`）               | **沒有**（M4）                      | **要補**                       |
| **房主停泊**（直連後釋放中繼連線）                       | 有（M7）                                             | 沒有                                | **要補**                       |
| **後備接手、計畫性交接、房主金鑰、分裂腦防護**           | 有（M9）                                             | 沒有（M5）                          | **要補**                       |
| 複本同步（後備持有可重放的動作日誌）                     | 有（M8）                                             | 沒有                                | **要補**                       |
| 種子共同產生與局後稽核                                   | 有（M10）                                            | 沒有（遊戲層，不一定屬於 peerhost） | 先判斷屬連線層還是遊戲層       |
| 協定版本拒絕原因                                         | 有                                                   | 有                                  | 對照                           |
| 遊戲層（Room、大廳、卡牌、聊天、計時、電腦代打）         | 自有                                                 | 不規定                              | 不動                           |

## 3. 可行的路（不在此決定）

1. **peerhost 補齊後再換**（使用者已選）：survive-the-island 的 M4／M5 以本 repo 的 `packages/room/src/direct`、`failover`、`relay/hostBridge.ts` 為參考做 WebRTC 與換房主；補齊並通過兩邊的測試後，king-of-tokyo 再換 import。
2. 小範圍先換 peerhost 已有且沒缺口的部分（暱稱、限流）：改動小、價值有限，且不減少維護兩套中繼的負擔。
3. 反向：以 king-of-tokyo 的連線層為基礎搬進 peerhost：工程最大，要重排 M4／M5。

## 4. 風險

- 換上時最大的風險是**沒有測試覆蓋的行為退步**：本 repo 有確定性整合測試（記憶體中繼＋假時鐘）；換上前這些測試要先在 peerhost 的介面上通過。
- 協定與存檔相容性：房間複本、動作日誌格式若要改，屬不相容變更，要先經使用者同意。
- 目前沒有任何 king-of-tokyo 的程式被改動；Cloud Run 試玩版與目前的部署方式不受影響。
