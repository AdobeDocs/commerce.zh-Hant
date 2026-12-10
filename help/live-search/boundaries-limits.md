---
title: 邊界和限制
description: 瞭解[!DNL Live Search]的界限和限制，以確保其符合您的業務需求。
role: Admin, Developer
exl-id: 28b8d98f-0784-4c4d-b382-81c01838e0de
TQID: https://experienceleague.adobe.com/QIKvaTUGLWd6yw6cEAyDkP9tCgEcJHLdiwpZDtx1-p4
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: ba9e5be9-7de1-4f71-a5d2-baead0e425ee
    internal-label: Security
  - id: d1e21356-0064-4f48-9089-16e3f0dbd2a6
    internal-label: Storefront
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
topic_v2:
  - id: a004cc84-67b9-4a33-a3a7-8ec7273ef4dc
    internal-label: Metadata
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
source-git-commit: 972fd39b5fea0a15f33cb9035cc796ff061bf511
workflow-type: tm+mt
source-wordcount: '1471'
ht-degree: 0%
---
# 邊界和限制

在網站搜尋方面，Adobe Commerce會提供您選項。 為了確保[!DNL Live Search]和[!DNL Catalog Service]符合您的業務需求，請檢閱下列界限和限制。 如果您需要進階搜尋功能，例如內容搜尋、自備演演算法(BYOA)或屬性型銷售，請考慮使用協力廠商搜尋解決方案。

## 一般

- 搜尋配接器截至[!DNL Live Search] 4.0.0已[棄用](release-notes.md#live-search-400)。 產品清單頁面(PLP) Widget是未來[!DNL Live Search]所有實施的支援解決方案。 搜尋配接卡只會接收安全性相關更新。 如需移轉至PLP Widget的相關資訊，請參閱[移轉指南](migrate-to-plp.md)。
- 安裝[!DNL Live Search]時，[進階搜尋](https://experienceleague.adobe.com/zh-hant/docs/commerce-admin/catalog/catalog/search/search)模組已停用，且店面頁尾中的進階搜尋連結已移除。
- [層級定價](https://experienceleague.adobe.com/zh-hant/docs/commerce-admin/catalog/products/pricing/product-price-tier)在[!DNL Live Search]欄位和產品清單頁面Widget中不受支援。
- 產品價格包含增值稅(VAT)，但[!DNL Live Search]無法將VAT顯示為個別值。
- 不支援內容搜尋（CMS頁面和區塊）。
- 可分頁的結果數量上限為10,000。 為了確保購物者在類別或搜尋結果包含大量產品時不必使用深層分頁，請提供有意義的方式來篩選產品。
- 每個屬性有1MB的硬性限制，包括說明和自訂屬性。
- 搜尋配接卡不支援使用自訂來源模型建立並當作Facet使用的產品屬性。 若要支援此功能，您必須使用[產品清單頁面Widget](plp-styling.md)。
- 不支援自訂產品型別。
- 不支援以程式設計方式使用`"is_user_defined": false`建立的自訂屬性。
- 您可以使用「開頭為」或「包含」條件篩選結果，但有一些限制，如[開發人員檔案](https://developer.adobe.com/commerce/webapi/graphql/schema/live-search/queries/product-search#limitations)中所述。
- 您只能追蹤去年內的績效量度。
- 如果搜尋查詢包含多個字詞，這些字詞之間的空格會導致它們被視為單獨的搜尋詞。 如果您想要說明多字搜尋查詢，請使用[同義字](./synonyms.md)。
- [!DNL Live Search]不支援[搜尋字詞重新導向](https://experienceleague.adobe.com/zh-hant/docs/commerce-admin/catalog/catalog/search/search-terms)原生。 使用Fastly或其他自訂設定來實作重新導向。

## 索引

- [!DNL Live Search] [索引](indexing.md)每個商店檢視最多總共450個產品屬性。 這些屬性的分佈如下：
  - 50個可排序屬性
  - 200個可篩選屬性
  - 200個可搜尋屬性
- [!DNL Live Search]只會索引Adobe Commerce資料庫中的產品。
- CMS頁面不會編制索引。
- SKU、名稱和類別屬性預設可搜尋，且無法從搜尋中排除。 如果您不打算將產品歸入這些類別，請務必從這些類別中取消指派產品。

## Facet

- 依預設，您最多可以設定100個可篩選屬性為Facet。 合格的商戶可透過[Adobe支援](https://experienceleague.adobe.com/zh-hant/docs/support-resources/adobe-support-tools-guide/adobe-commerce-support/adobe-commerce-help-center-user-guide){target="_blank"}要求增加最多500個面向；核准須受資格和績效評估的限制。
- 在一個Facet中，最多可傳回100個值區。 如果您需要傳回100個以上的貯體，請[建立支援票證](https://experienceleague.adobe.com/zh-hant/docs/support-resources/adobe-support-tools-guide/adobe-commerce-support/adobe-commerce-help-center-user-guide)，讓Adobe能夠分析效能影響，並判斷為您的環境提高此限制是否可行。
- 動態Facet可能會在大型索引和高序數的索引中造成效能問題。 如果您已建立動態Facet，且發現任何效能降低或頁面未載入時發生逾時錯誤，請嘗試將您的Facet變更為Pined ，以判斷這是否會解決您的效能問題。
- Stock狀態(`quantity_and_stock_status`)不支援為Facet。 在雲端基礎結構和內部部署的[!DNL Adobe Commerce]上，您可以在管理員中設定[!UICONTROL Display Out of Stock Products] = [!UICONTROL No]，以篩選無存貨的產品。 [PLP Widget](plp-styling.md)模組原本就支援此功能。 [!DNL Adobe Commerce as a Cloud Service] Admin中沒有此設定，因此請改用`inStock` API篩選器。 如需詳細資訊，請參閱[管理缺貨的產品](manage-out-of-stock-products.md)。
- 日期型別屬性不支援為Facet。
- 將屬性新增為Facet後，對該屬性中繼資料所做的任何變更都不會反映在Facet中。
- 您最多可以有50個可排序的屬性和200個可搜尋的屬性。

## 查詢

- [!DNL Live Search]使用唯一的[GraphQL端點](https://developer.adobe.com/commerce/webapi/graphql/schema/live-search/)進行查詢，以支援dynamic faceting和search-as-you-type等功能。 雖然與[GraphQL API](https://developer.adobe.com/commerce/webapi/graphql/)類似，但有一些差異且部分欄位不完全相容。
- 搜尋查詢中可傳回的結果數量上限為10,000。
- 每頁的結果數量上限為100。
- 無法使用日期型別屬性來篩選結果。

>[!NOTE]
>
>依位置排序需要有效的`categoryPath`或`categoryIds`篩選器為作用中。 [了解更多](https://developer.adobe.com/commerce/webapi/graphql/schema/live-search/queries/product-search#error-handling-for-categorypath-and-categoryids)。

## 搜尋銷售

- 每個存放區檢視的搜尋銷售[規則](rules.md)最大數量為50。
- 每個規則的條件數上限為10。
- 每個規則的事件數上限為25。
- 選取預設排序順序「排序依據：最相關」時，規則和手動排名產品會套用至搜尋結果。 如果購物者變更排序順序，規則和手動排名將不再有效。
- 為了避免分頁回應產生無法預測的結果，釘選產品的數量不應超過要求的頁面大小。

## 同義字

- 每個存放區檢視最多可管理200個[同義字](synonyms.md)。[!DNL Live Search]

## 類別銷售

- 您可以為每個商店檢視的每個類別建立一個規則。
- 每個規則的條件數上限為10。
- 每個規則的事件數上限為25。
- 在店面開啟特定類別且存在該類別的規則時，就會套用規則。 若為「類別銷售」規則，預設的排序順序為「排序依據：位置」。 如果購物者變更排序順序，則所有隱藏、釘選和隱藏的產品將不再排序。

## B2B和類別許可權

- 產品若未新增至預設共用目錄，則不會顯示。
- 若要使用[類別許可權](https://experienceleague.adobe.com/zh-hant/docs/commerce-admin/catalog/categories/category-permissions)限制客戶群組：
  - 必須將產品指派給根類別。 (**注意：**&#x200B;您可以將SaaS Data Export擴充功能更新至103.4.0+版，以移除此限制。 請參閱[管理資料匯出擴充功能](../data-export/manage-extension.md)。
  - 必須向「未登入」客戶群組提供「允許」瀏覽許可權。
  - 若要將產品限制在「未登入」客戶群組，請移至每個類別，並為每個[客戶群組](https://experienceleague.adobe.com/zh-hant/docs/commerce-admin/b2b/shared-catalogs/catalog-shared-manage)設定許可權。
- 目前不支援在PWA Studio上透過PLP Widget提供B2B的現成支援。 不過，您可以[使用API](install.md#pwa-support)來實作此功能。
- [!DNL Live Search]中的類別Facet可能會顯示無法顯示給特定[客戶群組](https://experienceleague.adobe.com/zh-hant/docs/commerce-admin/b2b/shared-catalogs/catalog-shared-manage)的類別。
- [!DNL Live Search]最多可支援1,000個客戶群組。

## [!DNL Storefront popover]

- [[!DNL popover]](storefront-popover.md)僅適用於使用&#x200B;*Luma*&#x200B;佈景主題或以&#x200B;*Luma*&#x200B;為基礎的自訂佈景主題之存放區。 搜尋結果頁面上的階層連結缺少&#x200B;*Luma*&#x200B;樣式。
- [!DNL popover]不支援&#x200B;*空白*&#x200B;主題。
- 快速訂購表單不支援[!DNL popover]。
- 不支援願望清單和產品比較。
- 不支援秘魯索爾(PEN)的貨幣符號。

## 疑難排解

如需[!DNL Live Search]中常見問題的疑難排解說明，請參閱下列知識庫文章：

- [[!DNL Live Search] 目錄未同步](https://experienceleague.adobe.com/zh-hant/docs/commerce-knowledge-base/kb/troubleshooting/miscellaneous/live-search-catalog-data-sync) — 針對產品目錄資料未在您的Adobe Commerce市集與即時搜尋服務之間正確同步提供解決方案。 本文介紹如何驗證同步處理狀態、識別同步處理錯誤，以及解決資料同步處理問題。
- [[!DNL Live Search] 儀表板和搜尋結果排名不正確](https://experienceleague.adobe.com/zh-hant/docs/commerce-knowledge-base/kb/troubleshooting/miscellaneous/live-search-dashboard-ranking-incorrect) — 解決「即時搜尋」儀表板中顯示的搜尋結果或績效量度未如預期顯示的問題。 本文說明如何疑難排解排名差異與控制面板資料不一致的問題。
- [[!DNL Live Search] Facet未依字母排序](https://experienceleague.adobe.com/zh-hant/docs/commerce-knowledge-base/kb/troubleshooting/miscellaneous/live-search-facets-not-sorted) — 解決Facet值以非預期順序（而非依字母順序）出現的問題。 本文提供配置和更正店面多面向排序行為的步驟。

如果您需要其他協助，請連絡[支援](https://experienceleague.adobe.com/zh-hant/docs/support-resources/adobe-support-tools-guide/adobe-commerce-support/adobe-commerce-help-center-user-guide)。
