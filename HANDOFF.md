# HANDOFF — 雙 AI 接力交班檯

> **每次工作前**先讀本檔最上面的「目前狀態」。**每次工作結束前**更新「目前狀態」與「下一步」。
> 寫的時候假設下一個接手者是陌生人。

---

## 目前狀態（最新）
- **更新時間**：2026-11-16
- **最後操作者**：Claude Code（Opus 5.5）
- **進行中的影片**：`20261115向日農場`（班遊紀錄片，非頻道教學片，**不走**標題／封面／SEO 流程）
  - 狀態：素材初選完成，待剪輯。企劃（八段、限 4 分鐘內）在使用者的 claude.ai 文件，不在 repo
  - 素材：`raw/20261115向日農場/`，依段落分 `00_`～`08_` 九個資料夾，共 212 個檔案（約 742 MB，不進 git）；`選片清單.csv` 有每個檔案的說明，各資料夾 `_總覽.jpg` 是縮圖總覽
  - **肖像規範**：清單「含更生夥伴正臉」欄標「是」的 10 個檔案，使用者決定先保留，但未取得同意前不可露臉使用；導覽員露臉的照片已全部剔除。第四幕（生命故事）只能用同學聆聽照（`04_` 資料夾），不可放分享者
  - LINE 相簿照片沒有 EXIF 拍攝時間，分段是依畫面判斷；`IMG_*` 是 iPhone 原檔，檔案時間即拍攝時間
- **專案背景**：從 `mathruffian-dot/2026-YouTube` fork 成 `BrianYang2020/2026-YouTube`
  - 專案位置：`C:\Claud Code\Projects\YT Automate`（本機，不在任何雲端同步資料夾內）
  - 環境已備妥並驗證：Python 3.12.10、ffmpeg 9.0.2、auto-editor 29.3.1、groq、openai 套件
  - API key 已放在家目錄並實測連線成功：`~/.groq_api_key`（Whisper 可用）、`~/.openai.env`（gpt-image-2 可見；首次生圖若跳 403 需到 OpenAI 做 Individual 驗證）
  - 原作者的完整交班紀錄已移到 `docs/reference/upstream-handoff-mathruffian.md`，內含大量實戰經驗（smart-cut 參數、VFR 轉 CFR、字幕替換防「命中正確詞內部」等），**遇到問題可先查那份**
  - `output/` 內 52 個資料夾是原作者的交付成品，僅供參考
- **下一步**：
  1. ~~個人化人物照~~ ✅ 2026-10-10 完成：基準照 `assets/persona/人物形象照.png`（微笑），另有 `expressions/`／`poses/`／`scenes/`；照片不進 git，換電腦要從 `人物特徵.zip` 手動放回
  2. ~~個人化頻道風格~~ ✅ 2026-10-10 完成：`assets/style/cover-style.md` 重寫為「炭黑底 `#14161A`＋三系列強調色」（AI 自動化＝萊姆綠 `#C6FF3D`／AI × 金融＝金色 `#F5B700`／AI 辦公＝亮橘 `#FF8A3D`）；原作者的 `yt-pack-cover-convention.md`、`reference-thumbnails.png` 移到 `docs/reference/`。已實測兩輪（三系列各 2 張，`working/cover-test/`，不進 git），v2 方向定案，修正點已寫進 `cover-style.md` 第六、八節；OpenAI 帳號可正常生圖（無 403）
  3. 個人化字幕詞彙表：`skills/audio-to-srt/references/vocabulary.md`、`scripts/apply_vocab.py`
  4. 丟第一支影片到 `raw/<影片代號>/原始.mp4` 試跑完整流程
