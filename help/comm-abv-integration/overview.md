---
title: 將Commerce目錄與[!DNL Adobe Brand Visibility]整合
description: 瞭解將Adobe Commerce、Adobe Commerce Optimizer或協力廠商商務目錄連線至[!DNL Adobe Brand Visibility]如何協助AI助理尋找、瞭解及建議您的產品。
role: Admin, User, Leader, Developer
recommendations: noCatalog
source-git-commit: 804a514d75227867c7f7b25fda62e8b67a35e732
workflow-type: tm+mt
source-wordcount: '536'
ht-degree: 1%
---
# 將商務目錄與[!DNL Adobe Brand Visibility]整合

[!DNL Adobe Brand Visibility]是企業解決方案，可協助品牌監視、分析和最佳化其內容在大型語言模型(LLM)和AI助理的回答中的顯示方式。 隨著購物者越來越多地使用AI工具來研究和探索產品，[!DNL Adobe Brand Visibility]有助於確保您的品牌和目錄被準確引用並在上下文中出現。

連線商務目錄可讓[!DNL Adobe Brand Visibility]從廣泛的內容深入分析移至&#x200B;**目錄感知**&#x200B;建議。 您可以：

- **識別目錄資料（例如標題、說明和結構化屬性）中的**&#x200B;間隔和不一致，這些會影響LLM對您產品的解讀。
- **檢閱**&#x200B;支援內容的建議改進，包括理由和前後比較。
- 將&#x200B;**部署**&#x200B;核准的最佳化設定至您的目錄和店面，並在需要時回覆。

您的目錄仍會是真實來源。 建議上線前，請先檢閱並核准。

>[!NOTE]
>
>本指南涵蓋整合的Commerce方面。 如需[!DNL Adobe Brand Visibility]的一般資訊，請參閱[[!DNL Adobe Brand Visibility] 檔案](https://experienceleague.adobe.com/zh-hant/docs/brand-visibility/using/home)。

## 本指南的適用對象 {#who-this-is-for}

- **數位行銷人員和銷售人員**，他們想要讓AI產生的回答中的產品資料準確一致，並需要控制方式以大規模改善目錄複製。
- **Commerce管理員**，擁有目錄完整性、管理流程，以及提供產品屬性的整合(API、CSV、PIM)。
- **開發人員**，他們建立了協力廠商商務平台所需的內嵌與同步回整合。

## 擴充型別 {#enrichment-types}

整合提供兩種最佳化型別。 如需詳細資訊，請參閱[擴充概述](enrich-products/overview.md)。

| | 產品目錄擴充 | 產品詳細資料頁面(PDP)擴充 |
| --- | --- | --- |
| 哪些變更 | 產品名稱和說明 | 具有結構化產品資料的產品頁面的AI面臨版本 |
| 誰看到它 | 每個使用您目錄之頻道上的所有人 | 僅限AI代理程式。 購物者看不到您的頁面有任何變更。 |
| 傳遞方式 | 寫入您的目錄（請參閱下表） | 在Edge[&#128279;](https://experienceleague.adobe.com/zh-hant/docs/brand-visibility/using/resources/optimize-at-edge/overview)在內容傳遞網路(CDN)邊緣最佳化 |

## 支援的目錄來源 {#supported-sources}

**目錄**&#x200B;擴充如何到達您的目錄取決於您的目錄管理位置。 PDP擴充對每個來源的運作方式都相同。

| 目錄來源 | 已核准目錄擴充的去向 | 連線指南 |
| --- | --- | --- |
| 雲端基礎結構或內部部署上的[!DNL Adobe Commerce]，或[!DNL Adobe Commerce as a Cloud Service] | 套用至[!DNL Adobe Commerce]目錄中的產品欄位。 管理員使用者可以覆寫擴充的值。 | [連線 [!DNL Adobe Commerce] 目錄](connect-to-abv/cloud-on-prem.md) |
| [!DNL Adobe Commerce Optimizer] （包括Headless） | 以名為[!DNL Adobe Brand Visibility]的目錄圖層儲存在[!DNL Adobe Commerce Optimizer]中。 基礎目錄保持不變。 | [連線 [!DNL Adobe Commerce Optimizer] 目錄](connect-to-abv/optimizer.md) |
| 第三方商務平台，例如[!DNL Salesforce B2C Commerce]或[!DNL SAP Commerce] | 以圖層形式儲存在[!DNL Adobe Commerce Optimizer]中。 您的同步回覆整合會擷取值，並將它們寫入您的平台。 | [協力廠商整合的運作方式](connect-to-abv/third-party/overview.md) |

## 資料如何流動 {#data-flow}

![整合總覽](./assets/abv-integration-overview.png)

| 方向 | 移動內容 |
| --- | --- |
| **外部目錄至[!DNL Adobe Brand Visibility]** | 您連線的目錄提供產品和URL資料，[!DNL Adobe Brand Visibility]會使用這些資料來產生商機和建議。 |
| **[!DNL Adobe Brand Visibility]至目錄和店面** | 已核准的目錄擴充是按照[支援的目錄來源](#supported-sources)中的說明寫入。 核准的PDP擴充功能會透過Edge中的最佳化，傳遞至店面的AI代理。 |

## 開始使用 {#get-started}

1. 檢閱[必要條件](prerequisites.md)。
1. [選擇連線路徑](connect-to-abv/overview.md)並連線您的目錄。
1. [檢閱並部署擴充機會](enrich-products/overview.md)。

## 相關主題 {#related-topics}

- [限制和邊界](boundaries-limits.md)
- [發行說明](release-notes.md)
