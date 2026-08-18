# Changelog（daily 彙整，新在上）


---

# 2026-08-17 — usage 水位 limiter（#33，spectra change `utilization-threshold-admission-latch`）

> `/spectra-apply` 全流程（discuss → propose → apply）。TDD + audit + 序列執行（`[P]` 任務因寫同一檔案的重疊區域退回序列）。

## 行為變更

新增 **utilization-threshold admission latch**：帳號級 unified **5 小時窗** utilization 達方案別門檻時，proxy 建立閂鎖並持住所有 API 流量；pacing-guard 讀閂鎖、擋下工具呼叫並印出原因。

| 面向 | 內容 |
|------|------|
| 觸發訊號 | `rl_unified_5h_utilization` ≥ 門檻。**只看 5h**——7 天窗不觸發（門檻解析管道已建，未接判斷） |
| 門檻 | `claudeMaxTier` 自動偵測：`5x` → 0.90、`20x` → 0.95。偵測不到取**較低**的 0.90（早停可逆、漏停不可逆） |
| 動作 | 閂鎖期間每個 admission 持滿 `LIMITER_HOLD_CAP` 後**照常轉發**（刻意不回錯誤——實測 client 撞牆後會以約 49.7 筆/分鐘持續重試，回錯誤會複製出同一場風暴） |
| 解除 | **只能人工刪除閂鎖檔**。水位回落不解除、daemon 重啟不解除 |
| 可見度 | proxy 在 HTTP 路徑上無法跟使用者說話 → hook 作為閂鎖**讀取端**負責顯示。門檻的真相仍只有 proxy 一份 |
| audit | 新欄位 `limiter_held_ms`，**不共用** `sched_held_ms`——否則「429 下降是哪個機制造成的」事後不可回答 |

## 部署需求

**需 daemon graceful restart 才生效**：`python3 proxy/proxy-launcher.py restart`（勿用 `stop --force` + `ensure`；daemon 是多 session 共用，見 #27 重啟紀律）。

opt-in 兩層：`ANTHROPIC_BASE_URL` 導流（既有）+ `RATE_LIMIT_PROXY_LIMITER=1`（新）。未設 = 行為與現況逐位元相同。

## 兩層回退路徑

| 層 | 動作 | 效果 | 需重啟？ |
|----|------|------|---------|
| 即時停用 | 建立 `<data_dir>/limiter-off` | limiter 完全不作用（閂鎖檔留在原地不被清除） | 否，每 admission 一次 stat |
| 完全回退 | 移除 `RATE_LIMIT_PROXY_LIMITER` 環境變數並 restart daemon | 回到本次變更前的行為 | 是 |

> ⚠️ `limiter-off`（停用功能）與 `limiter-tripped`（閂鎖本身）**語意相反**，刪錯會得到相反結果。

## 順帶修正

- `_update_unified_snapshot()` 的窄投影補上 `utilization` 欄位。原本只帶 `{status, reset, observed_at}`，limiter 讀原始 header 欄位名會恆得 `None` → **靜默不觸發**；由整合測試抓到（單元測試因自行捏造快照形狀而結構上抓不到）。
- `openspec/specs/rate-limit-proxy/spec.md` 的 Purpose 移除「active request scheduling 不在本 capability 範圍」——該句已被 #7 的 admission hold 推翻。
- 既有 `Rejected-aware admission hold` requirement **保留不刪**，加註 2026-08-17 的實證證偽（1,194 次機會中最小 reset 距離 3.9 分鐘 > 240s 上限，從未觸發過）。六個原 scenario 逐字保留。

## 驗收 baseline（供日後對照）

2026-07-16 起 31 天：429 共 **8,489 筆** / **395 個叢集** / 最大叢集 **1,032 筆 · 20.8 分鐘**。
成功 = limiter 上線後同長度窗口內最大叢集規模顯著下降。

## 測試

`test_rate_limit_proxy.py` **56 → 90**（+34）、`test_pacing_guard.py` **127 → 134**（+7），全綠。

新增測試分佈：tier 偵測失敗路徑 8、門檻解析 6（含 spec Example 表逐列）、閂鎖邊界與語意 12、閂鎖檔契約與雙旗標分離 6、audit 欄位可分別統計 2、hook 讀取端行為 7。

---

# 2026-07-12 — batch-2：rotation 落地（#17，v1.18.0/1.18.1）+ #28 gitignore + #7 前提翻新

> `/idd-all` batch-2（user 核定範圍 #28 → #17 → #7；#29/#23 gated 排除）。direct-commit + attended。

## #28 — gitignore IDD working dir（verified）

`.claude/.idd/tree-lock` 窄項 → `.claude/.idd/` 全目錄 + `.wiki-last-sync`（commit `064e2e6`）。focused inline verify（proportional 先例）。

## #17 — rate-state.jsonl / proxy.log rotation（verified，v1.18.0 → 1.18.1）

**逐檔裁決**（原「量不大→won't-fix」被 production 推翻：rate-state 48MB/9 天、proxy.log 119MB）：

| 檔案 | 裁決 |
|------|------|
| `rate-state.jsonl` | **rotate + archive 全保留**（校準語料）——`write_state_record` flock 臨界區內 size > `RATE_LIMIT_PROXY_ROTATE_MB`（float MiB，預設 64）→ rename `rate-state-<ts>.jsonl` |
| `proxy.log` | **spawn 時輪替**（launcher ensure，`_LOG_ROTATE_MB` 預設 32、只留一代 `.1`）|
| `launches` / `trips-raw` | **明文 won't-fix**（KB 級 + 跨行程輪替風險 > 收益）|

- **v1.18.0**（`21dbdde`+`399e54e`）：TDD +8 tests、219 綠；live 部署——proxy.log 119MB 實際輪替成 `.1`、production-shape replay 守恆 PASS（49.1 MiB 複本完整歸檔）。誠實更正 ×2：plan「立即歸檔」算術錯誤（49.1 MiB < 64 MiB，自然輪替 ~1 天後）；MB/MiB 單位混淆（replay 自己踩到）→ docs `d544a48`。
- **verify 6-AI（5×sonnet + Codex xhigh）FAIL → 全修（v1.18.1，`3ceb28d`）**：
  - **F1 HIGH（R2+Codex 各自實測重現）**：cap resolver 只查 `v` 不查**乘積**——`1e308` 有限巨值溢位 → daemon 每筆 record 靜默丟失 / launcher ensure 崩（dead-port）。修：`1 <= b < inf` 否則回預設。
  - **F2 HIGH（R1+Codex 同交錯推導）**：fcntl=None（Windows）rotation TOCTOU 覆蓋 archive——RED 實測 8×25 threads **丟 29 筆**。修：`_STATE_WRITE_MUTEX` in-process baseline；「零遺失」範圍限定明文化（POSIX 全保證 / Windows 限 port-singleton）。
  - F3/F7 + F5/F6/F8/F9/F10 docs 誠實化（debug 檔無鎖無界、校準全歷史 = live+archives concat、drain 窗 fd 註解、MiB 殘漏、issue body 縮窄回寫）。+3 tests 改 2，**222 綠**。
  - 聚焦 DA re-verify PASS（revert-check：拿掉 mutex 5/5 RED；安裝版 byte-identical；daemon PID 98748 跑新 code）。
- 部署：兩次 graceful restart（PID 14557 → 14028 → 98748），#27 紀律全程遵守（pre-check 活動、two-phase drain）。

## #7 — Phase 2 predictive 排程（re-diagnosis，停在 diagnosed）

舊診斷（07-02「零部署 blocker」）superseded：#8 部署 + 9 天觀測 + #12/#13/#25/#26 訊號鏈補齊。**gating precondition 實測 PASS**（tail 52/53 帶完整 unified、record 零延遲、reset epoch 可算精確 delay）——**帶範疇轉折**：Max 只有帳號級 5h/7d 訊號、無桶級 remaining → 排程單位重框為 ① 帳號級 quota-wall delay ② 同桶並發序列化（無需訊號、唯一碰得到 burst 牆的手段）③ reactive 429 backoff。**Complexity=Spectra**（干預性質躍遷 + 死鎖/公平性審議），user 核定停在 diagnosed、Spectra discuss 另場跑。

## 安裝版

1.17.0 → **1.18.1**；live daemon v1.18.1（PID 98748）。rate-state 首次自然歸檔預計 ~1 天內（49.9 MiB / 64 MiB cap）。

## #7 Phase 2 v1 — rejected-aware admission hold（spectra apply，v1.19.0）

`/spectra-discuss` → `/spectra-propose`（change `rejected-aware-admission-hold`，proposal/design/spec/tasks、analyzer 0 findings）→ `/spectra-apply` **15/15 tasks**：

- **v1 定案**：rejected/429-aware 有界 hold（`5h_status=rejected` ∧ reset ≤ `SCHED_HOLD_CAP` 90s → hold 到 reset+0.5s）；**utilization 軟 delay 定案砍除**；序列化留 v2。
- **實作**：`schedule_admission()` gate（`_handle()` urlopen 前）+ in-memory `_LAST_UNIFIED` 快照（零檔案 I/O）+ 安全三件套（預設關 / `sched-off` 旗標即時逃生 / fail-open 鐵律）+ `sched_held_ms` audit field（三寫入路徑明確 0）。
- **TDD**：+8 tests（`AdmissionHoldTest`），RED 6F+1E → GREEN，全套件 **230 綠**。artifact 修訂一則：`1e308` 歸箝制（240）不歸壞值——hold cap 無乘法溢位類風險，`min(v,240)` 是結構性保護。
- **部署**：v1.19.0 released + graceful restart（PID 98748 → **14072**）；排程預設關 = 行為零改變（live smoke：新 record 帶 `sched_held_ms: 0`）。
- **Live gating（#7 close 前最後一塊）**：挑高水位時段以 `RATE_LIMIT_PROXY_SCHEDULE=1` 開啟；成功判準 = `sched_held_ms > 0` 且 `status == 200` 的 record（hold 把 429 換成 200 的直接證據）。

---

# 2026-07-11 — unified-* header 擷取（1.15.0）+ daemon graceful drain（1.16.0）

/idd-all batch（#12 + #27，direct-commit attended）。

## #12 — rate-limit header 擷取家族錯誤（v1.15.0）

- **Root cause 定案**：`_RATE_LIMIT_HEADER_MAP` 只認 API-platform 家族 6 個 header 名；Max/OAuth 回應用的是 `anthropic-ratelimit-unified-*` 訂閱配額家族 → production 0/1134 全 null。非 streaming 路徑缺口（兩個呼叫點都有接線）。
- **修復**：map 增補 unified-* 家族 15 entries → 平面 `rl_unified_*` 欄位（5h/7d/7d_oi × utilization/status/reset + representative-claim + 頂層 status/reset + overage 3 欄）。
- **verify 輪硬化（6-AI：5×sonnet + Codex）**：`_finite_float`（nan/inf→null）+ `_epoch_int`（容忍小數/科學記號 epoch）+ 429 分支回歸 pin + 部署驗證契約加寬（三類欄各查一）。
- 連鎖解鎖：#7 predictive 復活、#25 可疊官方 utilization 斜率。
- Commits: `09ca34f` / `c2c0fc3` / `9b14ec3` / `b85a514`。

## #27 — 共用 daemon 重啟殺死並發 in-flight streams（v1.16.0）

- **RCA 三層**：L1 重啟瞬殺（`daemon_threads=True`，main thread 退出 → handler threads 全死、record 蒸發）／L2 upstream 中途斷流（daemon 無關，證據 → #14）／L3 SIGTERM record 蒸發（drain 順帶解）。
- **修復**：proxy SIGTERM/SIGINT graceful drain（拒新連線 → 有界等 in-flight 走完 `RATE_LIMIT_PROXY_DRAIN_CAP`=120s → clean exit）；launcher `stop` 預設 graceful + SIGKILL fallback + `--force` + 新 `restart`；CLAUDE.md 重啟紀律（CRITICAL）。
- **TDD**：RED 精準複現事故（`IncompleteRead` + exit -15）；+7 subprocess 級測試。
- Commits: `4ae8df2` / `e1d0254`。

## 其他

- IDD config 加 `pr_policy: never`（`1dfa0b1`）；filed #28（gitignore `.claude/.idd/`）；#17 帶 production 成長數據重評（46.5MB/9 天）。
- 全套件 **195/195 綠**（proxy 38 / launcher 15 / pacing 115 / model_bucket 7 / trip 20）。
- 待辦（batch 末端）：graceful `restart` 部署 1.16.0 daemon + #12 三類欄 production 驗證；#27 verify 進行中。

## #25 — 官方 utilization leading indicator（v1.17.0，同日第二批）

- **重框**：立案前提被 #12/#26 翻新——兩種牆兩種訊號（quota 牆→官方水位主力；burst 牆→velocity **經負面校準砍除**：撞牆前速率 14/155 遠低於忙碌期 p95 677/640，quota 級 429 由水位直接回答）。
- **實作**：`rate_state_heat()` 雙層訊號——官方 unified 5h（**帳號級、任意桶最新**、非 `allowed` 直判熱、utilization ≥ `UTIL_WARN` 0.8）+ legacy per-bucket remaining；**null-blindness 修正**（Max 環境 heat-nudge 一直被「全 null=確認冷」壓制——429 fallback 復活）；rate-state 讀取全面 **1MB bounded tail-read**（#17 hook-cost 面順帶解）。
- **驗證**：R1 6-AI FAIL（HIGH 三方收斂：tail 涵蓋 ~606s 貼死 WINDOW + 帳號級訊號被桶過濾）→ 全修 → R2 聚焦 DA PASS（1MB sizing 真實資料雙驗 57.8/27.3 min；4 新測試 revert-check）。DA refute 兩攻擊留檔（0.80 門檻實給 ~19-20 min lead time）。
- 全套件 **211/211**；production live smoke（真資料水位 45% 讀取）通過。
- Commits: `600b8b0`/`0860519`/`8890056`/`4c54c37`/`f34d62b`。待 `/idd-close #25`。
