---
title: 步驟2：將擴充的資料同步回
description: 建立同步回傳應用程式，監聽[!DNL Adobe Commerce Optimizer]個目錄事件，並將擴充的產品名稱和說明寫入您的協力廠商平台。
role: Developer
recommendations: noCatalog
source-git-commit: 512a368e915faf181ec6d40fecc43a8564d6cde3
workflow-type: tm+mt
source-wordcount: '381'
ht-degree: 0%
---
# 步驟2：將擴充的資料同步回

當您核准[!DNL Adobe Brand Visibility]中的目錄擴充時，它會寫入名為[!DNL Adobe Brand Visibility]的圖層中的[!DNL Adobe Commerce Optimizer]。 您的基礎目錄未變更。 同步回傳應用程式（[!DNL Adobe App Builder]中的[!DNL Adobe I/O Runtime]動作）會接聽目錄事件、讀取擴充的產品，以及將變更的欄位寫入您的平台。

![目錄同步回應用程式模式](../../assets/third-party-commerce-sync-back-app.png){width="100%" zoomable="yes"}

## 決定擴充資料的位置 {#decide-destination}

建置前請先回答下列問題：

| 問題 | 為什麼這很重要 |
| --- | --- |
| 哪個欄位會收到擴充說明？ | 許多平台都有簡短、完整和中繼說明。 選擇您的店面在產品頁面上顯示的欄位。 |
| 如何儲存語言環境，以及更新是否會取代或合併它們？ | 決定是否必須在每次寫入時傳回所有地區設定。 |

## 建置同步處理回傳應用程式 {#build-sync-back-app}

1. **訂閱目錄事件。** 在您的[!DNL Adobe Developer Console]專案中，在與執行階段動作相同的工作區中，新增事件註冊：

   - 事件提供者： `Commerce SaaS Catalog Events`
   - 事件： `Product Events ACO/CCDM` (`com.adobe.commerce.storefront.events.product.ccdm`)
   - 傳遞方法：指向您的同步回覆動作的執行階段動作

   事件僅是通知。 它會識別SKU、目錄來源及變更型別，但不包含產品內容。

1. **篩選事件。** 摘要不僅涵蓋擴充功能，也涵蓋租使用者的所有產品變更。 僅當`instanceId`符合您的租使用者ID且圖層為[!DNL Adobe Brand Visibility]時才處理事件。 忽略所有其他。

1. **閱讀擴充的產品。** 透過您的目錄檢視查詢[!DNL Adobe Commerce Optimizer]銷售GraphQL API。 `AC-View-ID`標頭會選取檢視，以決定傳回的地區設定和圖層：

   ```http
   POST https://<region>[-sandbox].api.commerce.adobe.com/<tenantId>/graphql
   Content-Type: application/json
   AC-View-ID: <catalog-view-id>
   
   {"query": "query { products(skus: [\"<sku>\"]) { sku name description } }"}
   ```

1. **對應、比較和寫入。**

   - 將[!DNL Adobe Commerce Optimizer]地區設定和欄位對應到您選擇的平台地區設定和欄位。
   - 從您的平台讀取目前值。 僅寫入不同的欄位。 如果沒有任何差異，則什麼也不做。
   - 僅寫入受影響的地區設定。 如果您的Platform API在更新時取代整個當地語系化欄位，請將所有其他未變更的地區設定值傳回，以便這些值不會刪除。
   - 依平台預期將文字逸出或格式化，例如說明欄位中的HTML 。

## 處理回覆 {#handle-rollback}

當您在[!DNL Adobe Brand Visibility]中復原擴充時，[!DNL Adobe Commerce Optimizer]會移除圖層並傳送刪除事件。 將其視為更新：再次透過目錄檢視讀取產品，這會傳回您的原始基礎值，並將這些值寫回。

## 下一步 {#next-step}

[步驟3：連線 [!DNL Adobe Commerce Optimizer] 至 [!DNL Adobe Brand Visibility]](../optimizer.md)
