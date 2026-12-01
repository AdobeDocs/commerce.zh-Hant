---
title: 產品詳細資料頁面擴充
description: 瞭解[!DNL Adobe Brand Visibility]如何使用您的連線目錄尋找AI代理程式隱藏的產品詳細資料，以及在CDN邊緣提供擴充的產品頁面。
feature: Opportunities
autotag-review: '2026-05-15T17:46:41.487Z'
TQID: 'https://experienceleague.adobe.com/l4hTGNNg1NW40ceI00P41KZBSGcqmr-t1RWM-NXtRV4'
product_v2:
  - id: d830747e-f8f3-4fce-8eff-d53b333b1639
    internal-label: Adobe Brand Visibility
feature_v2:
  - id: c0713b97-4af8-4c41-b742-5afcc6ced468
    internal-label: Insights
subfeature_v2:
  - id: e1b649f0-0a61-46e4-9082-64d5cb2576c6
    internal-label: Opportunities
topic_v2:
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: 512a368e915faf181ec6d40fecc43a8564d6cde3
workflow-type: tm+mt
source-wordcount: '219'
ht-degree: 0%
---

# 產品詳細資料頁面擴充

產品詳細資料頁面(PDP)擴充機會會尋找AI代理程式無法存取已連線目錄中所有可用產品詳細資料的產品頁面。 它會比較AI代理程式可讀取的店面內容與您的目錄資料，並顯示缺少的屬性、變體和產品特性。

部署PDP最佳化時，會透過CDN Edge的Edge [&#128279;](https://experienceleague.adobe.com/zh-hant/docs/brand-visibility/using/resources/optimize-at-edge/overview)的最佳化傳遞，並僅提供給AI代理程式。 購物者看到您的頁面未變更，並且您的目錄、店面程式碼和商務後端未修改。

每個[目錄來源](../overview.md#supported-sources)的PDP擴充運作方式相同。

若要檢閱和部署建議，請參閱[!DNL Adobe Brand Visibility]檔案中的[豐富產品詳細資料頁面](https://experienceleague.adobe.com/zh-hant/docs/brand-visibility/using/dashboards/opportunities/enrich-product-detail-pages)。

## 驗證已部署的最佳化 {#verify}

1. 在[!DNL Adobe Brand Visibility]中，開啟商機並移至&#x200B;**[!UICONTROL Fixed Suggestions]**。
1. 尋找狀態為&#x200B;**[!UICONTROL Optimized]**&#x200B;的頁面，然後按一下&#x200B;**[!UICONTROL View Live]**。
1. 點選向購物者顯示的產品頁面，確認其未變更。

<!-- TBD (SME): Confirm what View Live shows (the AI-agent version of the page?), and whether there is a recommended way to check the AI-facing response directly. -->

## 復原最佳化 {#rollback}

在[!DNL Adobe Brand Visibility]中復原最佳化。 Edge會停止提供擴充版本，而AI代理程式會收到您的原始頁面。
