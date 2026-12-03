---
title: 購物者MCP伺服器先決條件
description: 檢閱將[!DNL Adobe Commerce]部署連線至Shopper MCP伺服器的Commerce服務、目錄資料及存取需求。
role: Admin, Developer
feature: Storefront, Integration
recommendations: noCatalog
source-git-commit: 7d7310758c3dcf9b4564a31e548b3f9dd5bc213b
workflow-type: tm+mt
source-wordcount: '614'
ht-degree: 1%
---

# 先決條件

購物者MCP伺服器會透過Commerce服務回應要求，例如目錄、搜尋和建議服務。 您設定哪些服務及設定方式取決於您的部署。 對於每次部署，您的使用案例所需的服務都必須設定且使用中。 僅安裝或包含服務是不夠的。

依序完成下列步驟。

## 步驟1：識別您的部署型別 {#deployment}

| 部署 | Commerce服務 | 您設定的專案 |
| --- | --- | --- |
| [!DNL Adobe Commerce as a Cloud Service] | 已包含 | 略過[步驟2](#catalog-data)。 [設定您的使用案例所需的服務](#services)。 |
| [!DNL Adobe Commerce Optimizer] | 已包含 | 略過[步驟2](#catalog-data)。 [設定您的使用案例所需的服務](#services)。 |
| 雲端基礎結構或內部部署上的[!DNL Adobe Commerce] | 單獨安裝 | [讓目錄資料可供使用](#catalog-data)，然後[設定使用案例所需的服務](#services)。 |

## 步驟2：提供目錄資料 {#catalog-data}

此步驟僅適用於雲端基礎結構或內部部署上的[!DNL Adobe Commerce]。 選擇一個選項：

| 選項 | 何時使用 |
| --- | --- |
| [[!DNL Catalog Service]](/help/catalog-service/overview.md) | 您已經使用[!DNL Catalog Service]，或打算使用。 |
| [購物者MCP目錄啟用模組](install-enablement-module.md) | 您想在不設定[!DNL Catalog Service]的情況下將目錄資料匯出至[!DNL Adobe Commerce] SaaS服務。 |

>[!IMPORTANT]
>
>購物者MCP目錄啟用模組會與Adobe SaaS服務共用目錄資訊，包括產品、屬性、價格和類別。 安裝之前，請確認您的組織核准此資料共用。

## 步驟3：設定您需要的服務 {#services}

請要求Commerce管理員設定使用案例所需的各項服務：

| 服務 | 其功能 | 使用者 |
| --- | --- | --- |
| 目錄資料： [[!DNL Catalog Service]](/help/catalog-service/overview.md)或[購物者MCP目錄啟用模組](#catalog-data) （[!DNL Adobe Commerce]在雲端基礎結構或內部部署）。 包含在[!DNL Adobe Commerce as a Cloud Service]和[!DNL Adobe Commerce Optimizer]中。 | 產品、類別和變體資料 | 所有產品探索工具 |
| [[!DNL Live Search]](/help/live-search/overview.md) ([!DNL Adobe Commerce])或[產品探索](/help/optimizer/merchandising/rules/overview.md) ([!DNL Adobe Commerce Optimizer]) | 產品搜尋、搜尋Facet和類別搜尋 | `product_search`, `searchable_attributes`, `product_facets`, `search_categories`. 請參閱[步驟4](#live-search)。 |
| [[!DNL Product Recommendations]](/help/product-recommendations/overview.md) ([!DNL Adobe Commerce])或[建議](/help/optimizer/merchandising/recommendations/overview.md) ([!DNL Adobe Commerce Optimizer]) | 產品推薦 | `product_recommendations` |
| [[!DNL Payment Services]](/help/payment-services/guide-overview.md) （[!DNL Adobe Commerce]在雲端基礎結構或內部部署，[!DNL Adobe Commerce as a Cloud Service]） | 電子錢包付款，例如[!DNL Google Pay] | `get_payment_configuration`, `create_payment_order`, `get_payment_order`. 請參閱[設定 [!DNL Google Pay]](payments-integration.md)。 |

## 步驟4：設定搜尋 {#live-search}

搜尋工具的行為方式取決於您的搜尋設定：

| 您的搜尋設定 | 結果 |
| --- | --- |
| [!DNL Live Search]或產品探索已設定 | 購物者MCP伺服器會使用您的搜尋設定，包括Facet、排名和銷售規則。 AI代理會傳回購物者在您店面看到的相同結果。 |
| 未設定搜尋服務 | 購物者MCP伺服器回覆為基本搜尋。 結果可能與您的店面不同。 |
| 您使用其他搜尋提供者，例如[!DNL Algolia] | 您不需要設定[!DNL Live Search]。 透過[自訂工具](custom-tools/create-server.md)，將您提供者的API帶入購物者MCP伺服器，這些工具處於[搶先存取](early-access.md)狀態。 |

為了獲得一致的結果，即使您的店面沒有使用[!DNL Live Search]，請在Commerce管理員中對其進行設定。

<!-- TBD (SME): Confirm where Adobe Commerce Optimizer customers configure the search behavior that Shopper MCP Server uses, and whether the basic search fallback also applies to Adobe Commerce Optimizer. -->

## 步驟5 （選用）：安裝購物者MCP驗證啟用模組 {#authentication}

只有在代理程式需要為已登入的購物者執行動作（例如驗證結帳）時，且只在雲端基礎結構或內部部署的[!DNL Adobe Commerce]上安裝此模組。 模組未提供目錄資料。 請參閱[當您需要此模組時](authentication/install-module.md#when-needed)。

- [!DNL Adobe Commerce as a Cloud Service]包含模組的功能。 移至[設定購物者驗證](authentication.md)。
- [!DNL Adobe Commerce Optimizer]未使用模組。 請參閱[設定Adobe Commerce Optimizer的購物者驗證](authentication/aco-merchant.md)。

## 取得存取權 {#request-access}

產品探索和購物車管理功能現已正式推出。 參與搶先存取計畫的客戶可使用結帳和自訂工具。 若要加入，請參閱[提早存取](early-access.md)。

Adobe會指派租使用者和環境的「端點」和「連線」詳細資料。 若要取得，請聯絡您的[!DNL Adobe Commerce]代表。 在使用生產環境之前，請先在非生產環境中測試。

## 後續步驟 {#next-step}

| 部署 | 下一步 |
| --- | --- |
| 雲端基礎結構或內部部署上的[!DNL Adobe Commerce] | 如果您在步驟2選擇模組，請[安裝購物者MCP目錄啟用模組](install-enablement-module.md)。 針對登入的購物者，[安裝購物者MCP驗證啟用模組](authentication/install-module.md)。 然後[連線到購物者MCP伺服器](connect.md)。 |
| [!DNL Adobe Commerce as a Cloud Service] | 針對登入的購物者，[設定購物者驗證](authentication.md)。 然後[連線到購物者MCP伺服器](connect.md)。 |
| [!DNL Adobe Commerce Optimizer] | [連線到購物者MCP伺服器](connect.md)。 |
