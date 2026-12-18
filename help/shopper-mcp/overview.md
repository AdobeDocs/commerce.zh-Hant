---
title: 購物者MCP伺服器概述
description: 瞭解購物者MCP伺服器如何讓AI助理搜尋您的[!DNL Adobe Commerce]目錄、管理購物車和結帳購物者，以及每個部署支援哪些工具。
role: Admin, Developer
feature: Storefront, Integration
recommendations: noCatalog
product_v2:
  - id: b974b164-8a4e-43b8-a9e2-8e67ec131677
    internal-label: Commerce
  - id: cdf0c6dd-1717-4e20-9530-a24eee57088b
    internal-label: Commerce on Cloud
  - id: de2e2e68-c5d7-4efe-be7b-27528698f06b
    internal-label: Commerce as a Cloud Service
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: cc04bd17-78d5-5120-8c3d-1b8a57e49280
    internal-label: Integration
  - id: d1e21356-0064-4f48-9089-16e3f0dbd2a6
    internal-label: Storefront
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1e9-fca32f83a87c
    internal-label: Implementation
source-git-commit: 006b1c7eca1622f6e8eb4695a8df175de262fa99
workflow-type: tm+mt
source-wordcount: '725'
ht-degree: 0%
---

# 購物者MCP伺服器概述

[!DNL Adobe Commerce]購物者MCP伺服器可讓相容的AI助理使用模型內容通訊協定(MCP)工具進行目錄探索、購物車管理和結帳。 它會向任何相容的代理程式或使用者端公開現有的Commerce功能，包括[[!DNL Adobe Brand Concierge]](/help/comm-bc-integration/overview.md)，因此使用者端不需要直接呼叫基礎的REST或GraphQL API。

購物者MCP伺服器支援雲端基礎結構或內部部署、[!DNL Adobe Commerce as a Cloud Service]和[!DNL Adobe Commerce Optimizer]上的[!DNL Adobe Commerce]。

## 運作方式 {#how-it-works}

MCP使用者端會透過HTTP將JSON-RPC 2.0要求傳送至為目標環境設定的購物者MCP伺服器端點。 要求標頭會識別租使用者和環境，並指定資料範圍：雲端或內部部署上[!DNL Adobe Commerce]的網站、商店和商店檢視，或[!DNL Adobe Commerce as a Cloud Service with CCDM]和[!DNL Adobe Commerce Optimizer]的目錄檢視。 購物者MCP伺服器會使用此內容來處理要求，然後：

- 回答來自Commerce服務（例如，目錄、搜尋和建議服務）的產品探索請求。
- 將購物車和結帳請求路由至您的Commerce後端。
- 將[自訂工具](custom-tools/create-server.md)的請求轉寄給您所註冊的[!DNL Adobe App Builder]伺服器。

## 使用案例 {#use-cases}

相容的代理程式可使用可用的工具來支援這些店面情境：

- **尋找產品。** 解譯購物者的請求、搜尋目錄，並使用篩選器或類別內容調整結果。
- **評估產品。** 擷取產品詳細資料和可供設定的變體、摘要產品之間的差異，如果設定了建議，則建議相關產品。
- **管理購物車。** 新增產品至訪客購物車、顯示內容和總計、變更數量以及移除專案。
- **以訪客身份簽出** （[提早存取](early-access.md)）。 收集訪客結帳詳細資料、提供運送和付款選項，並在購物者確認後下訂單。 檢視來賓結帳的[呼叫順序](tools-reference.md#guest-checkout)。 若要接受[!DNL Google Pay]，請參閱[設定 [!DNL Google Pay]](payments-integration.md)。
- **以登入購物者的身分簽出** （[提早存取](early-access.md)）。 購物者從代理登入後，使用他們的購物車、地址和帳戶來結帳，並查閱他們的訂單。 請參閱[設定購物者驗證](authentication.md)。

如需每個案例背後的工具和相依性，請參閱[工具參考](tools-reference.md)。

下列影片顯示示範購物小幫手，它使用Shopper MCP Server將產品探索、購物車管理和結帳整合在一個對話中。

>[!VIDEO](https://video.tv.adobe.com/v/3492323?captions=chi_hant)

## 依部署的可用性 {#availability}

| 工具群組 | 雲端基礎結構或內部部署上的[!DNL Adobe Commerce] | [!DNL Adobe Commerce as a Cloud Service] | [!DNL Adobe Commerce Optimizer] |
| --- | --- | --- | --- |
| [產品探索](tools-reference.md#product-discovery) | 一般可用 | 一般可用 | 一般可用 |
| [購物車管理](tools-reference.md#cart-management) | 一般可用 | 一般可用 | 無法使用（[!DNL Adobe Commerce Optimizer]沒有Commerce交易後端）。 使用建置在您協力廠商商務系統API上的[自訂工具](custom-tools/create-server.md) （已規劃）。 |
| [簽出](tools-reference.md#checkout) | [提早存取](early-access.md) | [提早存取](early-access.md) | 無法使用（[!DNL Adobe Commerce Optimizer]沒有Commerce交易後端）。 使用建置在您協力廠商商務系統API上的[自訂工具](custom-tools/create-server.md) （已規劃）。 |
| [自訂工具](custom-tools/create-server.md) | [提早存取](early-access.md) | [提早存取](early-access.md) | 計畫 |

工具可用性也取決於功能啟用和租使用者設定。 您連線的即時`tools/list`回應是授權的。 如需搶先存取功能以及如何要求邀請，請參閱[搶先存取](early-access.md)。

## 地區可用性 {#regions}

| 部署 | 支援的區域 | 其他區域 |
| --- | --- | --- |
| [!DNL Adobe Commerce as a Cloud Service] | 北美(NA)、歐盟(EU)、澳洲(AU)、英國(UK)、新加坡(SG)、印度(IN)和日本(JP) | 即將推出 |
| [!DNL Adobe Commerce Optimizer] | 北美(NA)、歐盟(EU)、澳洲(AU)、英國(UK)、新加坡(SG)、印度(IN)和日本(JP) | 即將推出 |
| 雲端基礎結構或內部部署上的[!DNL Adobe Commerce] | 北美(NA) | 所有區域通往北美 |

結帳和支付工具僅在北美(NA)、歐盟(EU)、英國(UK)、新加坡(SG)和澳洲(AU)提供搶先使用的功能。 它們在印度(IN)和日本(JP)尚未提供，包括用於提早存取。 檢視[搶先存取](early-access.md#regions)。

## 開始使用 {#get-started}

請依照您部署的路徑進行。 如需每個步驟的詳細資訊，請參閱[必要條件](prerequisites.md)。

| 部署 | 路徑 |
| --- | --- |
| 雲端基礎結構或內部部署上的[!DNL Adobe Commerce] | &#x200B;1. 完成[必要條件](prerequisites.md).<br>2。 選擇性，適用於已驗證的簽出： [安裝購物者MCP驗證啟用模組](authentication/install-module.md)，然後[設定購物者驗證](authentication.md)。<br>3。 [連線到購物者MCP伺服器](connect.md)。 |
| [!DNL Adobe Commerce as a Cloud Service] | &#x200B;1. 完成[必要條件](prerequisites.md).<br>2。 選擇性，適用於已驗證的簽出： [設定購物者驗證](authentication.md)。<br>3。 [連線到購物者MCP伺服器](connect.md)。 |
| [!DNL Adobe Commerce Optimizer] | &#x200B;1. 完成[必要條件](prerequisites.md).<br>2。 [連線到購物者MCP伺服器](connect.md)。<br>3。 選擇性，適用於簽出：建立呼叫您協力廠商商務系統簽出API的[自訂工具](custom-tools/create-server.md)，然後[為自訂工具設定購物者驗證](authentication/aco-merchant.md)和[設定您的AI代理程式](authentication/aco-agent.md)。 已規劃[!DNL Adobe Commerce Optimizer]的自訂工具。 |

在雲端基礎結構或內部部署和[!DNL Adobe Commerce as a Cloud Service]上的[!DNL Adobe Commerce]上，您也可以[建立自訂工具](custom-tools/create-server.md)以用於企業特定功能。

## 相關檔案 {#related}

- [將 [!DNL Adobe Brand Concierge] 與Commerce整合](/help/comm-bc-integration/overview.md)
- [設定Commerce服務](/help/information-center/implementation-guides/set-up-commerce-services.md)
- [店面](/help/information-center/storefronts/overview.md)
