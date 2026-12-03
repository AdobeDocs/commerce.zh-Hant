---
title: 安裝購物者MCP驗證啟用模組
description: 在雲端基礎結構或內部部署上的[!DNL Adobe Commerce]上安裝「購物者MCP驗證啟用」模組，以新增OAuth 2.0伺服器並向「購物者MCP伺服器」註冊您的商店。
role: Admin, Developer
feature: Storefront, Integration
recommendations: noCatalog
source-git-commit: 4f38353c1d4b900f6452dfe57aba87e0d719965b
workflow-type: tm+mt
source-wordcount: '255'
ht-degree: 0%
---

# 安裝購物者MCP驗證啟用模組

僅[!BADGE 個PaaS]{type=Informative url="https://experienceleague.adobe.com/zh-hant/docs/commerce/user-guides/product-solutions" tooltip="僅適用於雲端專案（Adobe管理的PaaS基礎結構）和內部部署專案的Adobe Commerce 。"}

購物者MCP驗證啟用模組新增[!DNL Adobe Commerce] OAuth 2.0伺服器，讓購物者可透過AI代理程式登入，並讓您向購物者MCP伺服器註冊商店。 這是[設定購物者驗證](../authentication.md)的第一步。

## 當您需要此模組時 {#when-needed}

| 您希望代理程式 | 需要模組？ |
| --- | --- |
| 搜尋、瀏覽及比較產品 | 否 |
| 管理訪客購物車 | 否 |
| 讀取或更新登入購物者的購物車、訂單、地址、設定檔或願望清單 | 是，在雲端基礎結構或內部部署的[!DNL Adobe Commerce]上 |

模組未提供目錄資料。 請參閱[必要條件](../prerequisites.md#catalog-data)。

[!DNL Adobe Commerce as a Cloud Service]包含這些功能，因此您不需要在那裡安裝模組。

<!-- TBD (SME, dilie or Codrina): Confirm that store registration (Activate on the Shopper MCP page) is needed only for shopper authentication, and not for guest product discovery or guest cart connections. If every store must register, update the table above. -->

## 開始之前 {#before-you-begin}

- 完成[必要條件](../prerequisites.md)。
- 為您要連線的生產或沙箱環境設定Commerce服務聯結器API金鑰。 請參閱[Commerce服務聯結器](https://experienceleague.adobe.com/zh-hant/docs/commerce/user-guides/integration-services/saas)。

## 安裝模組 {#install}

1. 新增模組。 也會安裝[!DNL Adobe Commerce] OAuth 2.0伺服器(`adobe-commerce/module-oauth2-server`)：

   ```bash
   composer require adobe-commerce/module-shopper-mcp-enablement
   bin/magento setup:upgrade
   ```

1. 在生產模式中，編譯程式碼並部署靜態內容。

   ```bash
   bin/magento setup:di:compile
   bin/magento setup:static-content:deploy
   ```

安裝模組後，OAuth 2.0伺服器就會立即啟用。

## 下一步 {#next-step}

[設定購物者驗證](../authentication.md)
