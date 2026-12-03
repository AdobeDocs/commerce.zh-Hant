---
title: 安裝購物者MCP目錄啟用模組
description: 在雲端基礎結構或內部部署上的[!DNL Adobe Commerce]上安裝購物者MCP目錄啟用模組，以匯出購物者MCP伺服器的目錄資料。
role: Admin, Developer
feature: Storefront, Integration
recommendations: noCatalog
source-git-commit: f23549f512134e441113cd8ac96480d5cc1cada4
workflow-type: tm+mt
source-wordcount: '197'
ht-degree: 0%
---

# 安裝購物者MCP目錄啟用模組

購物者MCP目錄啟用模組是雲端基礎結構或內部部署上[!DNL Adobe Commerce]讓購物者MCP伺服器可使用目錄資料的選用方式。 它會從您的Commerce執行個體將目錄資料匯出至[!DNL Adobe Commerce] SaaS服務。 如果您已使用[!DNL Catalog Service]，則不需要此模組。

模組僅提供目錄資料。 它未設定[!DNL Live Search]或[!DNL Product Recommendations]。 請參閱[設定您需要的服務](prerequisites.md#services)。

## 開始之前 {#before-you-begin}

- 確認貴組織核准與Adobe SaaS服務共用目錄資訊，包括產品、屬性、價格和類別。
- 確認cron工作和索引器正在執行。

## 安裝模組 {#install}

1. 新增並安裝模組：

   ```bash
   composer require magento/module-storefront-mcp-enablement --no-update
   composer update magento/module-storefront-mcp-enablement --with-dependencies
   bin/magento setup:upgrade
   ```

1. 設定Commerce服務聯結器API金鑰。

   <!-- TBD (SME): Link to the Commerce Services Connector configuration topic. -->

1. 開始初始目錄同步：

   ```bash
   bin/magento saas:resync --feed productattributes
   bin/magento saas:resync --feed products
   bin/magento saas:resync --feed scopesCustomerGroup
   bin/magento saas:resync --feed scopesWebsite
   bin/magento saas:resync --feed prices
   bin/magento saas:resync --feed productoverrides
   bin/magento saas:resync --feed variants
   bin/magento saas:resync --feed categories
   bin/magento saas:resync --feed categoryPermissions
   ```

視目錄大小和複雜度而定，初始同步處理可能需要約30分鐘到數小時的時間。

如需模組如何處理自訂產品型別的詳細資訊，請參閱[SaaS目錄資料匯出中對自訂產品型別的支援](/help/data-export/custom-product-types.md)。

## 下一步 {#next-step}

[連線到Shopper MCP伺服器](connect.md)
