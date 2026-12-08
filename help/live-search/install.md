---
title: 安裝或更新[!DNL Live Search]
description: 瞭解從Adobe Commerce安裝或更新[!DNL Live Search]的系統需求和步驟。
autotag-review: '2026-06-17T15:08:59.000Z'
role: Admin, Developer
exl-id: 45b985f1-9afb-4a07-93e8-f2fe231c5400
badgePaas: label="僅限PaaS" type="Informative" url="https://experienceleague.adobe.com/zh-hant/docs/commerce/user-guides/product-solutions" tooltip="僅適用於雲端專案（Adobe管理的PaaS基礎結構）和內部部署專案的Adobe Commerce 。"
TQID: https://experienceleague.adobe.com/63Lia0NKyJV2ngoXLlcGkciK3xZWYsmtwzfkyOg5Bfw
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: c1256247-af4b-46d8-9dca-0c654ecfa157
    internal-label: Order Management System
  - id: d1e21356-0064-4f48-9089-16e3f0dbd2a6
    internal-label: Storefront
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
  - id: f42e0a1a-0d79-488d-a83f-f2c30672b137
    internal-label: Reporting
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: c4147b6e-073b-4d3c-9ab1-d60f2f4434ef
    internal-label: Behavioral data
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
  - id: ebde5b41-29c9-4f5e-9ef6-1197e85409e3
    internal-label: Data management
  - id: f4e6943a-c91a-4134-a2c7-f4f20cfff2f0
    internal-label: Privacy
last-update: 2026-09-16
source-git-commit: 70a28237d3c5b35e70f47002b7c1f3066f9c125d
workflow-type: tm+mt
source-wordcount: '2987'
ht-degree: 0%
---
# 安裝或更新[!DNL Live Search]

Adobe Commerce [!DNL Live Search]與[[!DNL Catalog Service]](../catalog-service/guide-overview.md)共同合作，提供效能、相關且直覺式的搜尋解決方案。 此解決方案可讓您的客戶快速準確地找到所需的專案。 具體來說，[!DNL Catalog Service]會呈現您的目錄資料以供SaaS服務使用，例如[!DNL Live Search]。

本文提供使用[!DNL Catalog Service]實作[!DNL Live Search]的逐步指示。 若要更新現有的安裝，請參閱[更新即時搜尋](#updating-live-search)。

## 客群

本文適用於負責安裝和設定Adobe Commerce執行個體的開發人員或團隊中的系統整合商。

## 需求

- [Adobe Commerce](https://business.adobe.com/tw/products/magento/magento-commerce.html) 2.4.4+。 如需詳細資訊，請參閱[系統需求](https://experienceleague.adobe.com/zh-hant/docs/commerce-operations/installation-guide/system-requirements){target="_blank"}。
- 執行cron工作和索引子

>[!IMPORTANT]
>
>在實作[!DNL Live Search]之前，請參閱[界限和限制](boundaries-limits.md)區段以確保[!DNL Live Search]符合您的業務需求。

## 重要更新

- 截至[!DNL Live Search] 3.0.2，[!DNL Catalog Service]擴充功能已隨安裝一併提供。

- 截至[!DNL Live Search] 4.0.0，搜尋配接器已[棄用](release-notes.md#live-search-400)。

## 支援平台

- 雲端上的Adobe Commerce (ECE) ： 2.4.4+
- Adobe Commerce內部部署(EE) ： 2.4.4+

>[!IMPORTANT]
>
> **HIPAA整備程度**
>
>如果您使用Adobe Commerce搭配HIPAA-Ready擴充功能和Healthcare附加元件，請勿透過即時搜尋處理任何受保護的健康資訊(PHI)。 即時搜尋不是HIPAA就緒服務。
>
>如需詳細資訊，請參閱Adobe Commerce[&#128279;](https://experienceleague.adobe.com/zh-hant/docs/commerce-admin/start/compliance/hipaa-ready-service/overview)上的HIPAA整備，以及[Operations](https://experienceleague.adobe.com/zh-hant/docs/commerce-admin/start/compliance/hipaa-ready-service/operations)指南，其中列出非HIPAA整備Commerce服務中的即時搜尋。

## 工作流程概觀

加入[!DNL Live Search]需要您：

1. [安裝](#install) [!DNL Live Search]延伸模組
1. [設定](#configure) API金鑰
1. [同步處理](#sync)您的目錄資料
1. [驗證](#verify)目錄資料是否已匯出
1. [設定](#configuredata)資料
1. [測試](#test)連線
1. [驗證](#capture)事件正在擷取資料
1. [自訂](#customize)您的店面

## &#x200B;1. 安裝[!DNL Live Search]擴充功能 {#install}

已從[Adobe Marketplace](https://commercemarketplace.adobe.com/magento-live-search.html)透過[Composer](https://getcomposer.org/)將[!DNL Live Search]安裝為擴充功能。 安裝並設定[!DNL Live Search]後，Adobe [!DNL Commerce]會開始與SaaS服務共用搜尋和目錄資料。 此時，*管理員*&#x200B;使用者可以設定、自訂及管理搜尋Facet、同義字及銷售規則。

>[!BEGINTABS]

>[!TAB 新Commerce執行個體]

如果您在新的Commerce執行個體上安裝[!DNL Live Search]，請依照這些指示操作。

1. 確認[cron工作](https://experienceleague.adobe.com/zh-hant/docs/commerce-operations/configuration-guide/cli/configure-cron-jobs)和[索引子](https://experienceleague.adobe.com/zh-hant/docs/commerce-admin/systems/tools/index-management)正在執行。

1. 使用Composer將「即時搜尋」模組新增至您的專案：

   ```bash
   composer require magento/live-search --no-update
   ```

1. 更新相依性並安裝擴充功能：

   ```bash
   composer update magento/live-search --with-dependencies
   ```

1. 停用[!DNL OpenSearch]及相關模組，並安裝[!DNL Live Search]。 [!DNL OpenSearch]和[!DNL Live Search]無法同時在同一Commerce執行個體上啟用。

   ```bash
   bin/magento module:disable Magento_Elasticsearch Magento_Elasticsearch8 Magento_Elasticsearch7 Magento_OpenSearch Magento_ElasticsearchCatalogPermissions Magento_InventoryElasticsearch Magento_ElasticsearchCatalogPermissionsGraphQl
   ```

   [!DNL Elasticsearch]會繼續從店面管理搜尋要求，而[!DNL Live Search]服務會在背景同步目錄資料和索引產品。

1. 安裝更新。

   ```bash
   bin/magento setup:upgrade
   ```

1. 確認下列[索引子](https://experienceleague.adobe.com/zh-hant/docs/commerce-admin/systems/tools/index-management)已設定為「依排程更新」：

   - 產品摘要
   - 產品變體摘要
   - 目錄屬性摘要
   - 產品價格摘要
   - 範圍網站資料摘要
   - 範圍客戶群組資料摘要
   - 類別摘要
   - 類別許可權摘要

驗證索引器後，下一步是[設定API金鑰](#configure)。

>[!TAB 現有的Commerce執行個體]

如果您要在現有的Commerce執行個體上安裝[!DNL Live Search]，請依照這些指示操作。

>[!NOTE]
>
>*管理員* > _[!UICONTROL Stores]_> [!UICONTROL Settings] >_[!UICONTROL Configuration]_ > **[!UICONTROL Live Search]** > **[!UICONTROL Storefront Features]** > **[!UICONTROL Enable Product Listing Widgets]**&#x200B;設定只會控制產品清單Widget。 沒有&#x200B;*管理員*&#x200B;設定可停用完整的[!DNL Live Search]店面體驗（例如搜尋彈出視窗）。 使用此程式中的CLI模組命令，在您設定[!DNL Live Search]時讓現有的店面搜尋保持作用中。

1. 確認[cron工作](https://experienceleague.adobe.com/zh-hant/docs/commerce-operations/configuration-guide/cli/configure-cron-jobs)和[索引子](https://experienceleague.adobe.com/zh-hant/docs/commerce-admin/systems/tools/index-management)正在執行。

1. 使用Composer將「即時搜尋」模組新增至您的專案：

   ```bash
   composer require magento/live-search --no-update
   ```

1. 更新相依性並安裝擴充功能：

   ```bash
   composer update magento/live-search --with-dependencies
   ```

1. 停用[!DNL Live Search]店面模組，同時將`Magento_LiveSearchAdapter`保持啟用。

   ```bash
   bin/magento module:disable Magento_LiveSearchStorefrontPopover Magento_LiveSearchProductListing
   ```

   [!DNL Elasticsearch]會繼續從店面管理搜尋要求，而[!DNL Live Search]服務會在背景同步目錄資料和索引產品。 保留`Magento_LiveSearchAdapter`啟用並不會將店面搜尋切換到[!DNL Live Search]；模組只需要保持啟用狀態，Commerce的搜尋引擎相依性就能繼續正確解析。

   >[!IMPORTANT]
   >
   >在此階段將`Magento_LiveSearchAdapter`保持啟用，即使它在[!DNL Live Search] 4.0.0之前[已過時](release-notes.md#live-search-400)。 `Magento\Search\Model\EngineResolver`相依於啟用的此模組，因此停用此模組會中斷現有的店面搜尋，並產生`500`錯誤。 `Magento_LiveSearchAdapter`也無法在`Magento_LiveSearchMetrics`啟用時停用，因為`Magento_LiveSearchMetrics`模組的`composer.json`宣告了`Magento_LiveSearchAdapter`的相依性。 您不需要停用此工作流程的`Magento_LiveSearchMetrics`。

1. 安裝更新。

   ```bash
   bin/magento setup:upgrade
   ```

1. 確認下列[索引子](https://experienceleague.adobe.com/zh-hant/docs/commerce-admin/systems/tools/index-management)已設定為「依排程更新」：

   - 產品摘要
   - 產品變體摘要
   - 目錄屬性摘要
   - 產品價格摘要
   - 範圍網站資料摘要
   - 範圍客戶群組資料摘要
   - 類別摘要
   - 類別許可權摘要

1. 啟用[!DNL Live Search]擴充功能，並停用[!DNL OpenSearch] （Magento Elasticsearch和OpenSearch模組）。

   ```bash
   bin/magento module:enable Magento_LiveSearchAdapter Magento_LiveSearchStorefrontPopover Magento_LiveSearchProductListing
   ```

   ```bash
   bin/magento module:disable Magento_Elasticsearch Magento_Elasticsearch6 Magento_Elasticsearch7 Magento_Elasticsearch8 Magento_OpenSearch Magento_ElasticsearchCatalogPermissions Magento_InventoryElasticsearch Magento_ElasticsearchCatalogPermissionsGraphQl
   ```

   >[!NOTE]
   >
   >[!DNL OpenSearch]和[!DNL Live Search]無法同時在同一Commerce執行個體上啟用。 disable命令包含支援OpenSearch的Commerce模組清單。 如果您的Commerce執行個體未安裝模組，您將會看到`module does not exist`錯誤。

1. 安裝更新。

   ```bash
   bin/magento setup:upgrade
   ```

驗證索引器後，下一步是[設定API金鑰](#configure)。

>[!ENDTABS]

## &#x200B;2. 設定API金鑰 {#configure}

必須有Adobe Commerce API金鑰及其相關的私密金鑰，才能將[!DNL Live Search]連線至Adobe Commerce的安裝。 API金鑰是在[!DNL Commerce]授權持有者的帳戶中產生和維護的，該帳戶可與開發人員或系統整合商共用。 開發人員可以代表授權持有人建立和管理SaaS資料空間。 如果您已經有一組API金鑰，則不需要重新產生。

在[Commerce Services Connector](../landing/saas.md)文章中瞭解如何設定您的API金鑰。

## &#x200B;3. 同步您的目錄資料 {#sync}

[!DNL Live Search]將目錄資料移動到Adobe的SaaS基礎結構。 資料會編制索引，而搜尋結果會從此索引直接傳送到店面。 根據大小和複雜性，索引可能需要30分鐘到數小時的時間。

若要開始將目錄資料初始同步至SaaS服務，請依此順序執行下列命令：

```bash
bin/magento saas:resync --feed productattributes
bin/magento saas:resync --feed products
bin/magento saas:resync --feed scopesCustomerGroup
bin/magento saas:resync --feed scopesWebsite
bin/magento saas:resync --feed prices
bin/magento saas:resync --feed productoverrides
bin/magento saas:resync --feed variants
bin/magento saas:resync --feed categories
bin/magento saas:resync --feed categoryPermissions
```

當您執行這些命令時，會開始將目錄資料與SaaS服務進行初始同步。

>[!WARNING]
>
>同步期間無法使用搜尋和類別瀏覽操作。 視目錄大小而定，此程式可能需要1小時以上的時間。

### 監視同步處理進度

{{$include /help/_includes/data-export/verify-commerce-service-data-sync.md}}

{{install-data-sync-feed-status}}

### 未來的產品更新

初始同步後，增量產品更新最多可能需要15分鐘才能用於店面搜尋。 若要深入瞭解，請參閱索引檔案中的[串流產品更新](indexing.md)。

## &#x200B;4. 驗證是否已匯出資料 {#verify}

您可以驗證從資料庫中的Adobe Commerce匯出的目錄資料，並確認資料已使用[!DNL Live Search] GraphQL工作區成功同步至[!DNL Live Search]。

- 從資料庫中，使用SQL查詢來尋找下清單格中的專案：

  - `cde_products_feed`
  - `cde_product_attributes_feed`

  >[!NOTE]
  >
  >如果您收到`table does not exist`錯誤，請尋找`catalog_data_exporter_products`和`catalog_data_exporter_product_attributes`表格中的專案。 這些資料表名稱用於4.2.1之前的[!DNL Live Search]版本。

- 搭配預設查詢使用[GraphQL遊樂場](https://experienceleague.adobe.com/zh-hant/docs/commerce/live-search/live-search-admin/graphql) （如需詳細資訊，請參閱[GraphQL參考資料](https://developer.adobe.com/commerce/webapi/graphql/schema/live-search/)）以驗證下列專案：

  - 傳回的產品計數接近您對商店檢視的預期。
  - 會傳回多面向。

如需其他說明，請參閱支援知識庫中的[[!DNL Live Search] 目錄未同步](https://experienceleague.adobe.com/zh-hant/docs/commerce-knowledge-base/kb/troubleshooting/miscellaneous/live-search-catalog-data-sync)。

## &#x200B;5. 設定資料 {#configuredata}

正確設定您的產品資料可確保為您的客戶帶來良好的搜尋結果。 您可以在此區段中啟用產品清單Widget並指派類別。

### 啟用產品清單Widget

安裝[!DNL Live Search] 4.0.0+時，系統會依預設啟用產品清單Widget。 Widget啟用時，搜尋結果和類別瀏覽產品清單頁面會使用不同的UI元件。 此UI元件會直接呼叫[目錄服務API](https://developer.adobe.com/commerce/webapi/graphql/schema/live-search/queries/product-search)，如此可加快回應時間。

如果您的[!DNL Live Search]版本早於4.0.0+，則必須手動啟用產品清單Widget。

1. 從&#x200B;*管理員*，前往&#x200B;**[!UICONTROL Stores]** > _[!UICONTROL Settings]_>**[!UICONTROL Configuration]**。
1. 在&#x200B;**[!UICONTROL Live Search]**&#x200B;下，選取&#x200B;**[!UICONTROL Storefront Features]**。
1. 將&#x200B;**[!UICONTROL Enable Product Listing Widgets]**&#x200B;設為`Yes`。

   ![啟用產品清單Widget](assets/ls-admin-enable-widget.png)

當您變更此設定時，會出現訊息`Page cache is invalidated`。 您需要清除Magento快取以儲存變更。

1. 執行下列其中一項作業來存取[快取管理](https://experienceleague.adobe.com/zh-hant/docs/commerce-admin/systems/tools/cache-management)頁面：

   - 按一下工作區上方訊息中的&#x200B;**[!UICONTROL Cache Management]**&#x200B;連結。
   - 在&#x200B;_管理員_&#x200B;側邊欄上，移至&#x200B;**[!UICONTROL System]** > _[!UICONTROL Tools]_>**[!UICONTROL Cache Management]**。

1. Select **組態** [!UICONTROL Cache Type]並按一下&#x200B;**[!UICONTROL Flush Magento Cache]**。

   排清快取後，立即變更店面。

### 指派類別

在[!DNL Live Search]中傳回的產品必須指派給[類別](https://experienceleague.adobe.com/zh-hant/docs/commerce-admin/catalog/categories/categories)。 例如，在Luma中，產品分為「男性」、「女性」和「齒輪」等類別。 也會為「最高」、「最低」和「手錶」設定子類別。 這些類別指派可改善篩選時的精細度。

## &#x200B;6. 測試連線 {#test}

現在，如果您的目錄資料在SaaS中，請進行測試以確保在以下情況下傳回產品資料：

- [!UICONTROL Search]方塊正確傳回結果
- 類別瀏覽正確傳回結果
- Facet在搜尋結果頁面上可作為篩選使用

如果一切正常運作，[!DNL Live Search]已安裝、連線且隨時可使用。

如果在店面發生問題，請檢查`var/log/system.log`檔案中的API通訊失敗或服務端發生錯誤。

若要允許[!DNL Live Search]通過防火牆，請新增`commerce.adobe.io`至允許清單。

## &#x200B;7. 驗證事件是否正在擷取資料 {#capture}

確保部署到您網站的店面事件可正常運作。 此檢查對Headless實施尤其重要。

- 檢閱[!DNL Live Search]所需的[事件](https://developer.adobe.com/commerce/services/shared-services/storefront-events/#live-search)。
- 確定[即時搜尋儀表板](performance.md)顯示的是來自非生產環境的資料。
- [驗證事件集合](https://developer.adobe.com/commerce/services/shared-services/storefront-events/collector/verify)。

## &#x200B;8. 為您的店面自訂 {#customize}

您已安裝[!DNL Live Search]擴充功能、同步處理、驗證及設定您的資料。 下一步是確保[!DNL Live Search] Widget符合您商店的外觀與風格。

您可以視需要定義自訂CSS規則，以設定彈出視窗和PLP Widget的樣式。 請參閱[樣式彈出視窗元素](storefront-popover.md#styling-popover-example)和[產品清單頁面Widget](plp-styling.md#styling-example)。

如果您想要擴充Widget的功能，每個元件的原始碼都可在公用存放庫中取得。
在這種情況下，您可以根據自己的需求自訂JavaScript，然後在CDN上託管自訂程式碼。 此自訂指令碼會與[!DNL Live Search]服務通訊，並傳回正常的結果，讓您控制Widget的功能。

- [PLP Widget存放庫](https://github.com/adobe/storefront-product-listing-page)
- [搜尋列存放庫](https://github.com/adobe/storefront-search-as-you-type)

## 正在更新[!DNL Live Search] {#updating-live-search}

更新[!DNL Live Search]之前，請檢查使用撰寫器安裝的[!DNL Live Search]版本。

```bash
composer show magento/module-live-search | grep version
```

若要更新[!DNL Live Search]，請從命令列執行下列動作：

```bash
composer update magento/live-search --with-dependencies
```

若要更新至主要版本，例如從3.1.1到4.0.0，請編輯專案的根[!DNL Composer] `.json`檔案，如下所示：

1. 如果您目前安裝的`magento/live-search`版本是`3.1.1`或更低，而且您正在升級至版本`4.0.0`或更新版本，請在升級之前執行下列命令：

   ```bash
   bin/magento module:enable Magento_AdvancedSearch
   ```

   如需目前所安裝`magento/live-search`版本的相關資訊，請執行以下命令：

   ```bash
   composer show magento/live-search
   ```

1. 開啟根`composer.json`檔案並搜尋`magento/live-search`。

1. 在`require`區段中，更新版本號碼，如下所示：

   ```json
   "require": {
      ...
      "magento/live-search": "^4.0",
      ...
    }
   ```

1. 儲存`composer.json`。 然後，從命令列執行下列動作：

   ```bash
   composer update magento/live-search --with-dependencies
   ```

## 正在解除安裝[!DNL Live Search]

若要解除安裝[!DNL Live Search]，請參閱[解除安裝模組](https://experienceleague.adobe.com/zh-hant/docs/commerce-operations/installation-guide/tutorials/uninstall-modules)。

## [!DNL Live Search]個套件

[!DNL Live Search]擴充功能包含下列封裝：

| 封裝 | 說明 |
| --- | --- |
| `module-live-search` | 允許商戶設定其面向、同義字、查詢規則等的搜尋設定，並提供唯讀GraphQL遊樂場的存取權，以測試來自&#x200B;*Admin*&#x200B;的查詢。 |
| `module-live-search-storefront-popover` | 「依輸入方式搜尋」彈出視窗會取代標準快速搜尋，並傳回熱門搜尋結果的資料和縮圖。 |
| `module-live-search-product-listing` | 提供搜尋和瀏覽(PLP)結果的涵蓋範圍，並包括頁面上的多面向、排序和產品卡區域。 |
| `module-live-search-adapter` | **（截至[!DNL Live Search] 4.0.0，搜尋配接器已[棄用](release-notes.md#live-search-400)。）** 將搜尋要求從店面路由到[!DNL Live Search]服務，並在店面中呈現結果。 <br /> — 類別瀏覽 — 將要求從店面[上層導覽](https://experienceleague.adobe.com/zh-hant/docs/commerce-admin/catalog/catalog/navigation/navigation-top)路由到搜尋服務。<br /> — 全域搜尋 — 將要求從[快速搜尋](https://experienceleague.adobe.com/zh-hant/docs/commerce-admin/catalog/catalog/search/search)欄位路由到[!DNL Live Search]服務。 快速搜尋欄位位於店面頁面的右上角。 |

## [!DNL Live Search]相依性

安裝[!DNL Live Search]擴充功能的[!DNL Composer]中繼套件包含下列模組相依性。

- `magento/module-saas-catalog`
- `magento/module-saas-category`
- `magento/module-saas-category-permissions`
- `magento/module-saas-product-override`
- `magento/module-saas-product-variant`
- `magento/module-saas-price`
- `magento/module-saas-scopes`
- `magento/module-bundle-product-data-exporter`
- `magento/module-catalog-inventory-data-exporter`
- `magento/module-catalog-url-rewrite-data-exporter`
- `magento/module-configurable-product-data-exporter`
- `magento/module-parent-product-data-exporter`
- `magento/module-gift-card-product-data-exporter`
- `magento/module-bundle-product-override-data-exporter`
- `data-services`
- `services-id`

## 進階概念

下列章節提供使用[!DNL Live Search]和[!DNL Catalog Service]時更進階的主題。

### 端點

[!DNL Live Search]透過`https://catalog-service.adobe.io/graphql`的端點通訊。

由於[!DNL Live Search]沒有完整產品資料庫的存取權，[!DNL Live Search] GraphQL與Commerce核心GraphQL API沒有完整的同位檢查。

Adobe建議直接呼叫SaaS API，尤其是目錄服務端點。

- 略過Commerce資料庫/Graphql程式，獲得效能並降低處理器負載
- 若要取得效能並減少處理器負載，請使用[!DNL Catalog Service]同盟，從單一端點呼叫[!DNL Live Search]、[!DNL Catalog Service]和[!DNL Product Recommendations]。

對於某些使用案例，最好是呼叫[!DNL Catalog Service]以取得產品詳細資料和類似的案例。 如需詳細資訊，請參閱[refectProduct](https://developer.adobe.com/commerce/webapi/graphql/schema/catalog-service/queries/refine-product) GraphQL查詢。

如果您有自訂Headless實作，請檢視[!DNL Live Search]參考實作：

- [PLP Widget](https://github.com/adobe/storefront-product-listing-page)
- [[!DNL Live Search]欄位](https://github.com/adobe/storefront-search-as-you-type)

如果您未使用標準元件（例如搜尋轉接器、Luma Widget或AEM CIF Widget），預設將無法自動收集使用者互動資料。 Adobe AI會使用這項收集到的資料進行智慧型銷售與效能追蹤。 若要解決此問題，您需要開發自訂解決方案，以透過Headless方式實施此資料收集。

[!DNL Live Search]的最新版本已使用[!DNL Catalog Service]。

### 語言支援

[!DNL Live Search] Widget支援下列語言：

|  |  |  |  |
|---|---|---|---|
| 語言 | 地區 | 語言代碼 | Magento地區設定 |
| 保加利亞文 | 保加利亞 | bg_BG | bg_BG |
| 加泰隆尼亞文 | 西班牙 | ca_ES | ca_ES |
| 捷克文 | 捷克共和國 | cs_CZ | cs_CZ |
| 丹麥文 | 丹麥 | da_DK | da_DK |
| 德文 | 德國 | de_DE | de_DE |
| 希臘文 | 希臘 | el_GR | el_GR |
| 英文 | 英國 | en_GB | en_GB |
| 英文 | 美國 | en_US | en_US |
| 西班牙文 | 西班牙 | es_ES | es_ES |
| 愛沙尼亞文 | 愛沙尼亞 | et_EE | et_EE |
| 巴斯克語 | 西班牙 | eu_ES | eu_ES |
| 波斯文 | 伊朗 | fa_IR | fa_IR |
| 芬蘭文 | 芬蘭 | fi_FI | fi_FI |
| 法文 | 法國 | fr_FR | fr_FR |
| 加利西亞語 | 西班牙 | gl_ES | gl_ES |
| 北印度文 | 印度 | hi_IN | hi_IN |
| 匈牙利文 | 匈牙利 | hu_HU | hu_HU |
| 印尼文 | 印尼 | id_ID | id_ID |
| 義大利文 | 義大利 | it_IT | it_IT |
| 日文 | 日本 | ja_JP | ja_JP |
| 韓文 | 南韓 | ko_KR | ko_KR |
| 立陶宛文 | 立陶宛 | lt_LT | lt_LT |
| 拉脫維亞文 | 拉脫維亞 | lv_LV | lv_LV |
| 挪威文 | 挪威巴克摩 | nb_NO | nb_NO |
| 荷蘭文 | 荷蘭 | nl_NL | nl_NL |
| 波蘭文 | 波蘭 | pl_PL | pl_PL |
| 葡萄牙文 | 巴西 | pt_BR | pt_BR |
| 葡萄牙文 | 葡萄牙 | pt_PT | pt_PT |
| 羅馬尼亞文 | 羅馬尼亞 | ro_RO | ro_RO |
| 俄文 | 俄羅斯 | ru_RU | ru_RU |
| 瑞典文 | 瑞典 | sv_SE | sv_SE |
| 泰文 | 泰國 | th_TH | th_TH |
| 土耳其文 | 土耳其 | tr_TR | tr_TR |
| 中文 | 中國 | zh_CN | zh_Hans_CN |
| 中文 | 台灣 | zh_TW | zh_Hant_TW |

如果Widget偵測到Commerce管理語言設定符合支援的語言，則會預設為該語言。 否則，Widget會預設為英文。 在Admin中，語言設定是透過導覽至&#x200B;_[!UICONTROL Stores]_> [!UICONTROL Settings] >_[!UICONTROL Configuration]_ > _[!UICONTROL General]_> [!UICONTROL Country Options]來設定。

管理員也可以設定[搜尋索引](settings.md#language)的語言，以協助確保更好的搜尋結果。

### Widget程式碼存放庫

產品清單頁面Widget和[!DNL Live Search]欄位Widget的程式碼可從GitHub下載。

有權存取程式碼的開發人員可自訂其運作和外觀方式。 他們在自己的伺服器上代管程式碼，但仍使用[!DNL Live Search]服務。

- [PLP Widget](https://github.com/adobe/storefront-product-listing-page)
- [搜尋列](https://github.com/adobe/storefront-search-as-you-type)

### Data Export擴充功能

啟用[!DNL Live Search]後，資料匯出擴充功能會在Commerce應用程式和[!DNL Live Search]之間同步Commerce資料。 此程式可確保店面上有最新的Commerce資料。 在Admin中，您可以使用「資料管理」控制面板檢查同步狀態。 您可以使用Commerce CLI和記錄檔來管理和疑難排解資料匯出程式。 如需詳細資訊，請參閱[資料匯出指南](../data-export/overview.md)。

### Inventory management

[!DNL Live Search]在Commerce中支援[Inventory management](https://experienceleague.adobe.com/zh-hant/docs/commerce-admin/inventory/introduction)功能。 若要啟用完整支援，您必須[將](install.md#updating-live-search)相依性模組`commerce-data-export`更新為102.2.0+版。

[!DNL Live Search]傳回布林值，指出產品是否可在Inventory management中使用，但不包含有關哪個來源有庫存的資訊。

### 價格索引器

[!DNL Live Search]客戶可以使用[SaaS價格索引器](../price-index/price-indexing.md)，提供更快的價格變更更新和同步處理時間。

### 價格支援

[!DNL Live Search] Widget支援大部分（但不是所有）Adobe Commerce支援的價格型別。

目前支援基本價格。 不支援的進階價格為：

- 成本
- 最低廣告價格

檢視[API Mesh](../catalog-service/mesh.md)，瞭解更複雜的價格計算。

價格格式支援Commerce執行個體中的地區設定設定： *商店* >設定> *設定* >一般> *一般* >本機選項>地區設定。

### Headless店面支援

您可以選擇安裝`module-data-services-graphql`模組，此模組會擴充應用程式的現有GraphQL涵蓋範圍，以包含店面行為資料收集所需的欄位。

```bash
composer require magento/module-data-services-graphql
```

此模組會將其他內容新增至GraphQL查詢：

- `dataServicesStorefrontInstanceContext`
- `dataServicesMagentoExtensionContext`
- `dataServicesStoreConfigurationContext`

### B2B支援

[!DNL Live Search]支援[B2B功能](https://experienceleague.adobe.com/zh-hant/docs/commerce-admin/b2b/guide-overview)及其他[限制](boundaries-limits.md#b2b-and-category-permissions)。

### PWA支援

[!DNL Live Search]可與PWA Studio搭配使用，但storefront開發人員看到與其他Commerce實作之間的差異，尤其是在某些GraphQL導向的案例和回應特性中。

- 目前[!DNL Live Search]的PWA實作需要比[!DNL Live Search]更長的處理時間才能傳回搜尋結果（使用原生Commerce店面）。
- PWA中的[!DNL Live Search]不支援[事件處理](https://developer.adobe.com/commerce/services/shared-services/storefront-events/sdk/)。 因此，搜尋報告和智慧型銷售無法在PWA商店上運作。
- 使用[PWA Studio](https://developer.adobe.com/commerce/pwa-studio/)時，GraphQL不支援直接篩選`description`、`name`、`short_description`，但這些欄位可透過較一般的篩選傳回。

若要搭配PWA Studio使用[!DNL Live Search]，整合經銷商也必須：

1. 安裝[livesearch-storefront-utils](https://www.npmjs.com/package/@magento/ds-livesearch-storefront-utils)。
1. 在`storeDetails`物件中設定`environmentId`。

   ```javascript
   const storeDetails: StoreDetailsProps = {
       environmentId: <Storefront_ID>,
       websiteCode: "base",
       storeCode: "main_website_store",
       storeViewCode: "default",
       searchUnitId: searchUnitId,
       config: {
           minQueryLength: 5,
           pageSize: 8,
           currencySymbol: "$",
           },
       };
   ```

### Cookie

為了改善搜尋功能，[!DNL Live Search]會收集使用者互動資料，並將此資訊儲存在瀏覽器Cookie中。 啟用Cookie限制時，此資料收集需要使用者同意。 [!DNL Live Search]和[!DNL Product Recommendations]共用相同的資料收集機制和Cookie處理。 如需Cookie限制和隱私權法規遵循的詳細資訊，請參閱[處理Cookie限制](../product-recommendations/setting-cookie.md)。
