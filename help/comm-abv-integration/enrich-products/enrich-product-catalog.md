---
title: 產品目錄擴充
description: 瞭解[!DNL Adobe Brand Visibility]如何豐富產品名稱和說明、如何驗證目錄中的更新，以及其他擷取流程如何與其互動。
feature: Opportunities
autotag-review: '2026-05-15T17:45:51.619Z'
TQID: 'https://experienceleague.adobe.com/5ihGQ8L-37uWsZSDo4TVCUPBPqsqqQ5waGbH3VKPIig'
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
source-git-commit: 804a514d75227867c7f7b25fda62e8b67a35e732
workflow-type: tm+mt
source-wordcount: '600'
ht-degree: 0%
---

# 產品目錄擴充

產品目錄擴充商機會尋找其名稱和說明過於通用、過於技術性或過於模稜兩可而無法解譯的大型語言模型(LLM)的產品。 [!DNL Adobe Brand Visibility]會使用您連線的目錄資料來產生更清楚、意圖豐富的建議。

<!-- TBD (SME): The previous draft said "Catalog Agent uses product data available through Adobe Commerce Optimizer." Confirm whether "Catalog Agent" is a user-facing name worth introducing, and whether the data source is Adobe Commerce Optimizer for all catalog sources. -->

若要檢閱和部署建議，請參閱[!DNL Adobe Brand Visibility]檔案中的[擴充產品目錄](https://experienceleague.adobe.com/zh-hant/docs/brand-visibility/using/dashboards/opportunities/enrich-product-catalog)。 此頁面說明部署後目錄中所發生的情況。

## 部署擴充的位置 {#where-enrichment-goes}

| 目錄來源 | 結果 |
| --- | --- |
| 雲端基礎結構或內部部署上的[!DNL Adobe Commerce]，或[!DNL Adobe Commerce as a Cloud Service] | 擴充的名稱和說明已套用至[!DNL Adobe Commerce]目錄中的產品。 |
| [!DNL Adobe Commerce Optimizer] | 擴充的值儲存在[!DNL Adobe Brand Visibility]圖層。 基礎目錄保持不變。 |
| 協力廠商商務平台 | 擴充的值儲存在[!DNL Adobe Commerce Optimizer]的[!DNL Adobe Brand Visibility]層中。 您的[同步回傳整合](../connect-to-abv/third-party/sync-back.md)會將它們寫入您的平台。 |

## 驗證目錄更新 {#verify-catalog-updates}

在[!DNL Adobe Brand Visibility]中部署擴充後，請在目錄中驗證產品。

### [!DNL Adobe Commerce]目錄 {#verify-commerce}

這些步驟適用於雲端基礎結構或內部部署上的[!DNL Adobe Commerce]以及[!DNL Adobe Commerce as a Cloud Service]。

1. 登入[!DNL Adobe Commerce]管理員。
1. 前往&#x200B;**[!UICONTROL Catalog]** > **[!UICONTROL Products]**。
1. 搜尋SKU，視需要使用篩選器和商店檢視選擇器。
1. 在編輯模式中開啟產品。

   產品表單會顯示擴充的產品名稱。

   [!DNL Adobe Brand Visibility]擴充後的![產品名稱欄位](../assets/abv-admin-name.png)

1. 展開&#x200B;**[!UICONTROL Content]**&#x200B;並找出描述欄位。

   如果您部署說明變更，擴充說明就會顯示。

   [!DNL Adobe Brand Visibility]擴充後的![說明欄位](../assets/abv-admin-description.png)

若要保留手動輸入的值而非擴充，請選取&#x200B;**[!UICONTROL Override [!DNL Adobe Brand Visibility] provided Product Name]**&#x200B;或&#x200B;**[!UICONTROL Override [!DNL Adobe Brand Visibility] provided Description]**。

### [!DNL Adobe Commerce Optimizer] {#verify-optimizer}

透過包含[!DNL Adobe Brand Visibility]圖層的目錄檢視讀取產品。 回應會傳回基本目錄，其中包含已合併的擴充名稱和說明。 如需範例查詢，請參閱[閱讀擴充的產品](../connect-to-abv/third-party/sync-back.md#build-sync-back-app)。

<!-- TBD (SME): Add steps for viewing the Adobe Brand Visibility layer in the Adobe Commerce Optimizer user interface. The previous draft had a placeholder copy of the Commerce Admin steps here. -->

### 協力廠商商務平台 {#verify-third-party}

1. 如上一節所述，驗證[!DNL Adobe Commerce Optimizer]中的擴充值。
1. 確認您的同步回覆整合已收到目錄事件，並將擴充值寫入您在平台上選擇的欄位。

### 店面 {#verify-storefront}

在您的店面搜尋SKU，並開啟其產品詳細資訊頁面。 確認名稱和說明符合核准的擴充。 同時檢查使用相同目錄欄位的下游管道。

## 復原擴充 {#rollback}

在[!DNL Adobe Brand Visibility]中復原擴充。

- **[!DNL Adobe Commerce Optimizer]與協力廠商：** [!DNL Adobe Commerce Optimizer]會移除圖層值，所以目錄檢視會傳回原始基底值。 如果是協力廠商平台，您的同步回覆整合會將原始值寫入回傳。 請參閱[處理復原](../connect-to-abv/third-party/sync-back.md#handle-rollback)。
- 雲端基礎結構或內部部署上的&#x200B;**[!DNL Adobe Commerce]，或[!DNL Adobe Commerce as a Cloud Service]：** <!-- TBD (SME): Describe what happens to the product fields in the Commerce catalog on rollback. -->

## 目錄覆寫和內嵌 {#overrides-ingestion}

針對[!DNL Adobe Commerce]目錄，其他程式（例如REST API呼叫、CSV匯入、PIM摘要以及「管理員」中的手動編輯）可以更新與[!DNL Adobe Brand Visibility]相同的產品欄位。

| 發生什麼情況 | 結果 |
| --- | --- |
| 外部處理序會傳送&#x200B;**部署之前**&#x200B;存在的值 | 透過[!DNL Adobe Brand Visibility]部署的值保持有效。 機會不會自動回覆。 |
| 外部處理序傳送&#x200B;**新**&#x200B;值 | [!DNL Adobe Commerce]接受新值。 [!DNL Adobe Brand Visibility]通常會將此機會標示為&#x200B;**[!UICONTROL Stale]**。 |
| 有人在「管理員」中手動編輯值 | Admin值優先。 [!DNL Adobe Brand Visibility]將機會標籤為&#x200B;**[!UICONTROL Stale]**。 再次執行分析時，您可以重新基線商機或接受新的建議。 |

<!-- TBD (SME): The previous draft said the deployed value stays in effect "according to the integration rules." Confirm the rule (for example, whether ingestion of the original value is ignored only when it exactly matches the pre-deployment value). -->

## 最佳實務 {#best-practices}

- 記錄擁有產品名稱和說明的系統，以防止與PIM或摘要作業衝突。
- 與SEO和品牌團隊協調大量部署。
- 主要目錄匯入後重新同步或重新分析，以便機會反映目前目錄。

## 在示範中試用 {#demo}

在[Frescopa示範環境](https://play.llmo.now/org/demo-org/opportunities/commerce-product-catalog-enrichment/e5f2a854-7477-421c-820f-74d5dd595647?siteId=9ae8877a-bbf3-407d-9adb-d6a72ce3c5e3)中檢視產品目錄擴充機會。

<!-- TBD: Confirm that the play.llmo.now demo link is intended for public documentation. -->
