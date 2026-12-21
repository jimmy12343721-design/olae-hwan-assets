# Olae Lab ＆ HWÀN Studio 統一照片圖庫

這個公開圖庫集中放置三個網站目前使用的所有圖片，依網站與課程分資料夾整理：

- 主頁：https://olaehwantw.netlify.app/
- Olae 預約頁：https://olae.netlify.app/
- HWÀN 預約頁：https://hwan-tw.netlify.app/

## 使用方式

每張圖片都可以用下面這種公開網址直接顯示：

```
https://raw.githubusercontent.com/jimmy12343721-design/olae-hwan-assets/main/<資料夾>/<檔名>
```

每個課程資料夾裡，`cover.jpg` 是該課程的封面（課程介紹第一張），其餘作品圖依顯示順序編號 `02.jpg`、`03.jpg`…。

`manifest.json` 記錄每一張圖的舊網址、測試站 `images/...` 路徑、新路徑、公開網址、大小、尺寸與 sha256，以及完整的「舊引用 → 新網址」對照表（`mappings`）。

## 資料夾一覽

| 資料夾 | 對應內容 | 張數 | 大小 |
|---|---|---:|---:|
| `homepage/` | 主頁首圖 | 1 | 1014 KB |
| `olae/candle-afternoon-tea/` | 下午茶組合蠟燭｜蠟燭體驗系列 | 4 | 917 KB |
| `olae/candle-breakfast/` | 早餐組合蠟燭｜蠟燭體驗系列 | 3 | 698 KB |
| `olae/candle-cake/` | 4吋快樂蛋糕蠟燭｜蠟燭體驗系列 | 4 | 931 KB |
| `olae/candle-holder/` | 花瓣燭台｜蠟燭體驗系列 | 9 | 2.36 MB |
| `olae/crayon/` | 陶瓷蠟筆彩繪｜藝品體驗系列 | 4 | 767 KB |
| `olae/moru-doll/` | 絨毛娃娃 Moru Doll｜藝品體驗系列 | 5 | 1.29 MB |
| `olae/perfume/` | 淡香水調製 (30ml)｜調香體驗系列 | 8 | 1.76 MB |
| `hwan/crayon/` | 陶瓷蠟筆彩繪｜藝品體驗系列 | 4 | 767 KB |
| `hwan/diamond-mirror/` | 菱形鏡｜盒子/鏡子系列 | 2 | 255 KB |
| `hwan/flower-glass-plate/` | 花花玻璃盤｜盒子/鏡子系列 | 2 | 637 KB |
| `hwan/flower-mirror/` | 花花鏡｜盒子/鏡子系列 | 2 | 514 KB |
| `hwan/hanging-ornament/` | 玻璃小吊飾（各款式）｜吊飾系列 | 13 | 3.32 MB |
| `hwan/jewelry-box/` | 飾品盒｜盒子/鏡子系列 | 3 | 919 KB |
| `hwan/large-butterfly-a/` | 大蝴蝶 (A款) - 經典圓潤｜大蝴蝶系列 | 2 | 244 KB |
| `hwan/large-butterfly-b/` | 大蝴蝶 (B款) - 靈動展翅｜大蝴蝶系列 | 2 | 283 KB |
| `hwan/large-butterfly-c/` | 大蝴蝶 (C款) - 華麗對稱｜大蝴蝶系列 | 2 | 243 KB |
| `hwan/large-lamp-a/` | 大燈 A 款｜燈具系列 | 7 | 1.40 MB |
| `hwan/large-lamp-b/` | 大燈 B 款｜燈具系列 | 4 | 520 KB |
| `hwan/large-lamp-c/` | 大燈 C 款｜燈具系列 | 5 | 1.11 MB |
| `hwan/medium-butterfly-1/` | 中蝴蝶 ①｜中掛飾系列 | 2 | 546 KB |
| `hwan/medium-butterfly-2/` | 中蝴蝶 ②｜中掛飾系列 | 2 | 411 KB |
| `hwan/monstera/` | 龜背芋掛飾｜中掛飾系列 | 2 | 196 KB |
| `hwan/paper-crane/` | 紙鶴掛飾｜中掛飾系列 | 2 | 237 KB |
| `hwan/ribbon-mirror/` | 緞帶鏡手鏡｜盒子/鏡子系列 | 3 | 845 KB |
| `hwan/small-lamp-a/` | 小燈 A 款｜燈具系列 | 2 | 199 KB |
| `hwan/small-lamp-b/` | 小燈 B 款｜燈具系列 | 1 | 153 KB |
| `hwan/small-lamp-c/` | 小燈 C 款｜燈具系列 | 3 | 345 KB |
| `hwan/window-mirror/` | 小窗鏡子｜盒子/鏡子系列 | 3 | 531 KB |
| `shared/` | 三站共用網站圖示 favicon | 1 | 15 KB |
| **合計** | | **107** | **23.13 MB** |

## 各資料夾檔案

- `homepage/`（主頁首圖）：`home.svg`
- `olae/candle-afternoon-tea/`（下午茶組合蠟燭｜蠟燭體驗系列）：`02.jpg`、`03.jpg`、`04.jpg`、`cover.jpg`
- `olae/candle-breakfast/`（早餐組合蠟燭｜蠟燭體驗系列）：`02.jpg`、`03.jpg`、`cover.jpg`
- `olae/candle-cake/`（4吋快樂蛋糕蠟燭｜蠟燭體驗系列）：`02.jpg`、`03.jpg`、`04.jpg`、`cover.jpg`
- `olae/candle-holder/`（花瓣燭台｜蠟燭體驗系列）：`02.jpg`、`03.jpg`、`04.jpg`、`05.jpg`、`06.jpg`、`07.jpg`、`08.jpg`、`09.jpg`、`cover.jpg`
- `olae/crayon/`（陶瓷蠟筆彩繪｜藝品體驗系列）：`02.jpg`、`03.jpg`、`04.jpg`、`cover.jpg`
- `olae/moru-doll/`（絨毛娃娃 Moru Doll｜藝品體驗系列）：`02.jpg`、`03.jpg`、`04.jpg`、`05.jpg`、`cover.jpg`
- `olae/perfume/`（淡香水調製 (30ml)｜調香體驗系列）：`02.jpg`、`03.jpg`、`04.jpg`、`05.jpg`、`06.jpg`、`07.jpg`、`08.jpg`、`cover.jpg`
- `hwan/crayon/`（陶瓷蠟筆彩繪｜藝品體驗系列）：`02.jpg`、`03.jpg`、`04.jpg`、`cover.jpg`
- `hwan/diamond-mirror/`（菱形鏡｜盒子/鏡子系列）：`02.jpg`、`cover.jpg`
- `hwan/flower-glass-plate/`（花花玻璃盤｜盒子/鏡子系列）：`02.jpg`、`cover.jpg`
- `hwan/flower-mirror/`（花花鏡｜盒子/鏡子系列）：`02.jpg`、`cover.jpg`
- `hwan/hanging-ornament/`（玻璃小吊飾（各款式）｜吊飾系列）：`cover.jpg`、`gallery-02.jpg`、`gallery-03.jpg`、`gallery-04.jpg`、`gallery-05.jpg`、`style-03-cross.jpg`、`style-04-cactus.jpg`、`style-05-star.jpg`、`style-06-clover.jpg`、`style-07-icecream.jpg`、`style-08-tulip.jpg`、`style-09-heart-cherry.jpg`、`style-10-round-cherry.jpg`
- `hwan/jewelry-box/`（飾品盒｜盒子/鏡子系列）：`02.jpg`、`03.jpg`、`cover.jpg`
- `hwan/large-butterfly-a/`（大蝴蝶 (A款) - 經典圓潤｜大蝴蝶系列）：`02.jpg`、`cover.jpg`
- `hwan/large-butterfly-b/`（大蝴蝶 (B款) - 靈動展翅｜大蝴蝶系列）：`02.jpg`、`cover.jpg`
- `hwan/large-butterfly-c/`（大蝴蝶 (C款) - 華麗對稱｜大蝴蝶系列）：`02.jpg`、`cover.jpg`
- `hwan/large-lamp-a/`（大燈 A 款｜燈具系列）：`02.jpg`、`03.jpg`、`04.jpg`、`05.jpg`、`06.jpg`、`07.jpg`、`cover.jpg`
- `hwan/large-lamp-b/`（大燈 B 款｜燈具系列）：`02.jpg`、`03.jpg`、`04.jpg`、`cover.jpg`
- `hwan/large-lamp-c/`（大燈 C 款｜燈具系列）：`02.jpg`、`03.jpg`、`04.jpg`、`05.jpg`、`cover.jpg`
- `hwan/medium-butterfly-1/`（中蝴蝶 ①｜中掛飾系列）：`02.jpg`、`cover.jpg`
- `hwan/medium-butterfly-2/`（中蝴蝶 ②｜中掛飾系列）：`02.jpg`、`cover.jpg`
- `hwan/monstera/`（龜背芋掛飾｜中掛飾系列）：`02.jpg`、`cover.jpg`
- `hwan/paper-crane/`（紙鶴掛飾｜中掛飾系列）：`02.jpg`、`cover.jpg`
- `hwan/ribbon-mirror/`（緞帶鏡手鏡｜盒子/鏡子系列）：`02.jpg`、`03.jpg`、`cover.jpg`
- `hwan/small-lamp-a/`（小燈 A 款｜燈具系列）：`02.jpg`、`cover.jpg`
- `hwan/small-lamp-b/`（小燈 B 款｜燈具系列）：`cover.jpg`
- `hwan/small-lamp-c/`（小燈 C 款｜燈具系列）：`02.jpg`、`03.jpg`、`cover.jpg`
- `hwan/window-mirror/`（小窗鏡子｜盒子/鏡子系列）：`02.jpg`、`03.jpg`、`cover.jpg`
- `shared/`（三站共用網站圖示 favicon）：`favicon.ico`

## 說明

- Olae 與 HWÀN 的課程照片，直接採用測試站 `olae-site-test`、`hwan-site-test`（`v4-text` 分支）`images/` 裡已縮小到長邊 1600px 的網頁用版本，檔案內容完全相同，沒有再次壓縮。
- Olae 正式站原本放在網站裡的 7 張課程封面是損壞檔（無法開啟），這裡已換成正常、已壓縮的版本。
- `homepage/home.svg` 是主頁首圖「網頁.svg」的原始 SVG 檔，完全沒有修改。主頁沒有用到 `網頁.png`，所以沒有收錄。
- `shared/favicon.ico` 是三個網站共用的瀏覽器分頁圖示。
- Olae 與 HWÀN 的「陶瓷蠟筆彩繪」使用相同的 4 張照片；為了讓兩邊資料夾都完整，各放了一份。
- `hwan/hanging-ornament/`：`cover.jpg` 與 `gallery-02`～`gallery-05` 是「玻璃小吊飾」課程介紹的輪播圖；`style-03`～`style-10` 是預約頁各款式吊飾的圖片。
- HWÀN 正式站有 4 個圖片網址因為檔名大小寫不符而讀不到（緞帶鏡 `ribbon1.jpg`、`ribbon2.jpg`、花花鏡 `Flower Mirror1.jpg`、中蝴蝶② `medium-sized butterfly-2-01.JPG`）；測試站已改用正確的圖，這裡也收錄正確版本。
- 原本 `hwanstainedglass-sys` 帳號裡的照片完全沒有更動。
