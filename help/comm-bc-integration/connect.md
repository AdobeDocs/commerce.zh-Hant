---
title: 將[!DNL Adobe Brand Concierge]連線至Commerce
description: 將[!DNL Adobe Brand Concierge]連線至您在撰寫器UI中的[!DNL Adobe Commerce]存放區，檢閱預先設定的Commerce技能，並在預覽中測試結果。
role: Admin, Developer
feature: Integration
recommendations: noCatalog
source-git-commit: f23549f512134e441113cd8ac96480d5cc1cada4
workflow-type: tm+mt
source-wordcount: '548'
ht-degree: 0%
---

# 將[!DNL Adobe Brand Concierge]連線至Commerce

將[!DNL Adobe Brand Concierge]連線到[!DNL Adobe Brand Concierge]撰寫器UI中的[!DNL Adobe Commerce]購物者MCP伺服器。 接著，檢閱Commerce技能，並在預覽中測試。

>[!IMPORTANT]
>
>從[!DNL Adobe Brand Concierge] Composer UI，您只能在雲端基礎結構或內部部署上為[!DNL Adobe Commerce]設定連線。 針對使用[!DNL Adobe Commerce as a Cloud Service]或[!DNL Adobe Commerce Optimizer]的Commerce專案，請聯絡您的[!DNL Adobe Commerce]客戶經理和Adobe實作團隊以要求設定。

## 先決條件 {#prerequisites}

- 您的組織已布建[!DNL Adobe Brand Concierge]。 若要取得存取權，請聯絡您的Adobe帳戶團隊。 請參閱[[!DNL Adobe Brand Concierge] 檔案](https://experienceleague.adobe.com/zh-hant/docs/brand-concierge/content/home){target="_blank"}。
- 您的Commerce部署已設定[!DNL Catalog Service]和[!DNL Live Search]，並符合其餘的[購物者MCP伺服器先決條件](/help/shopper-mcp/prerequisites.md)。
- 您擁有您要連線之Commerce環境的環境ID和公用Commerce服務聯結器API金鑰。 Commerce管理員可提供兩者。 請參閱[識別您的環境](/help/shopper-mcp/connect.md#identify-environment)。

## 選擇您的設定路徑 {#deployment}

設定路徑取決於您的Adobe Commerce專案部署位置：

- 雲端基礎結構或內部部署上的&#x200B;**[!DNL Adobe Commerce]：**&#x200B;繼續[連線到購物者MCP伺服器](#connect)。
- **[!DNL Adobe Commerce as a Cloud Service]或[!DNL Adobe Commerce Optimizer]：**&#x200B;請連絡您的[!DNL Adobe Commerce]帳戶管理員以要求連線設定。  設定連線後，請繼續[檢閱Commerce技能](#review-skills)。

## 連線到Shopper MCP伺服器 {#connect}

1. 在[!DNL Adobe Brand Concierge]撰寫器UI中，開啟&#x200B;**[!UICONTROL Browse integrations]**。

   <!-- TBD (SME): Add the navigation path to Browse integrations in the composer UI. -->

1. 按一下&#x200B;**[!UICONTROL Commerce MCP]**&#x200B;卡片。

   **[!UICONTROL Commerce MCP]**&#x200B;設定面板隨即開啟。

   在Composer UI的[瀏覽整合]頁面中的![Commerce MCP設定面板](assets/cfg-comm-bc.png){width="600" zoomable="yes"}

   <!-- TBD: Replace this screenshot with a sharper capture from the demo environment (Poornima). -->

1. 完成欄位，然後按一下&#x200B;**[!UICONTROL Done]**。 請參閱[連線欄位](#fields)。

### 連線欄位 {#fields}

| 欄位 | 必填 | 說明 |
| --- | --- | --- |
| [!UICONTROL Instance name] | 是 | 在[!DNL Adobe Brand Concierge]中識別此Commerce連線的名稱，例如`Commerce MCP`。 |
| [!UICONTROL Environment ID] | 是 | Commerce環境ID。 輸入後，按一下&#x200B;**[!UICONTROL Fetch details]**&#x200B;以載入網站、商店和商店檢視選項。 |
| [!UICONTROL Website code] | 是 | 要連線的網站。 從清單中Select 。 |
| [!UICONTROL Store code] | 是 | 要連線的存放區。 從清單中Select 。 |
| [!UICONTROL Store view code] | 是 | 要連線的存放區檢視。 它會決定購物者看到的地區設定和相關資料。 從清單中Select 。 |
| [!UICONTROL API key] | 是 | 相同環境的公用Commerce服務聯結器API金鑰。 請勿輸入私密金鑰。 |
| [!UICONTROL Magento endpoint] | 否 | Commerce GraphQL URL，通常為商店基底URL加上`/graphql`。 |

<!-- TBD (SME): Confirm the definition of Instance name and when Magento endpoint is needed for Brand Concierge (it is used for cart and checkout requests in Shopper MCP Server, which Brand Concierge does not use yet). -->

## 檢閱Commerce技能 {#review-skills}

連線之後，[!DNL Adobe Brand Concierge]會新增兩種Commerce技能。 兩者皆已從範本預先設定，因此在多數情況下，您只需要檢閱並接受每項技能。

![瀏覽技能頁面上的Adobe Commerce目錄探索與Adobe Commerce產品比較技能卡](assets/commerce-skills.png){width="600" zoomable="yes"}

<!-- TBD: Replace this screenshot with sharper captures of the two skill cards from the demo environment (Poornima). -->

### 檢閱目錄探索技能 {#catalog-discovery}

1. 在&#x200B;**[!UICONTROL Browse skills]**&#x200B;頁面上，按一下&#x200B;**[!UICONTROL Adobe Commerce Catalog Discovery]**。
1. 檢閱技能說明和指示，並在您的體驗需要不同行為時加以編輯。
1. 接受設定。

### 檢閱產品比較技能 {#product-comparison}

1. 在&#x200B;**[!UICONTROL Browse skills]**&#x200B;頁面上，按一下&#x200B;**[!UICONTROL Adobe Commerce Product Comparison]**。
1. 檢閱技能說明和指示，並在您的體驗需要不同行為時加以編輯。
1. 接受設定。

<!-- TBD (SME): Add the exact label of the accept action, and note any skill settings that merchants commonly change. -->

## 測試整合 {#test}

使用預覽以確認[!DNL Adobe Brand Concierge]會從您的目錄中傳回正確的產品。

1. 開啟預覽。
1. 輸入產品問題，例如`Show me running shoes under $100`。
1. 確認傳回的產品存在於連線的商店檢視中，且其名稱和價格正確無誤。

<!-- TBD (SME, Codrina): Confirm the preview workflow and labels, and add screenshots when the demo environment is ready. -->

如果搜尋未傳回任何結果，請確認[!DNL Live Search]已啟用，且目錄資料可供使用。 如果結果顯示錯誤的產品或商店資料，請驗證環境ID以及網站、商店和商店檢視代碼。 如需詳細檢查，請參閱[連線與工具](/help/shopper-mcp/troubleshooting.md#connection)。

## 相關主題 {#related}

- [[!DNL Adobe Brand Concierge]整合總覽](overview.md)
- [購物者MCP伺服器概述](/help/shopper-mcp/overview.md)
- [[!DNL Adobe Brand Concierge]檔案](https://experienceleague.adobe.com/zh-hant/docs/brand-concierge/content/home)
