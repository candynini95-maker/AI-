# 🛠️ 【AI 人工智慧導論｜期末專題】拍照即製造：基於 VLM 與 Vibe Coding 之無圖紙化零件重構系統

> **課程代碼**：1151-BA5077 AI 人工智慧導論 劉書銘老師
> **修課學生**：江宜臻（機械工程學系） 陳新澔（機械工程學系） 
> **競賽榮譽**：2026 TAIA AI 創意設計大賽「佳作」

## 1. 問題與目標 (Problem & Objectives)

在機械工程實務、設備維修與快速打樣現場中，經常面臨**「有實體舊零件，但遺失原始 2D/3D 工程圖檔」**的困境。傳統逆向工程（Reverse Engineering）必須仰賴昂貴的三次元量測儀（CMM）或 3D 掃描器，並由工程師耗費數小時手動在 CAD 軟體中重新繪製，嚴重拖慢維修與打樣時效。

**專題目標**：透過修習《AI 人工智慧導論》，將前沿的**視覺語言模型（VLM, Vision-Language Model）**與 **Vibe Coding（自然語言與視覺驅動程式生成）**導入機械製造流程。使用者只需拍下一張零件照片並選擇目標工藝（3D 列印或 CNC 加工），系統即可自動推導物理材質與公差、生成可編譯執行的 **OpenSCAD 參數化 3D 建模腳本**，並同步輸出 **CAM / 切片機建議參數**，實現「從拍照到製造」的自動化無圖紙重構。

---

## 2. AI 技術與使用方式 (AI Techniques & Methodology)

本系統採用多階段鏈式思考（Chain-of-Thought, CoT）提示工程與程式碼自動語法校驗機制，串聯「視覺語意理解 $\rightarrow$ 工程物理推導 $\rightarrow$ 參數化 CAD 生成」完整管線：

```text
[現場零件照片 + 工藝目標] 
        │
        ▼
[STEP 1：Claude VLM 視覺語意解析] ──▶ 辨識幾何輪廓（齒輪/支架/螺帽/墊片）、孔位與反光材質特徵
        │
        ▼
[STEP 2：CoT 工程物理與公差推導] ──▶ 針對 FDM 3D列印 或 CNC 銑削計算熱縮/配合公差補償（如 +0.15mm）
        │
        ▼
[STEP 3：結構化 JSON 參數輸出]  ──▶ 自動配置噴嘴/床溫、填滿率（Infill）或主軸轉速（RPM）與進給率
        │
        ▼
[STEP 4：Vibe Coding 生成 OpenSCAD] ──▶ 內建語法自動修復（括號閉合校驗），一鍵匯出 .scad 轉 STL 切片

```

> **官方審閱通知摘要（2026 AI 創意設計大賽）**
> * **主辦單位**：AI Award｜2026 AI 創意設計大賽（TAIA 官網：https://www.aiatw.org ）
> * **審查結果**：確定獲得本屆「佳作」以上成績，獲邀完善作品資料爭取更高名次
> * **評審主席**：謝宗震 博士
> * **通知日期**：2026 年 10 月 22 日
## 🌐 線上系統體驗網址
👉 點擊立即體驗：**[拍照即製造：無圖紙化零件重構系統](https://candynini95-maker.github.io/AI-/)**

🔗 系統直接網址：https://candynini95-maker.github.io/AI-/
---

## 🏆 競賽獲獎與晉級證明 (Competition Award & Recognition)
本專題作品經 TAIA 台灣人工智慧協會評審團初審，確定獲得 **「佳作」以上成績** 並獲邀進入決賽補件階段。
<img width="1080" height="768" alt="Screenshot_2026-12-08-16-19-01-789_com google android apps nbu files-edit" src="https://github.com/user-attachments/assets/fe3fe72e-cd2d-4078-8440-89d8289b68c6" />

## 🎬 系統實戰 Demo 影片

點擊下方圖片觀看測試影片：

[[系統實戰 Demo 影片](https://img.youtube.com/vi/<img width="950" height="549" alt="image" src="https://github.com/user-attachments/assets/2b617354-6d2d-4e9a-b920-26c0fa566dc0" />
)](https://youtu.be/48eIo6Thlac?si=0xNvjUJ_wcmDfQM2)

## 分工與具體貢獻
>江宜臻 Github 與程式碼生成、網頁設計
>；陳新澔 主題發想與團隊報告
