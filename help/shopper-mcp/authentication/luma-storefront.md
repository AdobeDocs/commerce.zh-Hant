---
title: 準備Luma店面登入頁面
description: 讓購物者使用[!DNL Adobe Commerce]登入頁面和同意畫面在Luma店面登入AI代理。
role: Admin, Developer
feature: Storefront, Integration
recommendations: noCatalog
source-git-commit: f23549f512134e441113cd8ac96480d5cc1cada4
workflow-type: tm+mt
source-wordcount: '159'
ht-degree: 0%
---

# 設定Luma店面的登入

僅[!BADGE 個PaaS]{type=Informative url="https://experienceleague.adobe.com/zh-hant/docs/commerce/user-guides/product-solutions" tooltip="僅適用於雲端專案（Adobe管理的PaaS基礎結構）和內部部署專案的Adobe Commerce 。"}

在Luma店面上，購物者登入[!DNL Adobe Commerce]頁面，因此登入使用[!DNL Adobe Commerce]客戶工作階段：

1. 在[店面設定](../authentication.md#storefront-settings)中，保留建議的&#x200B;**[!UICONTROL Sign-in URL]**、原生登入頁面(`customer/account/login`)，或輸入您Luma店面的其他登入頁面。 頁面必須讓購物者登入[!DNL Adobe Commerce]客戶工作階段。

1. 登入後，購物者會返回授權請求，並在同意畫面上核准要求的存取權。 購物者已核准給使用者端的範圍不會再次顯示同意畫面。

## 下一步 {#next-step}

返回[設定購物者驗證](../authentication.md#activate)並啟用購物者MCP。
