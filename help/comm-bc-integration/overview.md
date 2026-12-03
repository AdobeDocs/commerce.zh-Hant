---
title: '[!DNL Adobe Brand Concierge]整合總覽'
description: 瞭解[!DNL Adobe Brand Concierge]如何使用Shopper MCP Server將您的[!DNL Adobe Commerce]目錄帶入對話式產品探索和比較。
role: Admin, Developer, Leader
feature: Integration
recommendations: noCatalog
source-git-commit: 388fee81e7fc03e96b95944e5a851389c9832010
workflow-type: tm+mt
source-wordcount: '378'
ht-degree: 1%
---

# [!DNL Adobe Brand Concierge]整合總覽

[!DNL Adobe Brand Concierge]是一種Adobe應用程式，用於在您的網站上建置品牌上交談體驗。 購物者會以自然語言提出問題，而[!DNL Adobe Brand Concierge]會以您品牌的內容和產品來回答。 如需詳細資訊，請參閱[[!DNL Adobe Brand Concierge] 檔案](https://experienceleague.adobe.com/zh-hant/docs/brand-concierge/content/home)。

[!DNL Adobe Commerce]與[!DNL Adobe Brand Concierge]整合以：

- 提供大型複雜產品目錄，以供個人化探索和參與。
- 即時提供準確的定價和存貨資料，讓購物者能夠做出明智的購買決策。
- 透過內容內簽出（[即將推出](#upcoming)）進行順暢轉換。
- 透過購買後支援和未來的建議（[即將推出](#upcoming)），建立長期的品牌忠誠度。

透過這項整合，購物者便可在您的目錄中尋找產品，並使用您的即時產品資料在交談中比較它們。

>[!IMPORTANT]
>
>[!DNL Adobe Brand Concierge]撰寫器UI只能在雲端基礎結構或內部部署上設定[!DNL Adobe Commerce]的連線。 如果您使用[!DNL Adobe Commerce as a Cloud Service]或[!DNL Adobe Commerce Optimizer]，請勿自行設定連線。 請連絡您的[!DNL Adobe Commerce]客戶經理，Adobe實作團隊將為您設定連線。

## 整合的運作方式 {#how-it-works}

[!DNL Adobe Brand Concierge]透過[購物者MCP伺服器](/help/shopper-mcp/overview.md)連線至[!DNL Adobe Commerce]。 Brand Concierge使用伺服器的模型內容通訊協定(MCP)工具來擷取目錄資料。 它不會直接呼叫基礎的REST或GraphQL API。

[!DNL Adobe Brand Concierge]將代理程式能做的事情組織成&#x200B;*技能*。 每個Commerce技能都使用一個或多個購物者MCP伺服器工具。

![[!DNL Adobe Commerce]透過購物者MCP伺服器](assets/comm-smcp-bc.png){width="500" zoomable="yes"}連線至[!DNL Adobe Brand Concierge]

<!-- TBD (SME): The diagram lists "Cart & orders" and "Requests and shopping actions," which suggests cart and checkout work in Brand Concierge today. Update the diagram to show discovery and comparison only, or label cart and checkout as upcoming. -->

## 可用技能 {#skills}

| 技能 | 對購物者有何作用 | 購物者MCP伺服器工具 |
| --- | --- | --- |
| [!UICONTROL Adobe Commerce Catalog Discovery] | 依關鍵字或屬性尋找產品、查詢變體並傳回產品的完整詳細資料。 | `product_search`, `searchable_attributes`, `product_facets`, `product_data`, `product_variants` |
| [!UICONTROL Adobe Commerce Product Comparison] | 並排比較兩個或多個產品。 | `product_data` |

目錄探索使用搜尋工具，因此必須設定[!DNL Live Search]。 請參閱[購物者MCP伺服器先決條件](/help/shopper-mcp/prerequisites.md#live-search)。

目錄探索技能會使用搜尋工具在您的Commerce目錄中尋找產品。 這些工具依賴於[!DNL Live Search]，您必須先設定它，才能使用此技能。 請參閱[購物者MCP伺服器先決條件](/help/shopper-mcp/prerequisites.md#live-search)。

## 即將推出的功能 {#upcoming}

Adobe計畫將這些功能新增到[!DNL Adobe Brand Concierge]的Commerce整合：

- 交談中的購物車和結帳
- 購買後支援
- 產品推薦

目前，購物者可在您的店面完成購買。 當他們準備好購買時，[!DNL Adobe Brand Concierge]會連結他們到產品頁面，他們可以在其中將專案新增到購物車並結帳。

## 下一步 {#next-step}

[連線 [!DNL Adobe Brand Concierge] 至Commerce](connect.md)
