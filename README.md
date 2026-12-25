# 出血與栓塞風險臨床評估計算機 (Thrombosis & Bleeding Risk Calculator)

專為醫師、臨床藥師與醫療專業人員打造的響應式臨床風險評估與抗凝血決策輔助工具，支援電腦網頁版雙欄儀表板與手機版單屏一頁式操作。

🔗 **線上使用網址**：https://ad123654741-design.github.io/thrombosis-bleeding-calculator/

## 核心評估模組
- **出血風險（預設首頁）**：非心臟手術與處置之低 / 中 / 高出血風險建議表（整合 2022 ESC Table 9、2022 CHEST 與 2024 AHA/ACC 最新指引，高風險區補充膝關節置換與髖關節置換，附即時搜尋與圍術期停復藥總表）
- **心房顫動 (AFib)**：`CHA₂DS₂-VASc`（同步顯示 2024 ESC `CHA₂DS₂-VA`）＋ `DOAC Score (2023 Circulation)` / `HAS-BLED` 三方智慧連動
- **住院內科 (Medical)**：`Padua Prediction Score` × `IMPROVE Bleeding Score` 2×2 臨床預防決策矩陣
- **外科手術 (Surgical)**：`Caprini VTE Risk Assessment Model` 分級勾選與即時中文搜尋
- **急性血栓 (Acute VTE)**：`Wells' DVT` / `Wells' PE` ＋ 內建 **PERC Rule 8 項排除** 與 **年齡校正 D-dimer 閾值**

## 進階臨床輔助功能
- **Cockcroft-Gault CrCl & DOAC 腎功能劑量速查**：輸入性別、年齡、體重、SCr，自動計算 CrCl/BMI、核對 Apixaban / Rivaroxaban / Edoxaban / Dabigatran 減量條件並一鍵套用至 AFib 量表
- **雙語病歷摘要複製**：支援「中文詳細」與「英文精簡 SOAP」格式一鍵複製貼上至 HIS / EMR
- **近期評估紀錄暫存 & 典型案例範本**：本機暫存最近 8 筆評估紀錄（不含個資），並內建教學範本與日間/值班暗色模式

> ⚠️ **臨床免責聲明**：本工具僅供醫療專業人員作為風險分層與臨床溝通參考，不可取代臨床醫師針對個別病人共病、腎肝功能動態變化、交互作用與出血禁忌之綜合專業判斷。
