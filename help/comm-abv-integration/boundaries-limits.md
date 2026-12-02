---
title: 限制和邊界
description: 瞭解[!DNL Adobe Brand Visibility]整合會為每個目錄來源自動執行哪些工作、您的團隊仍負責哪些工作，以及限制覆蓋範圍的原因。
role: Admin, User, Leader
recommendations: noCatalog
source-git-commit: 804a514d75227867c7f7b25fda62e8b67a35e732
workflow-type: tm+mt
source-wordcount: '233'
ht-degree: 1%
---
# 限制和邊界

使用此頁面來瞭解[!DNL Adobe Brand Visibility]整合會自動執行哪些工作，以及您的團隊在哪些方面仍然負責。

## Adobe的功能與功能不變 {#responsibilities}

| 目錄來源 | Adobe控制代碼 | 您的團隊處理 |
| --- | --- | --- |
| 雲端基礎結構或內部部署上的[!DNL Adobe Commerce]，或[!DNL Adobe Commerce as a Cloud Service] | 將核准的目錄擴充套用至產品欄位。 | 解決與其他擷取程式的衝突。 檢視[目錄覆寫與擷取](enrich-products/enrich-product-catalog.md#overrides-ingestion)。 |
| [!DNL Adobe Commerce Optimizer] | 將核准的目錄擴充儲存為圖層。 基礎目錄保持不變。 | 正在設定包含[!DNL Adobe Brand Visibility]圖層的目錄檢視。 |
| 協力廠商商務平台 | 在[!DNL Adobe Commerce Optimizer]中儲存核准的目錄擴充，並發出更新事件。 Adobe絕不會直接寫入您的平台。 | 正在將目錄擷取至[!DNL Adobe Commerce Optimizer]，並建置決定寫入內容、寫入時間及寫入哪些欄位的同步回整合。 |

對於每個來源，PDP擴充只會提供給CDN邊緣的AI代理程式，不會變更您的目錄、店面程式碼或商業後端。

## 抓取和機器人可讀性 {#crawling}

目錄和PDP深入解析假定LLM相關機器人可存取您關注的URL，且頁面結構化，因此自動化分析是可靠的。 這些因素可能會減少涵蓋範圍：

- 封鎖AI爬蟲的機器人規則
- 驗證或登入牆
- 地理封鎖
- 重度個人化

## 縮放 {#scale-limits}

大型目錄和高URL數可能會使抓取、分析和邊緣部署變得緊張。

<!-- TBD (SME): Add specific limits, such as maximum SKUs, URLs per store view, store views per brand, or ingestion rate limits. If none apply, remove this section. -->

## 相關主題 {#related-topics}

- [整合概述](overview.md)
- [先決條件](prerequisites.md)
- [擴充概述](enrich-products/overview.md)
