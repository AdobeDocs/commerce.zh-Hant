---
title: 準備您的目錄資料
description: 規劃如何將協力廠商產品資料對應至[!DNL Adobe Commerce Optimizer]目錄，讓[!DNL Adobe Brand Visibility]可以產生高品質的擴充。
role: Developer, User
recommendations: noCatalog
source-git-commit: 512a368e915faf181ec6d40fecc43a8564d6cde3
workflow-type: tm+mt
source-wordcount: '322'
ht-degree: 3%
---
# 準備您的目錄資料

[!DNL Adobe Brand Visibility]只能使用您傳送的資料。 [!DNL Adobe Commerce Optimizer]中的完整目錄會產生更好的擴充，並協助AI代理程式將產品與購物者請求比對。 傳送您所擁有儘可能多的產品資料，不僅限於必要欄位。

## 對應三種產品資訊 {#map-information}

AI代理程式會尋找三種產品資訊。 規劃您的對應以涵蓋每個對應：

| 種類 | 涵蓋範圍 | 範例 | [!DNL Adobe Commerce Optimizer]欄位 |
| --- | --- | --- | --- |
| 核心 | 基本事實 | 名稱、價格、可用性、說明、品牌、類別 | `name`, `description`, `shortDescription`, `prices`, `routes`, `attributes` |
| 意義與意圖 | 產品的樣子以及它的用途 | 對象，材質，顏色，符合，護理，相容性，使用案例 | `attributes` （每個特性一個），`description` |
| 關係 | 產品關係 | 變體、類似產品、配件、套裝 | `configurations`, `links`, `bundles` |

從[!DNL Adobe Commerce Optimizer]沙箱中的一個地區設定和一組有限的產品開始，然後展開。

<!-- TBD: The previous draft referenced a mapping worksheet in "Appendix A," which does not exist. Add the worksheet or a link to it. -->

## [!DNL Adobe Commerce Optimizer]如何組織目錄資料 {#how-aco-organizes-data}

- 所有產品和價格資料都儲存在一個基礎目錄中。
- 每個目錄來源會傳送每個產品一次，由`source.locale` （例如`en-US`）識別。 如果您以多種語言銷售，請針對每個地區傳送每個產品的一個版本。
- 在傳送產品之前，請定義每個地區設定的屬性，包括代碼、標籤、資料型別以及搜尋和清單行為。
- 類別、價格簿和價格會與產品分開傳送。
- 在[!DNL Adobe Commerce Optimizer]使用者介面中建立的目錄檢視和原則，可控制讀取目錄時傳回的目錄來源、圖層和資料子集。
- 擷取為非同步。 API接受您的要求(`{"status": "ACCEPTED", "acceptedCount": n}`)並在背景中處理。 使用[!UICONTROL Data Sync]頁面確認資料已送達。

>[!IMPORTANT]
>
>依此順序傳送實體：屬性中繼資料、類別、產品、價格簿及價格。 產品參考屬性和類別。 價格參考價格簿。

如需詳細資訊，請參閱[[!DNL Adobe Commerce Optimizer] 資料擷取API檔案](https://developer.adobe.com/commerce/services/optimizer/data-ingestion/using-the-api)。

## 下一步 {#next-step}

[步驟1：擷取目錄](ingest-catalog.md)
