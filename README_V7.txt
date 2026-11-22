JF VAG Camping – ID. Tiguan 手機版修正 V7 (2026-11-22)

本次修正：
1. 只針對 ID. Tiguan 縮小手機 YOUR ESCAPE 標題，並往上調整，避免壓住車頭與擋風玻璃。
2. 手機 ID. Tiguan 背景展示高度改為 clamp(350px,46svh,420px)，減少車下方大片空草地；車輛仍留在上方展示區。
3. 適度改變 mobile object-position，保留車身並避開控制卡片。
4. 所有四車型手機首頁改用正常文件捲動並增加底部留白；短螢幕（720px 以下）縮短背景展示高度、緊湊排列控制卡片，避免高壓電池及12V電瓶卡片被固定底部導覽列蓋住。
5. 更換 ID. Tiguan 山湖（lake）手機夜景圖：星空、滿月、雪山、湖畔帳篷與白色 ID. Tiguan；修正原本誤用燈塔夜景。
6. 森林手機夜景顯示更多天空以露出月亮；不改森林原始圖片。
7. ID. Tiguan 圖片 URL 快取版本更新為 mobile7，降低舊照片殘留。

其他三款車型的圖片完全未修改；桌機介面 CSS 未改。

檔案為相對 repo 根目錄的更新包：index.html、scenes、forest、lighthouse、mobile_night。
GitHub Repository jjff2/JF-ID-Buzz-Camping-Mode，請解壓後，將檔案與原資料夾路徑上傳到 main，勿直接上傳 ZIP。

測試與限制：已在 Chromium 360×640、393×852、430×932 及 1280×800 本地環境檢查日夜路徑與版面，四車型在 360×640 啟動露營後電池卡片均位於導覽列上方；圖片尺寸與路徑檢查通過。無法直接在使用者 iPhone Safari 環境驗證；若 Safari 的動態網址列導致局部差異，可依實際截圖微調。
