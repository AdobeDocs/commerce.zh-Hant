---
title: 擴充概述
description: 瞭解如何在[!DNL Adobe Brand Visibility]中尋找Commerce機會、讀取其量度和建議狀態，以及比較產品目錄和產品詳細資料頁面擴充。
role: Admin, User
recommendations: noCatalog
source-git-commit: 512a368e915faf181ec6d40fecc43a8564d6cde3
workflow-type: tm+mt
source-wordcount: '275'
ht-degree: 0%
---
# 擴充概述

在您[連線商務目錄](../connect-to-abv/overview.md)後，[!DNL Adobe Brand Visibility]會提供兩個Commerce機會：

| 商機 | 作用 | 核准的變更移至何處 |
| --- | --- | --- |
| [產品目錄擴充](enrich-product-catalog.md) | 建議使用較清楚的產品名稱和說明，但文案內容較細、含糊或不一致。 | 您的目錄。 目的地依存於您的[目錄來源](../overview.md#supported-sources)。 |
| [產品詳細資料頁面擴充](enrich-product-detail-pages.md) | 識別AI代理無法在店面存取的產品詳細資訊。 | 透過[在Edge](https://experienceleague.adobe.com/zh-hant/docs/brand-visibility/using/resources/optimize-at-edge/overview)最佳化，提供給CDN邊緣的AI代理程式。 面向購物者的店面不變。 |

## 開啟Commerce商機 {#open-opportunities}

1. 在[!DNL Adobe Brand Visibility]的左側邊欄中，按一下&#x200B;**[!UICONTROL Opportunities]**。
1. 按一下&#x200B;**[!UICONTROL Commerce Opportunity]**。
1. Select **[!UICONTROL Product Catalog Enrichment]**&#x200B;或&#x200B;**[!UICONTROL Product Detail Page Enrichment]**。

![Commerce機會篩選和最佳化型別](../assets/abv-opportunities.png)

## 機會量度 {#metrics}

| 商機 | 列出內容 |
| --- | --- |
| 產品目錄擴充 | 評估擴充品質的URL |
| 產品詳細資料頁面擴充 | 具有目錄資料可見性差距的產品頁面 |

兩個檢視都包含&#x200B;**代理流量**，它會報告AI代理程式發起的造訪和互動。

## 建議狀態 {#suggestion-states}

兩個機會都會將建議整理到以下檢視中：

| 檢視 | 包含 |
| --- | --- |
| [!UICONTROL Current Suggestions] | 要檢閱的新專案或作用中專案。 |
| [!UICONTROL Fixed Suggestions] | 您部署或解析的專案。 產品目錄擴充會顯示&#x200B;**[!UICONTROL Applied]**&#x200B;狀態。 產品詳細資料頁面擴充會顯示&#x200B;**[!UICONTROL Optimized]**&#x200B;狀態和&#x200B;**[!UICONTROL View Live]**&#x200B;動作。 |
| [!UICONTROL Ignored Suggestions] | 您選擇不處理的專案。 |

當即時目錄值不再符合建議（例如在管理員中匯入或手動編輯後）時，已部署的目錄建議會標示為&#x200B;**[!UICONTROL Stale]**。 檢視[目錄覆寫與擷取](enrich-product-catalog.md#overrides-ingestion)。

<!-- TBD (SME): Confirm which view Stale suggestions appear in, and whether Stale also applies to PDP enrichment. -->

如需[!DNL Adobe Brand Visibility]介面中的檢閱、部署和復原步驟，請參閱[[!DNL Adobe Brand Visibility] 機會檔案](https://experienceleague.adobe.com/zh-hant/docs/brand-visibility/using/dashboards/opportunities/enrich-product-catalog)。
