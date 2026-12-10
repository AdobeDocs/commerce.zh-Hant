---
title: 疑難排解[!DNL Live Search]
description: 疑難排解常見的[!DNL Live Search]問題，包括排名、重複結果、錯誤代碼、Facet和同步時間。
role: Admin, Developer
feature: Services, Search
mini-toc-levels: 3
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
topic_v2:
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
source-git-commit: a2af43c6096e62da6cdaff9b32b51708923cfe1a
workflow-type: tm+mt
source-wordcount: '1974'
ht-degree: 1%
---
# 疑難排解[!DNL Live Search]

此主題涵蓋商家在[!DNL Live Search]遇到的最常見問題、發生原因以及如何解決這些問題。 當您調查關聯性問題時，可與[最佳實務](best-practice.md)搭配使用，並與[新增銷售組態的規則](rules-add.md)搭配使用。

每個問題都遵循相同的模式：症狀、原因和解決方法。

## 搜尋關聯性和排名 {#relevance}

當搜尋以錯誤的順序傳回正確的產品，或傳回鬆散相關的產品時，就會發生這些問題。

### 主要產品排名低於其本身的配件 {#primary-below-accessories}

**症狀：**&#x200B;購物者通常會依據SKU或型號名稱搜尋特定產品，但相關配件或低值變體排名高於該產品。

**範例：**&#x200B;某商戶在型號`LH2569`下銷售旗艦級LED燈條。 搜尋`LH2569`會傳回光條護蓋，然後在`LH2569`本身之前傳回不同的光條模型。

**原因：**&#x200B;依預設，[!DNL Live Search]依關鍵字文字關聯性排名，而非購物者意圖。 通常有數個因素共同造成此問題：

- **欄位長度正規化：**&#x200B;較短的產品名稱（通常是配件）可評分最高或高於較長的描述性名稱，即使較長的名稱是較符合的名稱亦然。
- **關鍵字頻率：**&#x200B;如果搜尋字詞出現在配件名稱和說明中比出現在主要產品中更頻繁，則頻率計分會偏向配件。
- **精簡行為資料：**&#x200B;如果智慧型排名訊號（例如&#x200B;*最常購買*&#x200B;和&#x200B;*最常檢視*）尚未累積主要SKU，則沒有任何專案會抵消文字關聯性。
- **沒有區分主要產品與配件的屬性：**&#x200B;若沒有提升功能、規則或專用屬性，[!DNL Live Search]就沒有訊號來偏好其中一個。

文字關聯性經常主導排名，因為其分數不受限制，而行為影響則受到限制。 請參閱[智慧型排名提升](rules-add.md#intelligent-ranking-boost)。

**解析度：**

1. 在&#x200B;**[!UICONTROL Test your rule]**&#x200B;窗格中執行查詢，以檢視排名最前結果排名的方式。 請參閱[新增規則](rules-add.md)。

   <!-- TBD (SME): The previous draft started with "Run the query with debugOptions/explain output enabled to see the score breakdown." Document how merchants enable debugOptions (or link to the developer documentation), then restore this step. -->

1. 減少關鍵字重複。 請確定配件名稱和說明不會重複不必要之父產品的型號。
1. 建立目標[搜尋銷售規則](rules-add.md)，以釘選或提升自己的查詢的主要SKU。
1. 確認智慧型排名和事件已正確設定，因此行為訊號可以累積。 請參閱[善用產品中繼資料](best-practice.md#leverage-product-metadata)和[[!DNL Live Search] 事件](https://developer.adobe.com/commerce/services/shared-services/storefront-events/#live-search)。
1. 在&#x200B;**[!UICONTROL Test your rule]**&#x200B;窗格中再次測試，並在[效能工作區](performance.md)中監視&#x200B;**[!UICONTROL Avg. click position]**。

### 部分字詞和詞幹比對傳回的關聯鬆散的產品 {#partial-word-stemming}

**症狀：**&#x200B;搜尋傳回的產品只符合字的一部分，或字的不同形式。

**範例：**

- **複合詞：**&#x200B;搜尋「冰淇淋」會傳回只包含「冰淇淋」或只包含「冰淇淋」的產品，即使它們不是冰淇淋產品。
- **字根：** [!DNL Live Search]將字詞減少到其根形式，因此「行走」和「行走」都符合「行走」。 偶爾會有一個字詞結尾為也符合不相關產品的簡短片段。

**原因：** [!DNL Live Search]將複合字分成部分，並將字詞以根的形式括起來，以支援部分相符。 在某些術語中，這會顯示不相關的產品。

**解析度：**

1. 使用確切的搜尋字詞和受影響的產品來確認行為。
1. 如果特定字詞持續發生錯誤，請新增對應分割與合併表單的[同義字](synonyms-add.md)，或調整搜尋規則，以降低影響。
1. 如果問題影響高價值搜尋詞，請開啟支援票證，其中包含確切的查詢以及目前和預期的結果。 支援可為特定辭彙套用目標詞幹例外狀況。

### 模型名稱和編號變化傳回非預期的結果 {#model-variations}

**症狀：**&#x200B;當購物者以不同於目錄資料的格式輸入模型名稱或識別碼時，搜尋會傳回不相關的結果。

**範例：**&#x200B;購物者搜尋`1855pro2`，但產品儲存為`18-55 Pro II`。

**原因：**&#x200B;間距、標點符號和羅馬數字的差異，可能會使查詢無法比對出現在目錄中的識別碼。 因此，搜尋可能會傳回不相關的產品或忽略預期產品。

**解析度：**

- 新增對應格式的[同義字](synonyms-add.md)，例如`1855pro2`到`18-55 Pro II`。
- 當許多產品需要變數時，請建立包含常見別名的可搜尋產品屬性，例如`1855pro2`、`18-55 Pro II`和`18 55 Pro 2`：

  1. 在屬性的&#x200B;**[!UICONTROL Storefront Properties]**&#x200B;底下，將&#x200B;**[!UICONTROL Use in Search]**&#x200B;設定為&#x200B;**[!UICONTROL Yes]**。
  1. 在相關產品上，新增您要比對的搜尋字詞。
  1. 等待下一個同步和索引週期。

  產品現在會針對其他辭彙顯示。

## 搜尋結果準確度 {#accuracy}

當結果包含重複的產品、遺漏產品，或店面表面之間有差異時，就會發生這些問題。

### 相同的產品出現多次 {#duplicate-results}

**症狀：**&#x200B;相同的產品在結果中出現一次以上。

**原因：**&#x200B;最常見的是，產品啟用時，產品的SKU已變更。

**解析度：**

1. 將SKU設定回其原始值。
1. 停用產品並儲存。
1. 等到產品不再出現在搜尋結果中為止。
1. 將SKU更新為新值。
1. 再次啟用產品並儲存。

若要避免此情況，請一律停用產品再變更其SKU、等候同步，然後更新並啟用它。

### 搜尋、類別或清單頁面中缺少產品 {#missing-products}

**症狀：**&#x200B;顯示的產品比預期少。 例如，如果頁面大小為12，則僅傳回11種產品。

**原因與解析度：**

- **缺貨組態不符：**&#x200B;如果&#x200B;**[!UICONTROL Enable Product Listing Widgets]**&#x200B;設為&#x200B;**[!UICONTROL No]**&#x200B;且&#x200B;**[!UICONTROL Display Out of Stock Products]**&#x200B;設為&#x200B;**[!UICONTROL No]**，則[!DNL Live Search] API會傳回缺貨的產品，但店面在轉譯頁面時會移除這些產品。 確認庫存狀態變更已同步，並清除Commerce頁面快取。 結果也會快取長達15分鐘。 **[!UICONTROL Display Out of Stock Products]**&#x200B;在[!DNL Adobe Commerce as a Cloud Service]管理員中無法使用。 請參閱[管理缺貨的產品](manage-out-of-stock-products.md)。
- **未先停用產品就變更了SKU：**&#x200B;請參閱[相同的產品出現多次](#duplicate-results)。

若要進行疑難排解，請直接針對目錄索引執行GraphQL查詢，並將結果與店面頁面顯示的內容進行比較。 請參閱[GraphQL](graphql.md)。

### 彈出視窗和結果頁面顯示不同的結果 {#popover-mismatch}

**症狀：**&#x200B;彈出視窗和搜尋結果頁面傳回相同查詢的不同結果。

**原因：**&#x200B;彈出視窗和結果頁面使用不同的設定或快取。 在混合或自訂部署中，他們可能也會使用不同的搜尋技術。 檢視[店面小工具](storefront-widgets.md)。

**解決方式：**&#x200B;確認兩者以相同方式呼叫[!DNL Live Search]，且沒有舊版或備援搜尋實作仍部分啟用。

## 查詢時發生錯誤 {#errors}

當您從店面或直接透過API查詢[!DNL Live Search]時，會傳回這些錯誤。

### 錯誤碼1001：找不到索引 {#error-1001}

**原因：**&#x200B;查詢的產品索引尚未建立，或軟體權利檔案或同步處理尚未完成。

**解析度：**

1. 確認您的帳戶權益為使用中。
1. 確認目錄資料和屬性中繼資料已成功同步。
1. 如果在預期的同步時間後問題仍然存在，請聯絡支援人員並提供環境ID和確切的查詢。 如需同步處理時間，請參閱[索引](indexing.md)。

### 錯誤代碼1002：搜尋執行錯誤 {#error-1002}

**原因：**&#x200B;屬性中繼資料不符合該屬性的Facet組態。 例如，資料型別或篩選器型別會有所不同。

**解析度：**

1. 在Admin中，移至&#x200B;**[!UICONTROL Marketing]** > _[!UICONTROL SEO & Search]_>**[!UICONTROL Live Search]**>**[!UICONTROL Faceting]**。
1. 比較Facet組態與相關屬性的屬性中繼資料。
1. 如果您發現不相符，例如數值、多選、前端輸入或資料型別，請從多面向中移除屬性，再次新增該屬性，然後發佈。
1. 請至少等待15分鐘再重新查詢。
1. 如果問題影響特定商店檢視，請對每個商店檢視重複這些步驟。

### 「使用者端ID無效」或API金鑰錯誤 {#api-key-errors}

**原因：** API金鑰(`x-api-key`)不符合您呼叫的環境。

**解析度：**

- 對於生產端點(`catalog-service.adobe.io/graphql`)，請使用Commerce Services Connector中的&#x200B;**[!UICONTROL Production Public Key]**。
- 對於沙箱端點(`catalog-service-sandbox.adobe.io/graphql`)，請使用&#x200B;**[!UICONTROL Sandbox Public Key]**。

確認索引鍵符合環境，然後再次測試。

## Facet和篩選 {#facets}

這些問題會影響所出現的面向及其傳回的選項數目。

### 屬性不會出現在多面向清單中 {#attribute-missing-from-facets}

**原因：**&#x200B;屬性無法篩選，或其中繼資料尚未同步。

**解析度：**

- 確認屬性具有下列店面屬性。 如需指示，
請參閱[新增面向](facets-add.md)。
  - **[!UICONTROL Use in Search]**: `Yes`
  - **[!UICONTROL Use in Layered Navigation]**: `Filterable (with results)`
  - **[!UICONTROL Use in Search Results Layered Navigation]**: `Yes`
- 確認屬性中繼資料已成功同步至[!DNL Catalog Service]。

### Facet查詢未傳回Facet {#no-facets}

**原因：**&#x200B;未針對存放區檢視設定Facet，或屬性中繼資料尚未同步。

**解析度：**

- 確認已為存放區檢視設定Facet。
- 確認屬性中繼資料已同步至索引服務。

### Facet選項的上限為100 {#facet-cap}

**原因：**&#x200B;根據預設，Facet最多會傳回100個選項。

**解析度：**&#x200B;若要增加限制，請開啟說明目錄大小和使用案例的支援票證。 Adobe會先評估效能影響，再為您的環境提升效能。 請參閱[界限和限制](boundaries-limits.md#facets)。

## 產品型別 {#product-types}

某些產品型別需要最低版本的資料匯出模組。

### 套件組合和群組產品未正確顯示 {#bundle-grouped}

**原因：**&#x200B;支援套件組合和群組產品，但需要`commerce-data-export`版本101.3.1或更新版本。

**解決方法：**&#x200B;請確認您的模組版本，並視需要更新，然後再進一步疑難排解。

## 設定變更和同步時間 {#sync-timing}

管理員或目錄中的變更需要一段時間才能取得搜尋結果。 當變更未如預期顯示時，請使用此區段。

### 變更尚未反映在搜尋結果中 {#change-not-reflected}

**原因：**

- 搜尋結果快取時間最長可達15分鐘。
- 變更產品屬性中繼資料（例如可搜尋、可排序或可篩選的設定）以及變更同義字時，必須重新索引。

如需每個變更型別所需的時間，請參閱[索引](indexing.md)。

**解析度：**&#x200B;若要在測試時略過快取，請執行下列其中一個動作：

- 在[!DNL Live Search] Admin中，當您新增規則時，請使用&#x200B;**[!UICONTROL Test your rule]**&#x200B;窗格。
- 傳遞HTTP標頭`Magento-Is-Preview: true`。

## 銷售與同義字限制 {#limits}

[!DNL Live Search]會限制您可以設定的規則、同義字和屬性數量。

### 您已達到銷售、同義字或屬性限制 {#limit-reached}

**原因：** [!DNL Live Search]強制預設限制以大規模保護效能，例如每個存放區檢視50個搜尋銷售規則和200個同義字。 其他限制適用於每個規則的手動排名事件、可排序、可篩選和可搜尋屬性，以及多面向值。

**解析度：**&#x200B;如果您的目錄大小或使用案例需要更高的限制，請開啟說明您的目錄和設定的支援票證。 Adobe會評估每個案例增加數量。 請參閱[界限和限制](boundaries-limits.md)。

## 常見問題集 {#faq}

+++我可以結合智慧型排名策略（例如「最多購買」）與手動排序選項嗎？

不適用。 智慧型排名策略無法與一般排序選項結合。

+++

+++我可以建立屬性的手動排序順序（例如先顯示頂級品牌，而非依字母順序）嗎？

不適用。 目前不支援屬性的手動排序順序。

+++

+++我可以在類別頁面上停用[!DNL Live Search]並且只將其用於搜尋頁面嗎？

不適用。 [!DNL Live Search]預設會在啟用時套用類別銷售。 請參閱[類別銷售](category-merch.md)。

+++

+++[!DNL Live Search]是否支援多來源詳細目錄？

是。當`commerce-data-export`的版本是102.2.0或更新版本時，[!DNL Live Search] 4.0.0或更新版本可支援Inventory management （先前稱為多Source詳細目錄或MSI）。 請參閱[發行說明](release-notes.md)。

+++

+++PLP Widget和彈出視窗是否使用相同的資料來源？

不適用。 彈出視窗會直接使用搜尋服務。 PLP Widget使用「目錄店面服務」，可提供更多資料，例如類別名稱和變體資訊，但需付出稍高延遲的代價。 檢視[店面小工具](storefront-widgets.md)。

+++

+++智慧型排名需要多久的時間才能反映新購物者的行為？

智慧型排名訊號（例如&#x200B;*最常購買*&#x200B;和&#x200B;*最常檢視*）取決於購物者活動，這些活動是透過事件收集並每日處理數次的。 在您評估影響之前，請留出數天到數週的代表性流量。

+++

## 更多說明 {#more-help}

如需更多疑難排解，請參閱下列知識庫文章：

- [[!DNL Live Search]目錄未同步](https://experienceleague.adobe.com/zh-hant/docs/commerce-knowledge-base/kb/troubleshooting/miscellaneous/live-search-catalog-data-sync)
- [[!DNL Live Search]儀表板和搜尋結果排名不正確](https://experienceleague.adobe.com/zh-hant/docs/commerce-knowledge-base/kb/troubleshooting/miscellaneous/live-search-dashboard-ranking-incorrect)
- [[!DNL Live Search] Facet未依字母排序](https://experienceleague.adobe.com/zh-hant/docs/commerce-knowledge-base/kb/troubleshooting/miscellaneous/live-search-facets-not-sorted)

如果您需要更多協助，請連絡[Adobe Commerce支援](https://experienceleague.adobe.com/zh-hant/docs/support-resources/adobe-support-tools-guide/adobe-commerce-support/adobe-commerce-help-center-user-guide)。
