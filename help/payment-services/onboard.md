---
title: 上線[!DNL Payment Services]流程
description: 透過完成您的Adobe Commerce部署的入門（包含PaaS、內部部署和SaaS的沙箱和生產步驟），將您的執行個體連結到[!DNL Payment Services]。
role: User
level: Intermediate
exl-id: 1ee8c660-0941-4378-a1d7-ae45de3de211
feature: Payments, Checkout, Integration, Paas, Saas
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
  - id: de2e2e68-c5d7-4efe-be7b-27528698f06b
    internal-label: Commerce as a Cloud Service
  - id: cdf0c6dd-1717-4e20-9530-a24eee57088b
    internal-label: Commerce on Cloud
  - id: b974b164-8a4e-43b8-a9e2-8e67ec131677
    internal-label: Commerce on Prem
feature_v2:
  - id: 3dcbfa9e-51f8-569c-a0e4-7f59098f730f
    internal-label: Payments
  - id: 8cd50456-5eb0-5364-922a-f14161feb828
    internal-label: Checkout
  - id: cc04bd17-78d5-5120-8c3d-1b8a57e49280
    internal-label: Integration
  - id: 00451af3-7b97-5414-9992-3a6c269e413f
    internal-label: Paas
  - id: d3b92bef-63fa-5031-a925-d04d9362d616
    internal-label: Saas
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
source-git-commit: 5b127d6721f1ff8c81faf6224650fe1aa52da01a
workflow-type: tm+mt
source-wordcount: '650'
ht-degree: 0%
---
# 上線[!DNL Payment Services]流程

若要開始使用[!DNL Payment Services]，您必須完成一些入門步驟。 如需指引，請選取下方最符合您組織執行個體和版本的Adobe Commerce選項。

此流程圖顯示在所有版本中上線[!DNL Payment Services]的一般程式：

![上線流程](assets/flow-payment-services.png){width="700" zoomable="yes"}

請參閱下文，瞭解如何使用[!DNL Payment Services]將您特定的Adobe Commerce版本加入。

## Hyva實施

如果您的商店使用Hyva，請在安裝相容性模組之前完成[!DNL Payment Services]安裝、上線和設定。 如需需求和安裝指示，請參閱[Hyva主題](hyva-themes.md)和[Hyva簽出](hyva-checkout.md)。

## 識別您的執行個體和版本

### Adobe Commerce或Magento Open Source | v2.4.7+

這些流程圖表顯示使用Adobe Commerce或Magento Open Source （比v2.4.7更新）上線[!DNL Payment Services]的一般程式。

>[!BEGINTABS]

>[!TAB 沙箱]

此流程圖顯示使用比v2.4.7更新的Adobe Commerce或Magento Open Source的上線沙箱程式，其中[!DNL Payment Services]包含在Adobe Commerce中。

![上線流程](assets/flow-sandbox-configuration-onboarding-2.4.7.png){width="700" zoomable="yes"}

**版本v2.4.7+第1部分：沙箱**&#x200B;的上線步驟

1. [將您的執行個體](connect.md#configure-commerce-services)連線至Commerce服務。 每個Commerce執行個體只能完成此連線一次。 僅[!BADGE 個PaaS]{type=Informative tooltip="僅適用於雲端專案上的Adobe Commerce （Adobe管理的PaaS基礎結構）。"}
1. [設定沙箱服務](sandbox.md#sandbox-onboarding)
1. 在[沙箱](sandbox.md#test-in-sandbox-environment)環境中測試付款。

[![深入瞭解](assets/learn-more-button.svg)](https://helpx.adobe.com/tw/legal/product-descriptions/payment-services-for-Adobe-Commerce-and-Magento-Open-Source-On-demand-Services.html)

>[!TAB 生產]

此流程圖顯示啟用[!DNL Payment Services]所需的生產步驟。

![上線流程](assets/flow-production-payment-services.png){width="700" zoomable="yes"}

**版本v2.4.7+第2部分：生產**&#x200B;的上線步驟

1. 若要開始處理測試付款，請在沙箱模式中[將 [!DNL Payment Services] 設定為您的付款方式](production.md#set-payment-services-as-payment-method)。
1. [要求付款權益](production.md#request-payments-entitlement-from-adobe)以啟用即時上線。
1. [完成商家入門](production.md#complete-merchant-onboarding)以啟用您Commerce網站的即時付款。
1. [取得您的 [!DNL Payment Services] 商家識別碼](production.md#configure-pricing-tier)並提供給銷售人員，以設定正確的定價層級。
1. [啟用即時模式](production.md#enable-live-payments)中的 [!DNL Payment Services] 以開始處理即時付款。
1. 在[沙箱](sandbox.md#test-in-sandbox-environment)和[生產](production.md#test-in-production)環境中測試付款。

[![深入瞭解](assets/learn-more-button.svg)](production.md)

>[!ENDTABS]

### Adobe Commerce或Magento Open Source |僅限v2.4.0-2.4.6 [!BADGE PaaS]{type=Informative tooltip="僅適用於雲端專案上的Adobe Commerce （Adobe管理的PaaS基礎結構）。"}

這些流程圖表顯示使用Adobe Commerce或Magento Open Source版本2.4.0到2.4.6上線[!DNL Payment Services]的一般程式。 若要開始上線，請下載並安裝[!DNL Payment Services]。

>[!BEGINTABS]

>[!TAB 沙箱]

此流程圖顯示使用Adobe Commerce或Magento Open Source版本2.4.0到2.4.6上線[!DNL Payment Services]所需的沙箱步驟。

![上線流程](assets/flow-sandbox-installation-configuration-onboarding-2.4.0.png){width="700" zoomable="yes"}

**版本v2.4.0-2.4.6入門步驟第1部分：沙箱**

1. [如有必要，請安裝 [!DNL Payment Services] 擴充功能](install.md#get-payment-services)。
1. [取得API認證](connect.md#obtain-api-credentials)。
1. [將您的執行個體](connect.md#configure-commerce-services)連線至Commerce服務。 每個Commerce執行個體只能完成此連線一次。
1. [設定沙箱服務](sandbox.md#sandbox-onboarding)
1. 在[沙箱](sandbox.md#test-in-sandbox-environment)環境中測試付款。

[![深入瞭解](assets/learn-more-button.svg)](https://helpx.adobe.com/tw/legal/product-descriptions/payment-services-for-Adobe-Commerce-and-Magento-Open-Source-On-demand-Services.html)

>[!TAB 生產]

此流程圖顯示使用Adobe Commerce或Magento Open Source版本2.4.0到2.4.6在生產環境中啟用[!DNL Payment Services]的一般程式。

![上線流程](assets/flow-production-payment-services.png){width="700" zoomable="yes"}

**版本v2.4.0-2.4.6入門步驟第2部分：生產**

1. 若要開始處理測試付款，請在沙箱模式中[將 [!DNL Payment Services] 設定為您的付款方式](production.md#set-payment-services-as-payment-method)。
1. [要求付款權益](production.md#request-payments-entitlement-from-adobe)以啟用即時上線。
1. [完成商家入門](production.md#complete-merchant-onboarding)以啟用您Commerce網站的即時付款。
1. [取得您的 [!DNL Payment Services] 商家識別碼](production.md#configure-pricing-tier)並提供給銷售人員，以設定正確的定價層級。
1. [啟用即時模式](production.md#enable-live-payments)中的 [!DNL Payment Services] 以開始處理即時付款。
1. 在[沙箱](sandbox.md#test-in-sandbox-environment)和[生產](production.md#test-in-production)環境中測試付款。

[![深入瞭解](assets/learn-more-button.svg)](onboard.md)

>[!ENDTABS]

>[!NOTE]
>
>如果您未在管理員（第一部分）中設定Commerce服務，便無法設定沙箱或即時付款。

>[!MORELIKETHIS]
>
> * [疑難排解 [!DNL Payment Services] 安裝](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-26826)
> * [未驗證PayPal沙箱帳戶](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-26836)
> * [延遲 [!DNL Payment Services] 報告資料](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-26837)
> * 在沙箱環境中處理付款時，[測試信用卡無法透過PayPal](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-26825)
> * [停用 [!DNL Payment Services] 擴充功能](https://experienceleague.adobe.com/zh-hant/docs/commerce-on-cloud/user-guide/configure-store/extensions#manage-extensions-1)