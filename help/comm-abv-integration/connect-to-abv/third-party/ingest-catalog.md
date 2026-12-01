---
title: 步驟1：擷取目錄
description: 建置或部署內嵌應用程式，該應用程式會將協力廠商商務目錄傳送至[!DNL Adobe Commerce Optimizer]，然後建立目錄檢視。
role: Developer
recommendations: noCatalog
source-git-commit: 804a514d75227867c7f7b25fda62e8b67a35e732
workflow-type: tm+mt
source-wordcount: '441'
ht-degree: 0%
---
# 步驟1：擷取目錄

在[!DNL Adobe App Builder]中建置或部署內嵌應用程式，從您的平台讀取產品資料並將其傳送到[!DNL Adobe Commerce Optimizer]。 然後建立[!DNL Adobe Brand Visibility]和您的同步處理回傳應用程式用來讀取目錄的目錄檢視。

開始之前，請[準備您的目錄資料](prepare-catalog-data.md)。

![目錄擷取應用程式模式](../../assets/third-party-commerce-ingestion-app.png){width="100%" zoomable="yes"}

## 選擇您的方法 {#choose-approach}

| 您的平台 | 方針 |
| --- | --- |
| [!DNL Salesforce B2C Commerce] | 使用GitHub上提供的[!DNL Adobe Commerce Optimizer] SFCC Starter Kit ([Github](https://github.com/adobe-commerce/aco-sfcc-starter-kit))和[!DNL Adobe Commerce Optimizer] SFCC Cartridge ([Github](https://github.com/adobe-commerce/aco-sfcc-cartridges))。 |
| [!DNL SAP Commerce] | 預先建立的聯結器計畫於2026年12月初推出。 |
| 任何其他平台 | 使用[!DNL Adobe Commerce Optimizer] SDK在App Builder中建置您自己的內嵌應用程式。 使用SFCC Starter Kit作為參考。 |

<!-- TBD: Add GitHub links for the SFCC Starter Kit and cartridge, and the SAP Commerce connector link when available. -->

## 建置內嵌應用程式 {#build-ingestion-app}

1. **設定SDK。** 使用TypeScript SDK (`@adobe-commerce/aco-ts-sdk`)或Java SDK。 使用您的認證、租使用者ID、地區和環境設定使用者端。 SDK提供產品、產品中繼資料、類別、價格手冊和價格的建立、更新和刪除方法。
1. **對應您的資料。** 將平台資料對應至[!DNL Adobe Commerce Optimizer]結構描述，包括欄位、自訂屬性、影像角色、變體和`variantReferenceId`、類別路由和區域設定。 將對應儲存在程式碼的一個位置，以便輕鬆更新。
1. **依序傳送實體：**&#x200B;屬性中繼資料、類別、產品、價格手冊和價格。
1. **實作同步處理模式。** 大部分的擷取應用程式提供下列三項：

   | 模式 | 使用它可以 |
   | --- | --- |
   | 完全同步 | 第一次載入整個目錄，或將其重建。 |
   | 差異同步 | 只傳送自上次執行以來變更的內容。 安排使用App Builder警報觸發器，根據目錄變更的頻率進行排程。 Salesforce參考每小時執行一次，時間是在過去的15分鐘。 |
   | 隨選同步 | 傳送特定SKU清單，以進行測試和修正。 |

1. **偵測差異同步處理的變更。** 使用上次修改的時間戳記、變更追蹤工作、匯出檔案或Webhook。 Salesforce參考使用追蹤變更物件的卡匣，並透過自訂API公開這些物件。

## 驗證內嵌 {#verify-ingestion}

1. 在[!DNL Adobe Commerce Optimizer]中，移至&#x200B;**[!UICONTROL Store setup]** > **[!UICONTROL Data Sync]**。
1. Select您傳送的目錄來源（地區設定）。
1. 檢查最近收到的產品和產品總數。
1. 搜尋SKU並開啟其JSON資料，以確認欄位和屬性如預期般到達。

## 建立目錄檢視 {#create-catalog-view}

在[!DNL Adobe Commerce Optimizer]使用者介面中，為您傳送的目錄來源建立目錄檢視。 加入[!DNL Adobe Brand Visibility]層，以便透過檢視讀取產品會傳回擴充的名稱和說明。

記下目錄檢視識別碼。 您在步驟2和步驟3中需要它。

## 下一步 {#next-step}

[步驟2：將擴充的資料同步回](sync-back.md)
