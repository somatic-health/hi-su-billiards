# 授權與來源

## 隨發布包交付

| 項目 | 來源與使用方式 |
| --- | --- |
| 物理、球桌、球桿、球體、光影及布料／木紋 | 本案撰寫的 JavaScript 與 Canvas 程序材質，可從 src 重建 |
| 操作介面、線條圖示、計分、API、SQL 及測試 | 本案製作，無前端第三方套件或 CDN |
| 球碰球、碰庫、出桿及落袋聲 | Web Audio 即時合成，無第三方錄音 |
| 大廳照片 assets/club.webp | 本案使用 Codex 內建 image_gen 生成，已納入單檔；未使用外部圖庫或付費 AI API |
| 字體 | 呼叫裝置已有的系統字體，未散布字型檔 |
| 場域名稱、作者署名與樣式 | 依委託沿用系列作品品牌，數值依《表裡不一》正式版。未複製兩款遊戲的玩法、美術或音檔 |

首頁原始生成提示如下，交付圖檔位於 assets/club.webp。

> Premium billiard club editorial cover photograph, very wide landscape 2.5:1. At table level looking across luxurious emerald pool felt in a warmly lit old Taiwanese billiard club. Composition on right half: large polished glossy black regulation 8 ball foremost, ivory and golden yellow striped 9 ball behind, diffuse ruby ball further back, maple cue diagonal from back right, amber pendant light reflections on lacquer. Left 45% is quiet unoccupied dark green felt and shadow, reserved for separate title overlay. Gold light edge, subtle felt fibres, shallow depth of field, confident cinematic realistic product photography, no people, no text, no logos or interface.

## 四個指定撞球專案

| 專案 | 授權查核與採用決定 |
| --- | --- |
| [henshmi/Classic-Pool-Game](https://github.com/henshmi/Classic-Pool-Game) | 根目錄 LICENSE.txt 為 MIT。參考 Canvas 遊戲迴圈、球碰撞與獨立力道概念。其鍵盤操作及對戰規則與本案不同，沒有移入程式或素材。 |
| [Mankolik/Pool](https://github.com/Mankolik/Pool) | 查閱時根目錄與 README 未見明確授權檔。參考行動優先單人 15 球、觸控與力道滑桿設計，沒有納入程式、圖示或材質。 |
| [heidouya/canvas-billiards](https://github.com/heidouya/canvas-billiards) | 查閱時未確認可再散布授權。參考 Canvas 球桌、袋口大小與庫邊缺口分開處理、輔助線及離線架構，沒有納入程式或圖片。 |
| [tailuge/billiards](https://github.com/tailuge/billiards) | GPL-3.0。研究其帶旋轉的球體／庫邊物理與 Three.js 場景架構。本案使用平面等質量碰撞、固定步進與滾動摩擦，未包含該專案或它的資產。 |

## 授權盤點（2026-12-06）

發布包的瀏覽器程式及排行榜服務皆無 npm 執行期依賴。前端使用瀏覽器 Canvas、Web Audio、Web Crypto 與 DOM，後端使用 Node.js 內建 HTTP、SQLite、Worker 與 fetch。Turso 透過 HTTP 存取，無隨附 SDK。

| 項目 | 來源與用途 | 再發布處理 |
| --- | --- | --- |
| Hí-sū 菱形標記、應用程式圖示 | assets/crest.svg 為本案繪製，192、512 像素圖由同檔渲染 | 沿用於遊戲、Windows 瀏覽器及應用程式清單 |
| 社群分享圖 | scripts/brand-art.mjs 以本案主視覺、品牌標記及作業系統已安裝字型排版 | 交付已渲染 JPG，無字型檔 |
| 品牌文案及場域頁尾 | 委託方提供命名理念，並授權沿用系列作品場域名稱、個人署名及頁尾樣式 | 保留指定署名，遊戲內以原生 HTML/CSS 呈現 |
| 音效與動畫 | src/sound.mjs、src/table.mjs。隨機噪音、振盪器、包絡、球體滾動及落袋動畫 | 無錄音、背景音樂或第三方動畫檔 |
| Playwright 與 playwright-core 1.62.1 | 測試工具與選用的品牌美術重建工具；已讀安裝版本的 LICENSE、NOTICE；Apache-2.0，Copyright (c) Microsoft Corporation，含源自 Puppeteer 的程式 | 兩個 ZIP 均未散布套件、瀏覽器或其原始碼；日後若併送套件，須隨附完整授權、適用 NOTICE 及第三方聲明。[原始專案](https://github.com/microsoft/playwright) |
| Node.js 24.22.3、Python、Pillow、Edge、WebKit | 本機宿主、打包及驗收工具 | 無隨附執行檔或函式庫。[Node.js 授權](https://github.com/nodejs/node/blob/main/LICENSE) |

現有首頁圖檔的 SHA-256 為 `820342dbe070ea03853d9028ea193e01ed5fa8d2fc8ceed3c0fd636f8f065d97`。本次沿用專案內的生成圖及提示紀錄。比對用第三方遊戲畫面未放入發布包或原始碼 ZIP。
