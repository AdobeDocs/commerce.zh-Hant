---
title: 代理Commerce功能
description: 探索[!DNL Adobe Commerce]代理式商務功能，以用於AI產品探索、對話式購物、產品資料擴充和品牌可見度。
role: Admin, Developer, Leader, User
feature: Storefront, Integration
recommendations: noCatalog
source-git-commit: ec73dddeedc88f1908443740c07f58593cf94c52
workflow-type: tm+mt
source-wordcount: '429'
ht-degree: 0%
---

# 代理商務功能

Agentic Commerce使用AI代理程式，協助購物者探索和評估產品，並轉向購買。 購物者可以委派部分任務，並在需要作出決定時取得控制權。 [!DNL Adobe Commerce]功能透過代理程式連線、對話式購物、產品資料擴充和品牌可見度，支援此歷程的不同部分。 可用動作取決於產品和部署。

## Connect AI代理程式

根據模型內容通訊協定(MCP)，[!DNL Adobe Commerce]購物者MCP伺服器會公開[!DNL Adobe Commerce]目錄和店面功能，作為相容AI使用者端的工具。 代理商可以使用這些工具來搜尋產品、擷取產品詳細資訊，以及管理支援的購物車。 這可讓使用者端使用[!DNL Adobe Commerce]，而不需直接呼叫其REST或GraphQL API。 可用的工具取決於部署和租使用者設定。

深入瞭解[購物者MCP伺服器](../../shopper-mcp/overview.md)。

## 支援交談式購物

[!DNL Brand Concierge]可以使用Shopper MCP伺服器工具進行產品探索和比較。 目錄擷取可讓[!DNL Brand Concierge]取得產品資訊，而購物者MCP伺服器則提供工具來搜尋目錄及擷取產品詳細資料。 在目前的[!DNL Adobe Commerce]整合中，購物者會繼續前往店面，將產品加入購物車並完成結帳。

深入瞭解[[!DNL Brand Concierge] 與Commerce](../../comm-bc-integration/overview.md)的整合。

## 改善品牌可見度

[!DNL AI Product Discovery]是原生[!DNL Adobe Commerce]功能，可豐富AI探索的產品資訊。 產品詳細資料頁面(PDP)擴充功能可為AI爬蟲準備結構化產品事實，例如屬性、變體、選項、類別關係、定價和可用性。 它使用[!DNL Optimize at Edge]而不變更面向購物者的店面。 「目錄擴充」可改善產品名稱和說明，以符合購物者的意圖。 商戶在將建議套用至[!DNL Adobe Commerce]目錄之前，可以檢閱及核准建議，而品牌治理規則可以指導建議的復本。 深入瞭解[[!DNL AI Product Discovery]](https://experienceleague.adobe.com/zh-hant/docs/commerce-admin/ai-product-discovery/guide-overview)。

[!DNL Adobe Brand Visibility]是與[!DNL Adobe Commerce]的整合，可協助商家檢閱各種AI探索體驗中的品牌和產品可見度機會。 整合因目錄架構而異。 商戶可以直接連線[!DNL Adobe Commerce]目錄，或使用[!DNL Adobe Commerce Optimizer]作為第三方目錄的中介。 深入瞭解[[!DNL Adobe Brand Visibility] 與Commerce](../../comm-abv-integration/overview.md)的整合。

## 功能如何配合

這些功能支援客戶歷程的不同階段。 AI產品探索和[!DNL Adobe Brand Visibility]協助商家準備產品資訊，並改善AI探索體驗中的產品可見度。 購物者MCP伺服器會將支援的[!DNL Adobe Commerce]功能公開給代理程式，而[!DNL Brand Concierge]會使用產品資料和Shopper MCP伺服器工具來支援對話式產品探索。 它們共同支援探索和參與，協助客戶在您的店面尋找並最終購買產品。

如需更廣泛的架構指引，請參閱[為購物者和AI代理程式設計商務平台](../guidance-and-insights/agentic-commerce/architectural-foundations-agentic-commerce.md)。
