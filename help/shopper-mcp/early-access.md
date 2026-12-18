---
title: 購物者MCP伺服器搶先存取方案
description: 瞭解哪些購物者MCP伺服器功能處於搶先使用狀態、可在何處使用，以及如何請求結帳邀請及自訂工具。
role: Admin, Developer, Leader
feature: Storefront, Integration
recommendations: noCatalog
source-git-commit: 3b5861fd4ff44655e8ecf53de50bbe61aaa146ec
workflow-type: tm+mt
source-wordcount: '298'
ht-degree: 0%
---

# 搶先體驗方案

產品探索和購物車管理功能現已正式推出，無需註冊。 此頁面的功能可提早存取，因此您需要先收到加入提早存取計畫的邀請，才能使用。

## 搶先使用的功能 {#capabilities}

| 功能 | 包含的內容 | 支援的部署 |
| --- | --- | --- |
| [結帳與付款](tools-reference.md#checkout) | 訪客結帳工具，包括運費、帳單和付款方式選擇、訂單位置和訪客訂單查閱。 檢視[!DNL Google Pay]的[設定 [!DNL Google Pay]](payments-integration.md)。 | 雲端基礎結構或內部部署上的[!DNL Adobe Commerce]，[!DNL Adobe Commerce as a Cloud Service] |
| [自訂工具](custom-tools/create-server.md) | 您自己的工具，建置在[!DNL Adobe App Builder]上，並已向購物者MCP伺服器註冊。 使用自訂工具來新增特定於企業的功能，或從其他提供者（例如協力廠商搜尋服務）引進API。 | 雲端基礎結構或內部部署上的[!DNL Adobe Commerce]，[!DNL Adobe Commerce as a Cloud Service]。 已規劃提供[!DNL Adobe Commerce Optimizer]的自訂工具支援。 |

## 地區可用性 {#regions}

結帳和支付工具僅在北美(NA)、歐盟(EU)、英國(UK)、新加坡(SG)和澳洲(AU)提供搶先使用的功能。 它們在印度(IN)和日本(JP)尚未提供，包括用於提早存取。

在Shopper MCP伺服器可用的每個區域，針對[支援的部署](#capabilities)，都有自訂工具可供提早存取。 檢視[地區可用性](overview.md#regions)。

## 要求搶先使用 {#request}

若要要求邀請，請傳送電子郵件至[commerceeap@adobe.com](mailto:commerceeap@adobe.com)，其中包括：

- 您要使用的功能：結帳、自訂工具或兩者
- 您的部署型別
- 您的目標環境，以及它是生產或非生產
- 您的預期使用案例

Adobe團隊會回應後續步驟和資格要求。 註冊後，請先在非生產環境中測試提前存取功能，然後再用於生產環境。
