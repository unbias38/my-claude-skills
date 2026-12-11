# 凍結紀錄

## v1.0 ｜ 2026-10-03 ｜ 已鎖定

鎖了什麼（都在 `scripts/grab_video.py` 頂部）：

- `EVIDENCE_LAYERS`：brief.md 四層標題字串「證據層 1：元資料」「證據層 2：」「證據層 3：畫面」「證據層 4：社群」。報告模板與使用者既有素材包都依賴這四個字串。
- `NO_SPEECH_LINE`：無口說時寫進 transcript 與 brief 的標記句。下游靠它判斷「這支沒旁白」。
- `LANG_PREF` 與 `pick_subtitle` 的優先順序：人工字幕（中英日偏好）＞ 影片語言 -orig ＞ en-orig ＞ 其他 -orig ＞ 其他。改了會讓 YouTube 選到機翻字幕。
- `SUB_LANGS`：只抓中英日。改成萬用字元會被 YouTube 429。

定版依據：四支實跑素材包（work/facebook_4246300608944671、youtube_4fBjEnkgrTA、bilibili_BV1b9ad6xEnD、bilibili_BV1kSaR6gEwg）皆通過。

回歸守門：`tests/test_grab.py` 把以上四項寫成斷言。

要調整 → 另開新版本，不動本版。

## v1.1 ｜ 2026-10-03 ｜ 文件增補，凍結項未動

改了什麼（只動 SKILL.md 與 references/report-template.md）：

- 步驟 2 新增「畫面上捲動的長文字」讀法：對那幾秒 `fps=2` 密集抽幀，逐張拼全文，另存一檔，沒入鏡的行老實標記。
- 寫法提醒新增「逐字抄錄的英文原文用反引號包」，驗證器會跳過程式碼片段。
- 判讀規則表加兩列對應上述。

沒改什麼：`EVIDENCE_LAYERS`、`NO_SPEECH_LINE`、`LANG_PREF`、`SUB_LANGS`、`pick_subtitle` 全部原樣，`scripts/` 一個字元沒動。

定版依據：work/facebook_1569248914335063 實戰（AI 聲音分身 Reel，prompt 捲動 6 秒、英文 UI 文字被驗證器擋下）。

回歸守門：`tests/test_grab.py` 的凍結斷言不變，另加 SKILL.md 版號戳記斷言。

## v1.1.1 ｜ 2026-10-04 ｜ 文件更正，凍結項未動

改了什麼：v1.1 說「驗證器會跳過反引號內的內容」是錯的。讀過 `validate_punct.py` 後確認：它只濾 HTML 標籤，然後檢查每個半形標點的前後一字是否為中文或全形字元。反引號能過關只是因為它把原文和中文隔開。SKILL.md、report-template.md 的相關句子已改成正確描述，並補「中文標題夾半形問號」的處理方式。

定版依據：work/笑話2 的 YouTube 標題在「換妻」後面接半形問號被擋下，反引號包起來仍被擋。

沒改什麼：`scripts/` 一個字元沒動，凍結項原樣。

## v1.2 ｜ 2026-12-11 ｜ 修下載步驟，凍結項未動

改了什麼（只動 `scripts/grab_video.py` 的 `download()` 與它在 `main()` 的呼叫）：

- `download()` 多一個選用參數 `ffmpeg`。給的是絕對路徑時，呼叫 yt-dlp 會加 `--ffmpeg-location`。
- 成功與否改看 `video.mp4` 在不在。yt-dlp 回非 0 但影片在，印一行提醒後繼續；影片不在才停，並列出資料夾裡留下的檔案。

沒改什麼：`EVIDENCE_LAYERS`、`NO_SPEECH_LINE`、`LANG_PREF`、`SUB_LANGS`、`pick_subtitle` 全部原樣。

定版依據：2026-12-11 在另一台新裝的 Windows 電腦上，winget 剛裝好的 ffmpeg 不在行程的 PATH 裡，YouTube 影片下載成功但合併失敗，素材包沒有產生。

回歸守門：`tests/test_grab.py` 第 7 節五條斷言，另把版號戳記斷言改成含 v1.2。

## v1.2.1 ｜ 2026-12-11 ｜ 修轉錄步驟，凍結項未動

改了什麼（只動 `scripts/grab_video.py`）：

- 新增 `load_wav_16k_mono()`，把 ffmpeg 轉好的 `audio.wav` 讀成 float32 陣列。
- `transcribe()` 把陣列交給 faster-whisper；讀不成陣列時才照舊給檔案路徑。

沒改什麼：`EVIDENCE_LAYERS`、`NO_SPEECH_LINE`、`LANG_PREF`、`SUB_LANGS`、`pick_subtitle` 全部原樣；轉錄參數（beam_size、vad_filter、initial_prompt）也沒動。

定版依據：2026-12-11 同一台新裝環境拿到 PyAV 19，faster-whisper 1.2.1 開檔時報 `TypeError: open() got an unexpected keyword argument 'metadata_errors'`，逐字稿沒有產生。

回歸守門：`tests/test_grab.py` 第 8 節五條斷言。

## v1.2.2 ｜ 2026-12-11 ｜ 下載改分段，凍結項未動

改了什麼（只動 `scripts/grab_video.py` 的 `download()`，另在 SKILL.md 判讀規則表加一列）：

- 呼叫 yt-dlp 一律加 `--http-chunk-size 10M`。
- 下載失敗的提示分兩種：留下兩個以上分開的檔才說是合併失敗，否則說是平台拒絕下載。

沒改什麼：`EVIDENCE_LAYERS`、`NO_SPEECH_LINE`、`LANG_PREF`、`SUB_LANGS`、`pick_subtitle` 全部原樣。

定版依據：2026-12-11 一支 B 站影片（BV1WDyDzjEkd）不登入下載回 `HTTP Error 403: Forbidden`，換畫質與只抓音訊則回 567，兩台電腦、兩個 yt-dlp 版本都一樣；加上分段後同一支影片下載並合併成功。

回歸守門：`tests/test_grab.py` 第 7 節新增三條斷言。

