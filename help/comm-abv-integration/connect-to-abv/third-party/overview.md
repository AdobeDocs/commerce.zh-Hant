---
title: 協力廠商Commerce整合的運作方式
description: 瞭解協力廠商商務目錄如何透過[!DNL Adobe Commerce Optimizer]從內嵌到同步處理回連線至[!DNL Adobe Brand Visibility]。
role: Admin, User, Developer
recommendations: noCatalog
source-git-commit: 0eda6a850438207767f280787a4295806f946405
workflow-type: tm+mt
source-wordcount: '969'
ht-degree: 1%
---
# 協力廠商商務整合的運作方式

在[!DNL Salesforce B2C Commerce]、[!DNL SAP Commerce]等平台或自行開發的平台上的商戶可以使用[!DNL Adobe Brand Visibility]而不需要重新平台。 您可以保留商務平台、店面和目錄系統，並將產品目錄傳送至[!DNL Adobe Commerce Optimizer]。 [!DNL Adobe Brand Visibility]使用該目錄來產生[PDP和目錄擴充](../../enrich-products/overview.md)，供您檢閱和核准。

>[!NOTE]
>
>此功能同時適用於[!DNL Adobe Commerce Optimizer]和Headless [!DNL Adobe Commerce Optimizer]。 本指南使用[!DNL Adobe Commerce Optimizer]來參照兩者。

## 資料如何流動 {#data-flow}

下圖顯示如何透過[!DNL Adobe Commerce Optimizer]將協力廠商商務目錄傳送至[!DNL Adobe Brand Visibility]。

![協力廠商整合概述](../../assets/abv-integration-overview.png)

| 方向 | 移動內容 |
| --- | --- |
| **外部目錄至[!DNL Adobe Brand Visibility]** | 您連線的目錄提供產品和URL資料，[!DNL Adobe Brand Visibility]會使用這些資料來產生商機和建議。 |
| **[!DNL Adobe Brand Visibility]至目錄和店面** | 已核准的目錄擴充是按照[支援的目錄來源](../../overview.md#supported-catalog-sources)中的說明寫入。 核准的PDP擴充功能會透過Edge中的最佳化，傳遞至店面的AI代理。 |

以下影片示範如何使用Adobe Brand Visibility Commerce Cloud店面將Salesforce與Adobe Commerce Optimizer整合。

>[!VIDEO](https://video.tv.adobe.com/v/3509192?captions=chi_hant)

## 優點 {#benefits}

- **沒有重新平台。** [!DNL Adobe Commerce Optimizer]可與您現有的平台、店面和目錄系統搭配使用。
- **兩個最佳化的一個摘要。** [!DNL Adobe Commerce Optimizer]的單一目錄摘要可支援PDP擴充和目錄擴充。
- **擴充一次，隨處使用。** 在您同步目錄擴充回溯後，它便可到達您的店面、行銷場所、廣告摘要和其他使用您目錄的管道。
- **沒有PDP擴充的店面變更。** 它只會提供給CDN Edge的AI代理程式，因此您不會變更店面程式碼或範本。
- **您繼續掌控。** 在建議上線之前，請先檢閱並核准，然後隨時回覆。 Adobe絕不會直接寫入您的commerce平台。

## 架構 {#architecture}

![協力廠商商務架構](../../assets/third-party-commerce-architecture.png){width="100%" zoomable="yes"}

1. **將您的目錄傳送至[!DNL Adobe Commerce Optimizer]。** 在[!DNL Adobe App Builder]中執行的整合會從您的平台讀取產品資料並將其傳送到[!DNL Adobe Commerce Optimizer]。
1. **在[!DNL Adobe Brand Visibility]中檢閱建議。** [!DNL Adobe Brand Visibility]會分析您的目錄和產品頁面，並產生PDP和目錄擴充建議。 您可以檢閱、編輯及核准這些專案。
1. **部署核准的最佳化。**
   - **PDP擴充(3a)：** [!DNL Adobe Brand Visibility]透過Edge最佳化將核准的PDP最佳化部署至您的CDN邊緣。 AI代理會收到擴充的頁面。 購物者會收到您的原始頁面。
   - **目錄擴充(3b)：** [!DNL Adobe Brand Visibility]會將核准的目錄最佳化作為圖層寫入[!DNL Adobe Commerce Optimizer]。 [!DNL Adobe Commerce Optimizer]中的基底目錄未變更。
1. **將最佳化的目錄拉回。** 當產品最佳化時，[!DNL Adobe Commerce Optimizer]會發出事件。 第二個App Builder整合功能會監聽事件、讀取最佳化產品，並將其寫入您的目錄真實來源。

### 哪些部分會變更，哪些部分會變更 {#what-changes}

| | PDP擴充 | 目錄擴充 |
| --- | --- | --- |
| 哪些變更 | 具有結構化產品資料的產品頁面的AI面臨版本 | 產品名稱和說明 |
| 變更的存留處 | 在CDN邊緣 | 在[!DNL Adobe Commerce Optimizer]中作為[!DNL Adobe Brand Visibility]圖層，然後在您將它同步回目錄後 |
| 誰看到它 | 僅限AI代理程式 | 每個使用您目錄之頻道上的所有人 |
| 目錄或商務後端的變更 | 無 | 僅限同步回傳整合所寫入的內容 |
| 開發人員工作 | 目錄擷取 | 目錄擷取和回同步整合 |
| 回覆 | 在[!DNL Adobe Brand Visibility]中回覆。 邊緣會停止提供最佳化功能。 | 在[!DNL Adobe Brand Visibility]中回覆。 [!DNL Adobe Commerce Optimizer]會移除圖層，而您的同步回覆整合會還原原始值。 |

## 重要概念 {#key-concepts}

| 詞語 | 定義 |
| --- | --- |
| 目錄真相來源 | 目前管理產品資料的系統，例如商務平台或產品資訊管理(PIM)系統。 |
| 基礎目錄 | 您傳送給[!DNL Adobe Commerce Optimizer]的未變更產品資料。 |
| 目錄來源 | [!DNL Adobe Commerce Optimizer]中地區設定的產品資料集，例如`en-US`。 每個目錄來源傳送每個產品一次。 |
| 目錄圖層 | 一組儲存在基礎目錄頂端的覆寫，不會變更它。 [!DNL Adobe Brand Visibility]將目錄擴充寫入名為[!DNL Adobe Brand Visibility]的圖層。 |
| 目錄檢視 | [!DNL Adobe Commerce Optimizer]目錄的配置檢視，定義傳回的目錄來源和圖層。 透過型錄檢視讀取產品會傳回包含合併層的基本型錄。 |

## Adobe技術 {#adobe-technologies}

| 技術 | 此解決方案中的角色 |
| --- | --- |
| [!DNL Adobe Brand Visibility] | 提供AI可見度深入分析。 產生、部署和回覆PDP和目錄最佳化。 |
| [!DNL Adobe Commerce Optimizer] | 軟體即服務(SaaS)目錄與銷售服務。 儲存您的基本目錄和[!DNL Adobe Brand Visibility]圖層，並提供[!UICONTROL Data Sync]頁面、目錄檢視和目錄事件。 |
| [!DNL Commerce Cloud Manager] | 提供您的[!DNL Adobe Commerce Optimizer]租使用者ID、地區和環境型別。 |
| [!DNL Adobe Commerce Optimizer]個資料擷取API和SDK | REST API和TypeScript/JavaScript以及Java SDK，用於傳送產品、屬性中繼資料、類別、價格手冊和價格。 |
| [!DNL Adobe Commerce Optimizer]銷售GraphQL API | 透過目錄檢視讀取最佳化產品。 |
| [!DNL Adobe Developer Console] | 為您的整合建立專案、認證、API服務和事件註冊。 |
| [!DNL Adobe App Builder]和[!DNL Adobe I/O Runtime] | 使用排程和應用程式狀態儲存來將擷取和同步回整合當做執行階段動作來託管。 |
| [!DNL Adobe I/O Events] | 將[!DNL Adobe Commerce Optimizer]個目錄事件傳遞至您的同步回執行階段動作。 |

## 先決條件 {#prerequisites}

除了[一般必要條件](../../prerequisites.md)之外，您還需要：

| 您需要的專案 | 原因 | 從何處取得 |
| --- | --- | --- |
| [!DNL Adobe Commerce Optimizer]租使用者（從沙箱開始） | 儲存您的目錄和最佳化的目錄。 | [!DNL Commerce Cloud Manager]. 請注意租使用者ID、區域（例如`na1`）和環境型別。 |
| 相同Adobe組織中的[!DNL Adobe Developer Console]專案，使用[!DNL Adobe App Builder]範本建立 | 託管您的內嵌和同步回應用程式。 | [!DNL Adobe Developer Console] |
| API服務： [!DNL Adobe Commerce Optimizer Ingestion]、[!DNL I/O Events]和[!DNL I/O Management API] | 讓您的應用程式傳送資料給[!DNL Adobe Commerce Optimizer]並訂閱其事件。 | [!DNL Adobe Developer Console] > [!UICONTROL Add service] |

## 實施生命週期 {#implementation-lifecycle}

![實作生命週期](../../assets/third-party-commerce-lifecycle.png){width="100%" zoomable="yes"}

| 步驟 | 您設定的專案 | 所有者 | 完成時間 |
| --- | --- | --- | --- |
| 開始之前： [準備您的目錄資料](prepare-catalog-data.md) | 您的平台和[!DNL Adobe Commerce Optimizer]之間的欄位對應 | 開發人員和銷售商 | 對應涵蓋核心、意圖和關係資料。 |
| [步驟1：擷取目錄](ingest-catalog.md) | 內嵌應用程式和目錄檢視 | 開發人員 | 產品會顯示在[!UICONTROL Data Sync]頁面上，並可透過目錄檢視讀取。 |
| [步驟2：將擴充的資料同步回](sync-back.md) | 將豐富的名稱和說明寫入平台的同步回傳應用程式 | 開發人員 | 應用程式已部署並訂閱到[!DNL Adobe Commerce Optimizer]個目錄事件。 |
| [步驟3：連線 [!DNL Adobe Commerce Optimizer]](../optimizer.md) | [!DNL Adobe Brand Visibility]與您的租使用者之間的連線 | [!DNL Adobe Brand Visibility]管理員 | [!DNL Adobe Brand Visibility]將連線顯示為使用中。 |

完成這些步驟後，[!DNL Adobe Brand Visibility]會從[!DNL Adobe Commerce Optimizer]讀取您的目錄，並自動將核准的目錄擴充流程傳回您的目錄真實來源。
