# APT 火鍋店預約訂餐系統 (Hot Pot Reservation System) 🍲

> ⚠️ **Note:** This repository is a **system design showcase**. Source code is archived.
> (說明：本專案為資料庫管理實務作品展示，包含完整系統分析文件與 Demo 影片。)

### 🎥 專案演示 (System Demo)

**技術核心：** `PHP` `MySQL` `HTML/CSS/JS` `System Analysis`

點擊下方圖片觀看系統操作流程 (Login -> Reservation -> Ordering)：

[![Project Demo](https://img.youtube.com/vi/nmrHamwRPFI/0.jpg)](https://www.youtube.com/watch?v=nmrHamwRPFI)

---

### 📖 專案介紹 (Overview)
這是一個針對傳統火鍋店設計的數位化解決方案，旨在解決電話訂位繁瑣與現場點餐等待的問題。系統整合了**會員管理、線上訂位、即時點餐與購物車**功能。

* **主要功能：**
    * 📅 **線上訂位**：顧客可選擇日期、時段與人數（支援特殊需求備註）。
    * 🛒 **點餐購物車**：訂位後直接選餐，支援 CRUD (新增/修改/刪除) 操作。
    * 👤 **會員中心**：註冊登入、個人資料維護。
    * 🔐 **後台管理**：員工專屬入口，可檢視所有訂單與會員資料。

### 🛠️ 系統架構與技術 (Tech Stack)
* **Frontend:** `HTML5`, `CSS3`, `JavaScript` (響應式 UI 設計)
* **Backend:** `PHP` (伺服器端邏輯處理)
* **Database:** `MySQL` (關聯式資料庫設計)
* **Architecture:** Client-Server 架構，透過 Port 8080 進行服務部署。

### 📊 資料庫設計 (Database Design)
本系統包含 6 個主要實體表 (Tables)，並建立了完整的關聯 (ERD)：
* **Core Tables:** `Member` (會員), `Reservation` (訂位), `MenuItem` (菜單)
* **Transaction Tables:** `Cart` (購物車), `Detail` (訂單明細), `Category` (分類)

> *詳細的 ER Diagram 與 Schema 設計請參閱下方完整報告。*

### 👩‍💻 我的貢獻 (My Contribution)
作為核心開發成員，我主要負責系統的 **UI/UX 設計** 與 **資料庫整合**：
1.  **UI/UX Design:** 設計直觀的網頁介面（首頁、點餐頁、購物車流程）。
2.  **System Analysis:** 參與需求分析與系統架構規劃。
3.  **Database Integration:** 協助資料庫串接與後端邏輯整合。
4.  **Documentation:** 撰寫開發文件與使用手冊。

---

### 📚 完整文件下載 (Documentation)
詳細的系統分析、CRUD 邏輯說明與資料庫結構圖請參閱：

* **📄 [專案期末報告書 (完整版)](資料庫管理實務%20火鍋系統%20word.pdf)**
