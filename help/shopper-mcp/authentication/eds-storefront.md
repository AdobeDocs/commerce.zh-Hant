---
title: 準備Commerce店面登入頁面
description: 將適用於AI代理程式的OAuth 2.0移交新增至[!DNL Edge Delivery Services]所支援的Commerce Storefront的登入和建立帳戶區塊。
role: Admin, Developer
feature: Storefront, Integration
recommendations: noCatalog
source-git-commit: df4bb2d3f11d1dcae60c8eeb33108b4584601b3a
workflow-type: tm+mt
source-wordcount: '135'
ht-degree: 0%
---

# 準備Commerce店面登入頁面

登入頁面是代理程式傳送購物者的位置。 頁面在其查詢字串中接收OAuth 2.0要求引數(`response_type`、`client_id`、`redirect_uri`、`scope`、`state`、`code_challenge`、`code_challenge_method`)。

在由[!DNL Edge Delivery Services]提供支援的Commerce店面上，OAuth 2.0移交會在`commerce-login`和`commerce-create-account`區塊中執行。 如果您的店面建置在[Commerce範本](https://github.com/hlxsites/aem-boilerplate-commerce/tree/agentcom-2491)上，請依照[登入或使用OAuth 2.0](https://experienceleague.adobe.com/en/tools/commerce-storefront/how-tos/sign-in-or-create-account-for-ai-agents/)為AI代理程式建立帳戶以更新這些區塊。

## 下一步 {#next-step}

返回[設定購物者驗證](../authentication.md#activate)並啟用購物者MCP。
