---
title: '[!DNL Adobe Commerce as a Cloud Service]發行說明'
description: 瞭解[!DNL Adobe Commerce as a Cloud Service]中的所有最新功能和改進專案。
feature-set: Commerce
feature: App Builder, GraphQL, Integration, Saas
role: Admin, Developer, User, Leader
level: Beginner
badgeSaas: label="僅限SaaS" type="Positive" url="https://experienceleague.adobe.com/zh-hant/docs/commerce/user-guides/product-solutions" tooltip="僅適用於Adobe Commerce as a Cloud Service和Adobe Commerce Optimizer專案（Adobe管理的SaaS基礎結構）。"
exl-id: cf06dec6-8d6b-413e-9977-df88373c188e
nudge: true
autotag-review: '2026-06-18T16:04:15.842Z'
last-update: 2026-08-07T00:00:00.000Z
TQID: 'https://experienceleague.adobe.com/MmwdYWe5Et9m0BvtrVYNK2jiJ3fZBnUe2K6xMdIbMUk'
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
  - id: de2e2e68-c5d7-4efe-be7b-27528698f06b
    internal-label: Commerce as a Cloud Service
feature_v2:
  - id: ba9e5be9-7de1-4f71-a5d2-baead0e425ee
    internal-label: Security
  - id: c1256247-af4b-46d8-9dca-0c654ecfa157
    internal-label: Order Management System
  - id: d1e21356-0064-4f48-9089-16e3f0dbd2a6
    internal-label: Storefront
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
  - id: cc04bd17-78d5-5120-8c3d-1b8a57e49280
    internal-label: Integration
  - id: d3b92bef-63fa-5031-a925-d04d9362d616
    internal-label: Saas
  - id: cc250cf1-34eb-4863-80d0-d170d45ea067
    internal-label: Developer tools
  - id: c32adafa-ed01-4b31-997e-2413013911b0
    internal-label: Integrations
subfeature_v2:
  - id: adedf3b3-e153-47a3-ae73-b5d65067b544
    internal-label: Build system
  - id: a743e5dc-8f37-4b5d-a848-03c32ca30598
    internal-label: App Builder
  - id: e396cff5-f586-484c-89f0-7f1da3308f92
    internal-label: GraphQL
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: f8a45b24-4be7-4f1b-909b-60d06b483a20
    internal-label: Leader
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
  - id: eb30f47f-d87a-400f-8f78-63ce7979ff56
    internal-label: Machine learning
source-git-commit: b0a506bd392994328eb77988beb49add93df482c
workflow-type: tm+mt
source-wordcount: '12686'
ht-degree: 0%
---
# 發行說明

下列發行說明包含[!DNL Adobe Commerce as a Cloud Service]的更新。

>[!NOTE]
>
>如果您正在雲端基礎結構上使用Adobe Commerce內部部署或Adobe Commerce，請參閱[Adobe Commerce發行說明](https://experienceleague.adobe.com/zh-hant/docs/commerce-operations/release/notes/overview)。

## 管理員UI變更

[!DNL Adobe Commerce as a Cloud Service]管理員的運作方式現在與您已使用的其他Adobe產品一樣，具有相同的頂端導覽、產品切換器和組織切換器。 只需登入一次，即可在產品與Commerce執行個體之間無縫切換，不需分別登入Commerce Cloud Manager和每個執行個體。 執行個體切換器以及可搜尋的Commerce導覽可協助您前往需要加速的地方。

每個管理員體驗都有自己的URL。 Commerce Cloud Manager中的執行個體連結預設會使用&#x200B;**[!UICONTROL Admin URL (Unified Shell UI)]**&#x200B;開啟新的Commerce管理體驗。 傳統UI仍受支援，因此您可以在適應新體驗的同時繼續使用熟悉的工作流程。 若要使用傳統UI，請開啟執行個體詳細資訊面板，然後選取&#x200B;**[!UICONTROL Admin URL (Classic UI)]**。 現有的管理員URL和書籤會繼續開啟傳統UI。

進一步瞭解Adobe Unified Experience中的[Commerce Admin](https://experienceleague.adobe.com/zh-hant/docs/commerce-admin/start/admin/admin-unified-experience)。

## 2027年1月 — 發行說#1 {#latest}

[!BADGE 沙箱]{type=Caution tooltip="列出的專案目前僅在沙箱環境中可用。 Adobe會先在沙箱環境中推出新版本，讓您可以在生產環境中使用該版本之前有時間測試即將推出的變更。"}

<!-- [!BADGE Production]{type=Neutral tooltip="The items listed are currently available in Production environments."} -->

以下專案已於2027年1月5日發佈到沙箱環境。

>[!BEGINSHADEBOX]


### 為私人目錄檢視新增您自己的公開金鑰

新的&#x200B;**[!UICONTROL Public Access Keys]**&#x200B;頁面可讓您新增自己的公開金鑰，並將其指派給目錄檢視，這樣您便可以使用在Commerce外部產生和管理的RSA金鑰組來存取[私人目錄檢視](https://experienceleague.adobe.com/zh-hant/docs/commerce/optimizer/setup/restricted-access-keys)。<!-- COMOPT-2946 -->

### 允許願望清單中有無庫存的產品

新的&#x200B;**[!UICONTROL Allow Out-of-Stock Products in Wish Lists]**&#x200B;設定可讓購物者將無庫存產品儲存在願望清單中，而不用將無庫存產品顯示在店面的其他位置。<!-- ACCS-2409 -->

若要啟用此設定，請瀏覽至[!UICONTROL Stores] > [!UICONTROL Settings] > [!UICONTROL Configuration] > [!UICONTROL Customers] > [!UICONTROL Wish List] > [!UICONTROL General Options]，並將&#x200B;**[!UICONTROL Allow Out-of-Stock Products in Wish Lists]**&#x200B;設為&#x200B;**是**。

### 從店面取消選取的訂單專案

新的`cancelOrderItems` GraphQL突變可讓登入的客戶取消他們自己的訂單上選取的專案： <!-- ACCS-2447 -->

這個變動需要您啟用商店的[訂單取消](https://experienceleague.adobe.com/zh-hant/docs/commerce-admin/stores-sales/shopper-tools/cancel-allow)。

### 建立未付商業發票並記錄外部付款

您現在可以在不擷取付款的情況下以&#x200B;**暫緩**&#x200B;狀態建立商業發票，然後在您從Commerce外部收款後記錄付款。<!-- ACCS-2227 -->

* 若要建立未付發票，請在`POST /V1/order/:orderId/invoice`要求中將`deferred_payment`設定為`true`。 此設定會覆寫`capture: true`。

  ```json
  {
    "capture": true,
    "arguments": {
      "extension_attributes": {
        "deferred_payment": true
      }
    }
  }
  ```

* 收取付款後，請傳送不含金額的`POST /V1/invoices/:invoiceId/capture`要求。 Commerce會記錄完整商業發票金額的付款，並更新商業發票、訂單及付款總計，而不需連絡付款提供者。

### 識別順序事件的管理員使用者

事件訂閱現在可以包含進行變更的管理員使用者的使用者名稱和電子郵件。 使用`context_admin_user.get_username`和`context_admin_user.get_email`做為[內容欄位](https://developer.adobe.com/commerce/extensibility/events/context-fields)來源，例如`observer.sales_order_save_after`和`observer.sales_order_status_history_save_after`訂閱中。<!-- ACCS-1889 -->

### 透過GraphQL擷取訂單編輯鏈

`customer.order_chains` GraphQL查詢會傳回客戶的訂單編輯鏈結。 鏈結是原始訂單，且每個訂單都是從中編輯的。<!-- ACCS-2226 -->

`OrderChain`包含下列專案：

* `anchor_number`、`order_count`和`order_numbers`會識別原始訂單，並列出鏈結中的訂單。
* `items`合併鏈中每個訂單的明細行料號，包含訂購數量、開立商業發票、出貨及退款數量。<!-- ACCS-2248 -->
* `current_order_number`和`current_order`傳回鏈結中的最新順序，`original_order`傳回原始順序，`orders`傳回鏈結中的每一個順序，最舊先傳回。<!-- ACCS-2318 -->
* `totals`會傳回鏈結中每個訂單的彙總銷售總計。<!-- ACCS-2226 -->

對於B2B公司使用者，`order_chains`和`chain_totals`遵循與`customer.orders`查詢相同的公司訂單可見性規則。<!-- ACCS-2318, ACCS-2362 -->

>[!IMPORTANT]
>
>此功能預設為停用。 若要啟用此功能，請聯絡您的Adobe Commerce客戶成功經理或建立支援票證。

### 透過REST儲存其他退貨原因

`POST /V1/returns`和`PUT /V1/returns/:id` REST端點現在接受並傳回專案上的`reason_other`。 此欄位儲存當專案原因為&#x200B;**Other**&#x200B;時說明傳回的文字。<!-- ACCS-2348 -->

### 將購物者傳送至AI代理的正確登入頁面

[!DNL Commerce Shopper MCP Server]現在會收到每個商店檢視的登入URL，因此AI代理程式會將購物者傳送至其帳戶所在網站的登入頁面。 請參閱[設定店面設定](/help/shopper-mcp/authentication.md#storefront-settings)。<!-- AGENTCOM-2780 -->

### 設定核取方塊和多選束選項的使用者定義數量

在[!DNL Commerce Admin]中，您現在可以在&#x200B;**[!UICONTROL Checkbox]**&#x200B;與&#x200B;**[!UICONTROL Multiple Select]**&#x200B;組合選項中選取&#x200B;**[!UICONTROL User Defined]**&#x200B;以進行選取。 然後，當購物者將套件組合新增至購物車且有`addProductsToCart`個GraphQL突變時，可以設定每個選定產品的數量。<!-- ACCS-2500 -->

>[!IMPORTANT]
>
>此功能預設為停用。 若要啟用此功能，請聯絡您的Adobe Commerce客戶成功經理或建立支援票證。

### 在管理網格中顯示銷退折讓單自訂屬性

[!DNL Admin UI SDK]應用程式現在可以使用[銷退折讓單自訂屬性格線欄](https://developer.adobe.com/commerce/extensibility/admin-ui-sdk/extension-points/v2/credit-memo/custom-attribute-grid-columns)，在銷退折讓單格線中顯示銷退折讓單自訂屬性。<!-- ACCS-2157 -->

篩選這些欄需要銷退折讓單自訂屬性篩選，預設為停用。 若要啟用此功能，請聯絡您的Adobe Commerce客戶成功經理或建立支援票證。

### 訂閱電子報訂閱事件

您現在可以訂閱`observer.newsletter_subscriber_save_after`事件以接收Newsletter訂閱者變更。 事件承載包括`subscriber_id`、`store_id`、`customer_id`、`subscriber_email`、`subscriber_status`和`change_status_at`。<!-- ACCS-2186 -->

事件裝載中的敏感值（例如密碼和權杖）與雲端基礎結構及內部部署上的[!DNL Adobe Commerce]一樣，都使用[遮罩](https://developer.adobe.com/commerce/extensibility/events/module-development#mask-sensitive-data-in-event-payloads)。

### 切換管理員訂單的購物車貨幣

新的`PUT /V1/carts/:cartId/currency` Admin REST端點會將購物車切換為商店允許的其他貨幣，例如Admin **[!UICONTROL Create New Order]**&#x200B;頁面上的貨幣選擇器。<!-- ACCS-2316 -->

```json
{
  "currencyCode": "EUR"
}
```

### 更新訂單專案自訂屬性

新的`POST /V1/orders/items/:itemId/customAttributes` REST端點在現有訂單專案上新增、更新或移除自訂屬性。<!-- ACCS-2304 -->

* 傳送`customAttributes`陣列中的屬性。 屬性與`attribute_code`相符，而且未包含在要求中的屬性會保留。
* 傳送空白值以移除屬性。

### 增強功能和錯誤修正

此版本中包括下列選取的增強功能、最佳化和錯誤修正：

* `ProductReview` GraphQL型別現在包含`product_sku`、`product_name`和`product_url_key`。<!-- ACCS-2291 -->

* 當已停用商店的補貨或價格警示時，`subscribeProductAlertStock`和`subscribeProductAlertPrice` GraphQL變動現在會傳回錯誤。<!-- ACCS-2450 -->

* 改善傳回許多訂單或專案的GraphQL訂單查詢效能，例如`customer.orders`和`guestOrder`。<!-- ACCS-2531 -->

* 修正儲存包含特殊字元的網站、商店和商店檢視名稱的問題。<!-- ACCS-2558 -->

* 現在，當產品未指派給任何網站時，透過REST API將產品新增到購物車會失敗。

* 修正變更存放區根類別傳回錯誤的問題。<!-- PR #2196 (no ticket) -->

* 修正儲存包含許多選項和選擇的套件組合產品失敗的問題。<!-- ACCS-2553 -->

* 修正刪除可設定產品時，購物車可能會留下隱藏專案以及錯誤數量和總計，進而封鎖結帳的問題。<!-- ACCS-2585, AC-20513 -->

* 改善刪除可協商報價中的產品的功能。<!-- ACCS-2585, AC-20514 -->

{{accs-release}}

>[!ENDSHADEBOX]

## 2026年12月 — 發行說#2

<!-- [!BADGE Sandbox]{type=Caution tooltip="The items listed are currently only available in Sandbox environments. Adobe makes new releases available in Sandbox environments first to provide time to test upcoming changes before the release is available on Production environments."} -->

[!BADGE 生產]{type=Neutral tooltip="列出的專案目前可在生產環境中使用。"}

以下專案已於2026年12月8日發佈到生產環境。

>[!BEGINSHADEBOX]

### 附加PDF檔案至自訂電子郵件

[`POST /V1/custom-email/send`](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/custom-email#attach-files-to-an-email) REST端點現在接受選用的`attachments`陣列，可讓您以電子郵件傳送檔案，例如傳回標籤。<!-- ACCS-2224 -->

1. 上傳具有[預先簽署的上傳端點](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/s3-uploads)的檔案，將`mediaResourceType`設定為`CUSTOM_EMAIL_ATTACHMENT`。
1. 以選擇性的`filename`傳送上傳在`attachments`陣列中傳回的`key`給收件者。

### 取消選取的訂單專案

新的[`POST /V1/orders/:orderId/cancel-items`](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/order-management#cancel-selected-order-items) REST端點會取消選取的訂單專案，而不會影響其餘的訂單。<!-- ACCS-2379, ACCS-2380 -->

取消選取的專案不會作廢付款或觸發整張訂單取消Webhook。

### 識別Webhook中未儲存的購物車專案

處理序外[總計收集器](https://developer.adobe.com/commerce/extensibility/starter-kit/checkout/totals-collector-development-considerations#identify-cart-items)與[稅捐收集](https://developer.adobe.com/commerce/extensibility/starter-kit/checkout/tax-use-cases#identify-cart-items) Webhook現在會使用新增至[Adobe Commerce Webhooks 1.23.0](https://developer.adobe.com/commerce/extensibility/webhooks/release-notes)的購物車行索引鍵，因此應用程式可以在儲存購物車專案之前先處理購物車專案：

* 總計收集器webhook裝載（折扣、自訂費用和專案價格）包含每個購物車專案的`line_key`和`parent_line_key`。
* 稅捐徵收webhook裝載之`oopQuote.items`中的產品線包含相符購物車專案的`line_key`。<!-- CEXT-7102, ACCS-2275 -->
* 在料號價格與折扣回應中，依據其`line_key`參考未儲存的料號。 在`price_updates`專案中使用`line_key`而非`item_id`，或在`discount_item_id_array`中使用清單行索引鍵。
* 處理序外總計收集器webhook裝載中的購物車專案現在包含`is_virtual`，其中包含未儲存的專案。<!-- ACCS-2383 -->

### 將運費標示為無法使用

`plugin.magento.out_of_process_shipping_methods.api.shipping_rate_repository.get_rates` webhook回應現在可以包含速率的`error_message`。 店面顯示電信業者有訊息和`available: false`。 電信業者的其他費率仍可使用。 若要隱藏不含訊息的比率，請繼續使用`remove: true`。<!-- ACCS-2359 -->

### 線上退款處理外付款

當您從商業發票建立銷退折讓單時，處理外付款方式現在可以顯示&#x200B;**[!UICONTROL Refund Online]**&#x200B;按鈕。 若要針對付款方式顯示它，請新增`{"key": "allow_online_refunds", "value": "true"}`至付款方式的`custom_config`。<!-- ACCS-2200 -->

新的同步`plugin.magento.out_of_process_payment_methods.api.refund_request.execute` webhook會在Commerce儲存銷退折讓單之前，將退款詳細資料傳送至您的付款應用程式，包括退款是線上還是離線。 您的應用程式可以拒絕退款，或傳回Commerce新增至銷退折讓單作為內部註解的`comment`。 請參閱[處理中的付款退款](https://developer.adobe.com/commerce/extensibility/webhooks/use-cases/oope-refunds)。

### 擷取用於建立管理員訂單的比較產品

新的[管理員REST端點](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/customer-compare-lists)會傳回客戶比較的產品，因此使用[!DNL Admin UI SDK]建立的自訂「建立訂單」頁面可將其新增至購物車。

* `GET /V1/customers/:customerId/compare-list/items`會傳回客戶比較清單中的產品。<!-- ACCS-2331 -->

* `GET /V1/customers/:customerId/recently-compared/items`會傳回客戶最近比較的產品。<!-- ACCS-2332 -->

`createCompareList`、`addProductsToCompareList`和`assignCompareListToCustomer` GraphQL變動現在會記錄登入客戶最近比較過的產品，因此這些產品也會出現在管理員建立順序中。<!-- ACCS-2333 -->

此功能需要您[啟用報表](https://experienceleague.adobe.com/zh-hant/docs/commerce-admin/config/general/reports)。 導覽至「[!UICONTROL Stores] > [!UICONTROL Configuration] > [!UICONTROL General] > [!UICONTROL Reports] > [!UICONTROL General Options]」並檢查下列設定：

* 將&#x200B;**[!UICONTROL Enable Reports]**&#x200B;設為&#x200B;**[!UICONTROL Yes]**
* 將&#x200B;**[!UICONTROL Enable "Add Product To Compare List" Report]**&#x200B;設為&#x200B;**[!UICONTROL Yes]**

### 設定個別優惠券的到期日

使用特定優惠券的購物車價格規則現在可以為每個優惠券代碼設定[到期日](https://experienceleague.adobe.com/zh-hant/docs/commerce-admin/marketing/promotions/cart-rules/price-rules-cart-coupon#coupon-expiration-dates)。<!-- CCSAAS-5883 -->

若要使用抵用券到期日，請開啟購物車價格規則中的&#x200B;**[!UICONTROL Use individual coupon expiration dates]**。 此選項適用於未自動產生優惠券代碼的[!UICONTROL Specific Coupon]規則。

### 增強功能和錯誤修正

此版本中包括下列選取的增強功能、最佳化和錯誤修正：

* 公司地址REST API現在會在`GET`回應中傳回`is_default`，並在您建立或更新地址時接受它。<!-- USF-4552 -->

* `addProductsToRequisitionList` GraphQL突變現在會在新增產品之前確認請購單清單屬於客戶。<!-- CCSAAS-5854 -->

* 修正B2B公司REST API在傳回成功回應時截斷公司名稱和街道地址的問題。 公司名稱現在支援最多255個字元。<!-- CCSAAS-5581 -->

* 修正透過REST API移動類別時傳回成功，但未將類別置於正確位置的問題。<!-- ACCS-2203 -->

* 修正位址驗證錯誤（包括位址驗證Webhook傳回的錯誤）被通用「位址無法儲存」訊息取代的問題。<!-- CEXT-7068 -->

* 修正`company.addresses.items.custom_attributes`在GraphQL回應中傳回空白陣列的問題。<!-- USF-4541 -->

* 修正新建立公司的「預設使用者」角色未包含檢視公司地址的許可權的問題。<!-- USF-4556 -->

* 修正管理員使用者結束賣家協助的購買工作階段後，客戶無法登入的問題。<!-- USF-4160 -->

* 修正後補庫存和價格警示電子郵件中的產品連結可能使用錯誤URL的問題。<!-- ACCS-2347 -->

* 修正在[!DNL Commerce Admin]中編輯或刪除webhook可能失敗的問題。<!-- CEXT-6965 -->

{{accs-release}}

>[!ENDSHADEBOX]

## 2026年12月 — 發行說#1

<!-- [!BADGE Sandbox]{type=Caution tooltip="The items listed are currently only available in Sandbox environments. Adobe makes new releases available in Sandbox environments first to provide time to test upcoming changes before the release is available on Production environments."} -->

[!BADGE 生產]{type=Neutral tooltip="列出的專案目前可在生產環境中使用。"}

以下專案已於2026年12月2日發佈到生產環境。

>[!BEGINSHADEBOX]

### 傳送自訂電子郵件的復本

[`POST /V1/custom-email/send`](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/custom-email/) REST端點現在接受選用的`ccEmails`和`bccEmails`陣列，以將電子郵件的復本傳送給其他收件者。<!-- ACCS-2225 -->

### 透過REST指派存貨來源

下列新的管理員REST端點提供[來源指派](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/inventory-source-nomination)和可用性功能： <!-- ACCS-1884 -->

* `GET /V1/carts/:cartId/nominated-sources`和`PUT /V1/carts/:cartId/nominated-sources`讀取並設定每個購物車專案指派的詳細目錄來源。
* `GET /V1/inventory/source-availability`傳回存放區的每個來源可用性。
* `GET /V1/inventory/stock-availability`傳回商店的庫存層次可銷售數量。

### 重設自訂購物車專案價格

您現在可以從購物車專案移除[自訂價格](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/cart-custom-price)，而不需要刪除並重新新增該專案。 在`PUT /V1/carts/:cartId/items/:itemId`要求中將`reset_custom_price`延伸屬性設定為`true`。<!-- ACCS-2189 -->

```json
{
  "cartItem": {
    "item_id": 8,
    "quote_id": "17",
    "sku": "hat",
    "qty": 1,
    "extension_attributes": { "reset_custom_price": true }
  }
}
```

### 從折扣中排除購物車專案

您現在可以在`POST /V1/carts/:quoteId/items`和`PUT /V1/carts/:cartId/items/:itemId`要求中，將`apply_discounts`擴充功能屬性設為`false`，以從購物車價格規則折扣中排除個別購物車專案。<!-- ACCS-2190 -->

### 擷取客戶希望清單

下列新的REST端點可讓您擷取[客戶願望清單](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/customer-wishlists)： <!-- ACCS-2330 -->

* `GET /V1/customers/:customerId/wishlists`會傳回客戶的願望清單。
* `GET /V1/customers/:customerId/wishlists/:wishlistId/items`會傳回希望清單中的專案及其儲存的產品選項。

### 稅捐自訂費用

`plugin.magento.out_of_process_totals_collector.api.get_total_modifications.custom_fees` webhook傳回的自訂費用現在會以代碼為`oope_custom_fee_<fee code>`的專案形式傳送至`plugin.magento.out_of_process_tax_management.api.oop_tax_collection.collect_taxes` webhook，以供課稅之用。<!-- ACCS-2274 -->

### 在「管理員」中搜尋事件和Webhook

[!DNL Commerce Admin]中的&#x200B;**[!UICONTROL Events List]** ([!UICONTROL System] > [!UICONTROL Events] > [!UICONTROL Events List])和&#x200B;**[!UICONTROL Webhooks List]** ([!UICONTROL System] > [!UICONTROL Webhooks] > [!UICONTROL Webhooks List])頁面具有重新設計、可搜尋的版面。 您可以依模組、事件或webhook名稱來搜尋，選取專案以在清單旁的窗格中檢視其裝載結構描述（欄位名稱和型別），並以JSON格式複製結構描述。<!-- CEXT-6999 -->

### 在店面註冊期間套用公司通訊錄設定

[`createCompany` GraphQL突變](https://developer.adobe.com/commerce/webapi/graphql/schema/b2b/company/mutations/create#create-a-company-with-address-book-settings)現在接受選用的`config`輸入，此輸入會在公司建立時套用公司通訊錄設定（`address_book_enabled`和`custom_shipping_address_enabled`）。<!-- USF-4527 -->

此選項預設為停用。 若要啟用此功能，請瀏覽至[!UICONTROL Stores] > [!UICONTROL Settings] > [!UICONTROL Configuration] > [!UICONTROL Customers] > [!UICONTROL Company Configuration] > [!UICONTROL General]，並將&#x200B;**[!UICONTROL Allow Company Configuration on Storefront Registration]**&#x200B;設為&#x200B;**是**。 此欄位僅在&#x200B;**[!UICONTROL Allow Company Registration from the Storefront]**&#x200B;設定為&#x200B;**是**&#x200B;時顯示。

### 增強功能和錯誤修正

此版本中包括下列選取的增強功能、最佳化和錯誤修正：

* 可選的設定可減少對`collect_taxes` webhook的重複呼叫。 請聯絡您的Adobe Commerce客戶成功案例經理以啟用它。

* `collect_taxes` webhook裝載現在包含每個專案的`is_virtual`，以及動態價格套裝的子專案的`parent_code`。<!-- CEXT-7035, CEXT-7049 -->

* 修正`addProductsToCart` GraphQL突變可能傳回新專案原始價格，而非webhook傳回的專案價格的問題。<!-- CEXT-7019 -->

* 修正`plugin.magento.out_of_process_shipping_methods.api.shipping_rate_repository.get_rates` webhook未移除程式外出運送業者所提供費率的問題。<!-- ACCS-2251 -->

* 修正使用自訂屬性時，未透過REST儲存`observer.rma_save_before` webhook變更的問題。<!-- CCSAAS-5728 -->

* 修正管理員在建立可轉讓報價後傳回404錯誤的問題。<!-- CCSAAS-5864 -->

{{accs-release}}

>[!ENDSHADEBOX]

## 2026年11月 — 發行說#2

<!-- [!BADGE Sandbox]{type=Caution tooltip="The items listed are currently only available in Sandbox environments. Adobe makes new releases available in Sandbox environments first to provide time to test upcoming changes before the release is available on Production environments."} -->

[!BADGE 生產]{type=Neutral tooltip="列出的專案目前可在生產環境中使用。"}

以下專案已於2026年11月18日發佈到生產環境。

>[!BEGINSHADEBOX]

### 產品評論

[產品評論](https://experienceleague.adobe.com/zh-hant/docs/commerce-admin/marketing/merchandising/product-reviews/product-reviews)現在可供[!DNL Adobe Commerce as a Cloud Service]使用。<!-- ACCS-2277, ACCS-432 -->

產品評論預設為停用。 若要啟用稽核，請瀏覽至「[!UICONTROL Stores] > [!UICONTROL Configuration] > [!UICONTROL Catalog] > [!UICONTROL Catalog] > [!UICONTROL Product Reviews]」，清除「[!UICONTROL Use System Value]」核取方塊並將「[!UICONTROL Enabled]」設為「**是**」。

使用[`reviews`](https://developer.adobe.com/commerce/webapi/graphql/schema/products/queries/reviews) GraphQL查詢來擷取稽核，使用[`createProductReview`](https://developer.adobe.com/commerce/webapi/graphql/schema/products/mutations/create-review)變異來建立稽核。

### 自訂屬性

此發行版本引進了幾個新的REST和GraphQL功能，用於處理自訂屬性：

* **銷退折讓單**
  * `GET /V1/creditmemos` REST端點現在可以依自訂屬性值篩選銷退折讓單。 在搜尋條件中使用`custom_attributes.<code>`欄位名稱，例如`searchCriteria[filter_groups][0][filters][0][field]=custom_attributes.is_appeasement`。<!-- ACCS-2158, ACCS-1915, ACCS-2159, ACCS-2221 -->

  >[!IMPORTANT]
  >
  >此功能預設為停用。 若要啟用此功能，請聯絡您的Adobe Commerce客戶成功經理或建立支援票證。

* **個訂單**
  * 新的`POST /V1/orders/:orderId/customAttributes` REST端點新增或更新現有訂單的自訂屬性。<!-- ACCS-2137 -->
* **傳回**
  * 除了退貨專案外，退貨商品授權(RMA)現在還支援退貨本身的自訂屬性。<!-- CEXT-6925 -->
    * `/V1/returns` REST端點儲存並在傳回時傳回`custom_attributes`。
    * GraphQL `Return`型別包含`custom_attributes`欄位。
  * 當傳回有`return_address`自訂屬性時，Commerce會使用該位址，而非設定的傳回位址。 您可以透過`/V1/returns` REST端點或`observer.rma_save_before` webhook設定此屬性。<!-- ACCS-2184 -->

### 增強功能和錯誤修正

此版本中包括下列選取的增強功能、最佳化和錯誤修正：

* 修正透過`PUT /V1/system/config` REST端點儲存[!DNL AEM Assets]整合設定時未同步產品影像的問題。<!-- ACCS-2282 -->

* 修正啟用多個存貨來源時，「免費禮品車」價格規則中的禮品SKU選擇器未開啟的問題。<!-- ACCS-2208 -->

* 修正產品從公司的共用目錄移除時，B2B購買者無法傳回店面中已出貨專案的問題。<!-- ACCS-2283, AC-19727 -->

* 修正客戶收到額外「您已連結至公司」電子郵件的問題。<!-- ACCS-2292, ACCS-856 -->

* 可協商的報價和報價範本現在包含`created_by`個GraphQL欄位，其中包含賣家名稱及買家名稱。<!-- USF-4511 -->

* 修正`POST /V1/customers` REST端點傳回400錯誤的問題。<!-- CCSAAS-5786 -->

* 儲存客戶時，不再重新儲存未變更的地址。<!-- CCSAAS-5599 -->

* 修正關閉[!UICONTROL Manage Stock]之相同產品的同時訂購可能失敗的問題。<!-- CCSAAS-5778, ACP2E-5457 -->

* 修正當您退款全部剩餘已開立商業發票數量時，`POST /V1/invoice/:invoiceId/refund` REST端點傳回錯誤的問題。<!-- CCSAAS-5794, AC-16056 -->

* 改善`GET /V1/products` REST端點的效能。<!-- CCSAAS-4664 -->

* 產品CSV匯入現在支援結尾不是副檔名的影像URL。<!-- CCSAAS-5605 -->

{{accs-release}}

>[!ENDSHADEBOX]

## 2026年11月 — 發行說#1

<!-- [!BADGE Sandbox]{type=Caution tooltip="The items listed are currently only available in Sandbox environments. Adobe makes new releases available in Sandbox environments first to provide time to test upcoming changes before the release is available on Production environments."} -->

[!BADGE 生產]{type=Neutral tooltip="列出的專案目前可在生產環境中使用。"}

以下專案已於2026年11月10日發佈到生產環境。

>[!BEGINSHADEBOX]

### 將產品新增到購物車時套用自訂屬性

您現在可以在`CartItemInput.custom_attributes`欄位中指定索引鍵/值配對陣列，將自訂屬性套用至具有[`addProductsToCart`突變](https://developer.adobe.com/commerce/webapi/graphql/schema/cart/mutations/add-products)的購物車專案。<!-- ACCS-1980 -->

### 變更退貨專案屬性

新的`observer.rma_save_before` [webhook](https://developer.adobe.com/commerce/extensibility/webhooks/)可讓您在儲存傳回之前讀取傳回及其專案，然後修改屬性值。<!-- ACCS-2062 -->

* 裝載包含儲存建立或編輯專案時的傳回專案，例如在[!DNL Commerce Admin]中建立傳回專案、透過REST或透過`requestReturn` GraphQL變異建立傳回專案。
* webhook會在儲存傳回內容時執行。 如果必要的webhook失敗，則不會儲存傳回。

### 從出貨排除料號

新的`plugin.magento.out_of_process_shipping_methods.api.shipment_item_filter.filter` [webhook](https://developer.adobe.com/commerce/extensibility/webhooks/)可讓您從新出貨中排除訂單專案，例如第三方履行的專案。<!-- ACCS-2088 -->

### 包含送貨地址

透過`POST /V1/orders`和`PUT /V1/orders/create` REST端點建立的新非虛擬訂單現在需要[送貨地址](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/order-management#shipping-address-requirement-for-new-orders)。 沒有送貨地址的要求會傳回HTTP 400錯誤。 此變更可防止沒有出貨資訊的訂單造成訂單電子郵件失敗。<!-- CCSAAS-5351 -->

若要建立沒有出貨地址的訂單，請執行下列步驟：

* 當訂單僅包含數位產品時，將`is_virtual`設為`1`。
* 使用`PUT /V1/carts/:cartId/order`端點從購物車下訂單。

### 擷取[!DNL AEM Assets]類別影像

`CategoryInterface`和`CategoryTree` GraphQL型別現在包含傳回從[!DNL AEM Assets]指派的類別影像的[`asset_role_image`](https://developer.adobe.com/commerce/webapi/graphql/schema/products/interfaces/category#aem-assets-category-images)欄位。<!-- ACCS-2180 -->

### 擷取客戶商店信用餘額

新的[`GET /V1/customers/:customerId/balance`](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/store-credit#retrieve-a-customers-store-credit-balance) REST端點傳回客戶的存放區信用餘額。 此端點需要[!UICONTROL Manage Store Credit Balances]許可權。<!-- CCSAAS-5274 -->

### 擷取商業發票專案資料列總計

[`InvoiceItemInterface`](https://developer.adobe.com/commerce/webapi/graphql/schema/orders/interfaces/invoice-item#invoice-item-row-totals) GraphQL型別現在包含`row_total`欄位，可傳回商業發票專案的已儲存列小計。<!-- USF-4460 -->

### 增強功能和錯誤修正

此版本中包括下列選取的增強功能、最佳化和錯誤修正：

* 修正在GraphQL產品查詢中傳回[!DNL AEM Assets]個產品影像卻無影像角色的問題。 若要還原在此修正前匯出的產品的影像角色，[重新同步產品資料摘要](https://experienceleague.adobe.com/zh-hant/docs/commerce-admin/systems/data-transfer/data-sync/data-feed-sync-status#manage-failed-exports)。<!-- ACCS-2180 -->

* 修正當訂單專案也有自訂選項時，GraphQL訂單回應中`selected_options`缺少可設定的產品選項（例如顏色或大小）的問題。<!-- CCSAAS-5722 -->

* 修正網站上的「公司通訊錄」規則套用至公司使用者，但公司已停用的問題。<!-- ACCS-2138 -->

* 修正當您編輯具有已修改送貨地址的訂單時，`POST /V1/orders/:orderId/edit/start` REST端點傳回404錯誤的問題。<!-- ACCS-2220 -->

* 修正傳送包含空值的選擇性傳回專案自訂屬性時，`requestReturn` GraphQL突變失敗的問題。<!-- CCSAAS-5628 -->

* 修正在[!UICONTROL Update attributes]整批動作後刪除產品時，庫存處理可能停止的問題。<!-- CCSAAS-5713 -->

* 修正放棄的購物車提醒電子郵件可能傳送其他提醒電子郵件的問題。<!-- CCSAAS-5707 -->

* 修正未傳送價格及庫存補充警示電子郵件的問題。<!-- ACCS-2268 -->

* 修正`plugin.magento.out_of_process_tax_management.api.oop_tax_collection.collect_taxes` webhook可能省略`custom_attributes`的問題。<!-- CEXT-6870, CEXT-6959 -->

* 修正使用處理序外總計收集器時，`addProductsToCart` GraphQL突變可能傳回錯誤的問題。<!-- ACCS-2263, CEXT-6986 -->

* 修正GraphQL購物車查詢與變動在購物車中刪除可設定產品後可能傳回錯誤的問題。<!-- CCSAAS-5721 -->

* 修正儲存或擷取具有許多已儲存地址的客戶時可能逾時的問題。<!-- CCSAAS-5599 -->

{{accs-release}}

>[!ENDSHADEBOX]

## 2026年10月 — 發行說#3

<!-- [!BADGE Sandbox]{type=Caution tooltip="The items listed are currently only available in Sandbox environments. Adobe makes new releases available in Sandbox environments first to provide time to test upcoming changes before the release is available on Production environments."} -->

[!BADGE 生產]{type=Neutral tooltip="列出的專案目前可在生產環境中使用。"}

以下專案已於2026年10月28日發佈到生產環境。

>[!BEGINSHADEBOX]

### 新增自訂變數以排序評論電子郵件

`observer.email_order_comment_set_template_vars_before` [webhook](https://developer.adobe.com/commerce/extensibility/webhooks/)現已可用。 在轉譯電子郵件之前，使用它來新增或變更訂單註解電子郵件中的範本變數。<!-- ACCS-2087 -->

### 商店信用退款

[`POST /V1/creditmemo/refund` REST端點](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/store-credit)現在接受選用的`extension_attributes.refund_to_store_credit_amount`欄位，此欄位會將所有或部分銷退折讓單退款給客戶的商店銷退折讓。<!-- ACCS-2068 -->

兩個[新管理員角色許可權](https://experienceleague.adobe.com/zh-hant/docs/commerce-admin/customers/customer-accounts/store-credit/store-credit-using#store-credit-role-resources)儲存點數的控制項存取權： <!-- ACCS-1961 -->

* [!UICONTROL Customers] > [!UICONTROL All Customers] > [!UICONTROL Manage Store Credit Balances]
* [!UICONTROL Sales] > [!UICONTROL Operations] > [!UICONTROL Orders] > [!UICONTROL Actions] > [!UICONTROL Create] > [!UICONTROL Can Spend Store Credit]

### 傳送異動電子郵件

您現在可以在[!DNL Adobe I/O Events]中訂閱下列事件，並使用[!DNL App Builder]從協力廠商電子郵件平台傳送交易式電子郵件： <!-- ACCS-1929 -->

* `observer.company_customer_assign_email_send_after` — 已傳送客戶公司指派電子郵件。 裝載包含公司和客戶詳細資料。
* `plugin.inventory_in_store_pickup_sales_api.api.notify_orders_are_ready_for_pickup.execute` — 訂單已標示為準備好在店內取貨。
* `plugin.purchase_order.api.purchase_order_management.reject_purchase_order` — 已拒絕採購單。

<!-- Not including AGENTCOM-2023 (epic incomplete)  -->

### 增強功能和錯誤修正

此版本中包括下列選取的增強功能、最佳化和錯誤修正：

* 修正新訂單、商業發票及出貨在[!DNL Commerce Admin]銷售網格中顯示所需時間較長的問題。<!-- ACCS-2122 -->

* 修正儲存產品時，相關產品的可銷售數量可能設為0的問題。<!-- ACCS-2139 -->

* 修正沒有類別指派的產品可能透過GraphQL加入購物車而沒有適當類別許可權的問題。<!-- CCSAAS-5560 -->

* 修正移動類別可能建立重複類別的問題。<!-- MDEE-1473 -->

* 修正`/V1/products/external-media` REST端點失敗的問題。<!-- ACCS-1776 -->

* 修正`credit_comment`欄位非空白時，`PUT /V1/companyCredits/:id` REST端點傳回400錯誤的問題。 註解現在已儲存。<!-- ACCS-2141 -->

* PHP淘汰、通知和警告不再導致請求失敗。 這些訊息會記錄下來，要求會完成。<!-- CCSAAS-5602 -->

{{accs-release}}

>[!ENDSHADEBOX]

## 2026年10月 — 發行說#2

<!-- [!BADGE Sandbox]{type=Caution tooltip="The items listed are currently only available in Sandbox environments. Adobe makes new releases available in Sandbox environments first to provide time to test upcoming changes before the release is available on Production environments."} -->

[!BADGE 生產]{type=Neutral tooltip="列出的專案目前可在生產環境中使用。"}

以下專案已於2026年10月20日發佈到生產環境。

>[!BEGINSHADEBOX]

<!-- CCSAAS-5510, ACCS-1756, ACCS-432, MDEE-1415, PAY-6085 not included due to pending epics and other dependencies -->

### 管理自訂國家/地區

新的[REST API端點](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/custom-regions)可讓整合針對預設區域資料未涵蓋的國家/地區，管理自訂區域，例如州或省。

無法變更或移除預設（系統）區域。 這些端點需要[!UICONTROL Manage Country Regions]許可權。<!-- ACCS-1937 -->

* `GET /V1/directory/countries/:countryId/regions` — 列出並搜尋國家/地區的區域。
* `POST /V1/directory/countries/:countryId/regions` — 在單一請求中建立最多500個自訂區域。 如果有任何區域驗證失敗，則不會建立任何區域。
* `PUT /V1/directory/countries/:countryId/regions/:regionId` — 更新自訂區域。
* `DELETE /V1/directory/countries/:countryId/regions/:regionId` — 刪除自訂區域。

### 訂閱客戶地址事件

整合現在可以透過[!DNL Adobe I/O Events]訂閱下列事件，以同步處理已註冊客戶通訊錄的變更。 來賓簽出位址不會觸發這些事件。<!-- ACCS-2095 -->

* `observer.customer_address_delete_commit_after` — 已刪除客戶地址。
* `observer.customer_address_save_commit_after` — 已建立或更新客戶地址。

### 驗證已上傳和匯入的檔案

您現在可以在要求預先簽署的上傳URL時，提供選用的SHA-256檢查加總。 上傳檔案時，在`x-amz-checksum-sha256`標頭中傳送相同的值。<!-- ACCS-1464 -->

* GraphQL — 指定`checksum_sha256`欄位作為[`initiateUpload`突變](https://developer.adobe.com/commerce/webapi/graphql/schema/uploads/mutations/initiate-upload#checksum-validation)的輸入。
* REST — 將新的[`POST /V1/media/initiate-upload-with-checksum`](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/s3-uploads#initiate-the-upload-with-a-checksum)端點與`checksumSha256`欄位搭配使用。

### 檢視訂單編輯鏈結中的訂單總計

`Customer` GraphQL型別現在包含`chain_totals(filter: CustomerChainTotalsFilterInput)`欄位，此欄位會傳回訂單編輯鏈中每個訂單的彙總總計。 在具有`original_number`的鏈結中依任何訂單編號篩選。 僅支援`eq`條件。 此欄位使用與`original_number`訂單篩選相同的功能標幟，預設為停用。<!-- ACCS-1443 -->

[!DNL Commerce Admin]也可以在[!UICONTROL Order Chains]格線([!UICONTROL Sales] > [!UICONTROL Operations] > [!UICONTROL Order Chains])的訂單編輯鏈結，以及在訂單鏈結詳細資料檢視上的[!UICONTROL Order Chain Totals]摘要中顯示合併的總計。

若要啟用這些欄位，請聯絡您的Adobe Commerce客戶成功經理或建立支援票證。

### 檢查庫存層級的可用性

新的[`stockAvailability(skus: [String!]!)`](https://developer.adobe.com/commerce/webapi/graphql/schema/inventory-sources/queries/stock-availability) GraphQL查詢傳回最多100個SKU的庫存層級可用性。<!-- ACCS-2079 -->

>[!IMPORTANT]
>
>此版本包含對[`sourceAvailability`](https://developer.adobe.com/commerce/webapi/graphql/schema/inventory-sources/queries/source-availability) GraphQL查詢的變更。
>
>* 已從`sourceAvailability`移除`is_saleable`和`backorder_message`欄位。 請改為從`stockAvailability`查詢中要求它們。

### 產品摘要存貨與數量

產品摘要現在會透過`ac_inventory`自訂產品屬性，以及透過`ac_tax_class`和`ac_attribute_set`自訂產品屬性設定的稅捐類別和屬性，匯出存貨和購物車數量設定。<!-- ACCS-1981, MDEE-1129 -->

<!-- needs link pending COMDOX-1862 -->

由於這些外部端點已變更，您需要[手動](https://experienceleague.adobe.com/zh-hant/docs/commerce-admin/systems/data-transfer/data-sync/data-feed-sync-status#manage-failed-exports)重新同步資料摘要。


### 增強功能和錯誤修正

此版本中包括下列選取的增強功能、最佳化和錯誤修正：

* 修正[!DNL AEM Assets]為視覺效果擁有者時，GraphQL中未傳回類別影像的問題。<!-- ACCS-1943 -->

* 修正使用[!DNL AEM Assets]時，建立類別可能傳回錯誤的問題。<!-- CCSAAS-5562 -->

* 修正贈品登入共用電子郵件無法傳送的問題。<!-- CCSAAS-5312 -->

* 修正`placeOrder` GraphQL突變在要求出貨稅捐標題時可能傳回錯誤的問題。<!-- CCSAAS-5569 -->

* 修正屬性選項含有已刪除商店的標籤或沒有標籤時，產品摘要同步可能停止的問題。<!-- ACCS-2097 -->

* 修正付款授權後，從透過`PUT /V1/carts/:cartId/order`建立的購物車下訂單可能失敗的問題。<!-- ACCS-2091, PAY-6857 -->

* 修正在[!DNL Commerce Admin]中從客戶的購物車建立訂單時，可能會變更付款授權總計並從客戶的店面購物車移除地址的問題。<!-- ACCS-2100 -->

* 從相同購物車下訂單時，透過REST API套用或移除送貨折扣，現在會傳回可重試的錯誤。<!-- ACCS-2077 -->

* 產品儲存事件（`observer.catalog_product_save_commit_after`和`observer.catalog_product_save_after`）現在包含新增、更新或移除產品連結時的最新相關、追加銷售和交叉銷售產品。<!-- ACCS-2049 -->

* `/V1/returns` REST端點現在會儲存並傳回自訂屬性。<!-- CCSAAS-5588 -->

* 修正`CartAddressInput` GraphQL輸入中需要`telephone`欄位的問題，此問題可能會阻止在結帳時顯示送貨方法。<!-- ACCS-1944 -->

* 修正日期範圍的特殊價格使用預設時區而非網站時區匯出的問題。<!-- ACCS-2101 -->

* 修正透過GraphQL下訂單時，運費與稅金無法正確互動的問題。<!-- ACCS-1995 -->

* 修正了在網站範圍啟用[!UICONTROL Company]和[!UICONTROL Shared Catalog]失敗的問題。<!-- ACCS-1999 -->

* 修正子產品可設定屬性的值為空白時，部分可設定產品停止同步至目錄的問題。<!-- ACCS-2107 -->

* 修正當專案的狀況、解決方式或原因未設定時，可能會傳送[!UICONTROL New Return]封電子郵件，但無列出傳回專案的問題。<!-- CCSAAS-5585 -->

* 修正具有無輸入型別類別屬性的存放區無法載入[!DNL Commerce Admin]中[!UICONTROL Catalog] > [!UICONTROL Categories]頁面的問題。<!-- CCSAAS-5582 -->

* 修正無法在[!UICONTROL Content] > [!UICONTROL Design] > [!UICONTROL Configuration]中開啟[!UICONTROL Global]範圍的問題。<!-- CCSAAS-5583 -->

* 修正沒有編輯產品價格或狀態許可權的管理員使用者無法開啟[!UICONTROL Add Product]頁面的問題。<!-- CCSAAS-5584 -->

* 修正稅率表單無法在多儲存模式中開啟的問題。<!-- ACCS-2102 -->

{{accs-release}}

>[!ENDSHADEBOX]

## 2026年10月 — 發行說#1

<!-- [!BADGE Sandbox]{type=Caution tooltip="The items listed are currently only available in Sandbox environments. Adobe makes new releases available in Sandbox environments first to provide time to test upcoming changes before the release is available on Production environments."} -->

[!BADGE 生產]{type=Neutral tooltip="列出的專案目前可在生產環境中使用。"}

以下專案已於2026年10月7日發佈到生產環境。

>[!BEGINSHADEBOX]

### 在運費webhook中存取公司詳細資料

`plugin.out_of_process_shipping_methods.api.shipping_rate_repository.get_rates` webhook裝載現在包含購物車的`company_id`和公司自訂屬性，因此[!DNL App Builder]運送整合可決定資格，例如免費運送，而不需呼叫[!DNL Commerce]。 對Webhook的[!UICONTROL Hook Fields]設定中的`rateRequest.company`欄位。<!-- CCSAAS-5485 -->

### 在REST中管理目錄價格規則

新的[REST API端點](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/catalog-price-rules)可讓整合以程式設計方式管理和搜尋[目錄價格規則](https://experienceleague.adobe.com/zh-hant/docs/commerce-admin/marketing/promotions/catalog-rules/price-rules-catalog)。<!-- ACCS-1621 -->

下列端點受`Magento_CatalogRule::promo_catalog`許可權保護，這也會保護[管理目錄價格規則]畫面。 使用此端點需要管理員或整合層級的存取權。

* `GET /V1/catalogPriceRules/metadata` — 探索允許的折扣動作和條件屬性，以及其運運算元和值來源。
* `GET /V1/catalogPriceRules/search` — 使用標準searchCriteria （篩選器、排序、分頁）列出及搜尋規則。
* `GET /V1/catalogPriceRules/:ruleId` — 取得一個規則，包括其完整條件樹狀結構。
* `POST /V1/catalogPriceRules` — 建立規則。
* `PUT /V1/catalogPriceRules/:ruleId` — 更新規則。 只傳送您要變更的欄位。
* `DELETE /V1/catalogPriceRules/:ruleId` — 刪除規則。

### 使用reCAPTCHA保護預先簽署的上傳

您現在可以在[`initiateUpload` GraphQL突變](https://developer.adobe.com/commerce/webapi/graphql/schema/uploads/mutations/initiate-upload)上要求[!DNL Google reCAPTCHA]驗證，以保護預先簽署的檔案上傳。 若要在[!DNL Admin]中啟用此設定，請瀏覽至&#x200B;[!UICONTROL **存放區**] > [!UICONTROL **組態**] > [!UICONTROL **安全性**] > [!UICONTROL **Google reCAPTCHA存放區**]&#x200B;中的&#x200B;[!UICONTROL **啟用預先簽署的上傳**]。<!-- CCSAAS-5490 -->

### 使用REST建立退貨的自訂屬性

`/V1/returns` REST API端點接受傳回(RMA)專案的自訂屬性，因此後端整合（例如訂單管理系統）可以同步傳回欄位，而不需要使用店面GraphQL API。

使用來自`/V1/media/initiate-upload`和`finish-upload`流程的索引鍵設定檔案和影像屬性值。<!-- CCSAAS-5502 -->

### 限制來賓公司註冊

新的組態選項可讓您防止未驗證的訪客客戶透過`createCompany` GraphQL突變從店面註冊公司。

此選項在[!DNL Commerce Admin]中無法使用。 若要啟用它，請使用[`PUT /V1/system/config`](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/system-config) REST API端點將`btob/company/restrict_guest_company_registration`設定旗標設定為`1`：

```json
{
  "config": {
    "btob/company/restrict_guest_company_registration": "1"
  }
}
```

啟用時，[!DNL Commerce]會封鎖來自`createCompany`突變和`isCompanyEmailAvailable`查詢的客體呼叫者。<!-- ACCS-1823 -->

### 透過GraphQL稽核訂單

`CustomerOrdersFilterInput` GraphQL輸入物件現在支援`original_number`欄位，可讓您在訂單編輯鏈結中篩選任何訂單編號。 回應會傳回原始訂單，以及從後續編輯建立的所有訂單，傳回為單一鏈結，符合REST中的`order_original_id`篩選器。<!-- ACCS-1442 -->

若要啟用此功能，請聯絡您的Adobe Commerce客戶成功經理或建立支援票證。

### 依日期與時間排程型錄價格規則

您現在可以將[目錄價格規則](https://experienceleague.adobe.com/zh-hant/docs/commerce-admin/marketing/promotions/catalog-rules/price-rules-catalog)的每日時間設定為在[!DNL Commerce Admin]開始或結束。<!-- ACCS-1762 -->

### 透過管理員REST API套用自訂運費折扣

您現在可以透過管理員REST API，針對不符合購物車價格規則的情況，將任意的[運費折扣](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/shipping-discounts)套用至購物車。

使用`POST /V1/carts/:cartId/shipping-discount`設定折扣。 使用此端點需要管理員或整合層級的存取權。<!-- ACCS-1156 -->

### 以自訂價格新增購物車專案

您現在可以將`custom_price`擴充功能屬性新增至標準新增或更新購物車專案REST端點（`POST /V1/carts/:cartId/items`和`PUT /V1/carts/:cartId/items/:itemId`），以設定購物車專案[&#128279;](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/cart-custom-price)的自訂價格。 您必須提供管理員或整合Token，才能設定自訂價格。 以負價格或不支援的產品型別（例如具有動態定價的套件組合產品）提出的請求會遭到拒絕。<!-- ACCS-1155 -->

```json
{
  "cartItem": {
    "sku": "t-shirt",
    "qty": 1,
    "quote_id": 17,
    "extension_attributes": { "custom_price": 15.00 }
  }
}
```

`GET /V1/carts/:cartId`和`GET /V1/carts/:cartId/items`端點也傳回`custom_price`值。

### 將管理員建立的購物車與店面購物車隔離

依預設會停用選擇加入功能，該功能會將管理員和整合功能可透過REST API建立的購物車，從客戶的使用中店面購物車中隔離開來。 啟用時，`POST /V1/customers/:customerId/carts`一律會建立新的非使用中購物車，管理員和整合來電者可透過購物車REST端點管理，而不變更購物者的店面購物車。<!-- ACCS-1153 -->

若要啟用此功能，請聯絡您的Adobe Commerce客戶成功經理或建立支援票證。

### 透過協力廠商平台傳送異動電子郵件

新事件可讓您透過[!DNL App Builder]，從第三方電子郵件平台（例如[!DNL Salesforce Marketing Cloud]）傳送交易式電子郵件。 透過[!DNL Adobe I/O Events]訂閱下列事件： <!-- ACCS-1929 -->

* `observer.customer_balance_save_after` — 已儲存商店信用餘額。 新增`notify_by_email`等於`1`的訂閱規則，以接收每個商店點數通知電子郵件一個事件。
* `observer.giftcard_item_email_send_after` — 已針對訂單專案傳送禮品卡電子郵件。 裝載包含專案的所有禮品卡代碼。
* `plugin.customer.api.account_management.activate` — 客戶確認其帳戶。
* `plugin.negotiable_quote.api.negotiable_quote_management.decline` — 已拒絕可協商的報價。

### 大量API限制

[大量API](https://developer.adobe.com/commerce/webapi/rest/use-rest/bulk-endpoints)現在會強制每個請求的最大實體數。 超過限制的請求會傳回錯誤。 [組態參考](https://experienceleague.adobe.com/zh-hant/docs/commerce-admin/config/general/bulk-api)中無法設定的[!UICONTROL Maximum Entities Per Bulk Request]欄位會顯示限制。 如需詳細資訊，請參閱[API安全性](https://developer.adobe.com/commerce/webapi/get-started/api-security#input-limit-for-rest-endpoints)。<!-- ACCS-703 -->

### 增強功能和錯誤修正

此版本中包括下列選取的增強功能、最佳化和錯誤修正：

* 當您建立或編輯webhook時，[!DNL Commerce Admin]現在會顯示警告，其中包含Adobe I/O Runtime `X-OW-EXTRA-LOGGING`標頭設定為`on`。 標頭用於偵錯，不建議在生產環境中使用。<!-- CCSAAS-5486 -->

* 透過預先簽署的S3上傳URL上傳的檔案，現在會額外掃描惡意軟體。<!-- ACCS-1463 -->

* 修正產品可銷售數量可能少報，而無法正確封鎖加入購物車、REST和GraphQL庫存檢查的問題。<!-- ACCS-1908 -->

* 修正[!DNL Commerce Admin]客戶格線針對屬於公司的B2B客戶顯示重複列的問題。<!-- ACCS-1143 -->

* 修正儲存[!DNL AEM Assets]整合設定未登入租使用者的問題。<!-- ACAP-1317 -->

* 修正特殊價格可能超過其到期日的問題。<!-- CCSAAS-5499 -->

* 修正[!UICONTROL Return Items]格線無法載入待傳回的問題。<!-- CCSAAS-5514 -->

* 修正當購物車包含無庫存專案時，要求購物車價格或總計可能會傳回錯誤的問題。<!-- CEXT-6776 -->

* 解決當嘗試尋找遺失SKU時，詳細目錄取用者可能壓倒訊息佇列的問題。<!-- ACCS-1976 -->

* `customerDownloadableProducts` GraphQL查詢現在會傳回使用外部URL設定之可下載產品的檔案中繼資料，因此店面可以判斷檔案型別以及是否要開啟或下載資產。<!-- ACCS-1735 -->

* `sourceAvailability` GraphQL查詢現在套用B2B共用目錄和類別許可權，因此購物者只會收到他們有權檢視之產品的每個來源庫存。<!-- ACCS-1888 -->

* 修正客戶無法從歡迎電子郵件連結設定密碼，以及新建立的客戶未出現在[!DNL Commerce Admin]客戶格線中的問題。<!-- ACCS-1979 -->

* 修正透過訂單編輯REST API編輯的訂單可能以錯誤價格儲存專案的問題。<!-- ACCS-1982 -->

* 修正從公司共用目錄移除的產品在店面中仍可見，並從購物車中自動捨棄的問題。<!-- CCSAAS-5544 -->

* 修正類別中遭客戶群組拒絕的共用目錄產品出現在店面，但無法新增至購物車的問題。 類別拒絕許可權現在優先於共用目錄成員資格。<!-- CCSAAS-5549 -->

* 修正透過GraphQL下訂單時，當出貨稅捐專案沒有標題時，可能傳回錯誤的問題。<!-- CCSAAS-5552 -->

* 修正`GET /V1/customers/:customerId/companyRoles` REST端點傳回公司管理員空白許可權的問題。<!-- ACCS-1998 -->

{{accs-release}}

>[!ENDSHADEBOX]

## 2026年9月 — 發行說#2

<!-- [!BADGE Sandbox]{type=Caution tooltip="The items listed are currently only available in Sandbox environments. Adobe makes new releases available in Sandbox environments first to provide time to test upcoming changes before the release is available on Production environments."} -->

[!BADGE 生產]{type=Neutral tooltip="列出的專案目前可在生產環境中使用。"}

以下專案已於2026年9月22日新增到生產環境。

>[!BEGINSHADEBOX]

### 附加檔案和影像以傳回請求

客戶現在可以透過店面[`requestReturn`](https://developer.adobe.com/commerce/webapi/graphql/schema/orders/mutations/request-return/#request-a-return-with-an-image-attachment) GraphQL變異提交回訪要求時上傳檔案和影像。 使用[`initiateUpload`突變](https://developer.adobe.com/commerce/webapi/graphql/schema/uploads/mutations/initiate-upload#recaptcha-validation)上傳檔案，然後將傳回的索引鍵指派給傳回的專案自訂屬性。<!-- CCSAAS-5410 -->

### 控制存貨來源外觀

每個詳細目錄來源現在都包含[!DNL Commerce Admin]中[來源編輯頁面](https://experienceleague.adobe.com/zh-hant/docs/commerce-admin/inventory/sources/sources-add)的&#x200B;[!UICONTROL **顯示於店面**]&#x200B;切換（[!UICONTROL **商店**] > [!UICONTROL **詳細目錄**] > [!UICONTROL **來源**]）。 [`sourceAvailability`](https://developer.adobe.com/commerce/webapi/graphql/schema/products/queries/source-availability) GraphQL查詢只會傳回您標示為可見之來源的庫存資訊。 預設會隱藏來源。<!-- ACCS-1645 -->

### 多來源出貨指南

當訂單包含指派給不同存貨來源的專案時，[!DNL Commerce Admin] [!UICONTROL **Source選擇**]&#x200B;頁面現在會自動引導您為每個專案選取適當的來源。<!-- ACCS-1832 -->

### 查詢店面的來源可用性詳細資料

[`sourceAvailability`](https://developer.adobe.com/commerce/webapi/graphql/schema/products/queries/source-availability) GraphQL查詢現在會傳回店面的其他資訊：

* 每個來源都包含其`name`和`is_pickup_location_active`旗標，因此店面可以顯示來源名稱並識別使用中的店內取貨位置。<!-- ACCS-1614 -->

* `SourceAvailability`型別現在包含`is_saleable`和`backorder_message`欄位，因此店面可以將[!UICONTROL Add to Cart]引向真實銷售性，而非實體庫存。<!-- ACCS-1858 -->

### 擷取客戶許可權

新的[!DNL Commerce] REST端點(`GET /V1/customers/:customerId/companyRoles`)傳回所有指派給客戶的公司角色和許可權。 GraphQL `CompanyBasicInfo`型別現在也包含`role_id`、`role_name`和許可權資料，因此整合功能可以在單一要求中，擷取所有關聯帳戶中使用者的公司角色指派。<!-- ACCS-1617 -->

### 訂閱商業發票儲存webhook

`observer.sales_order_invoice_save_after` webhook可讓您在儲存商業發票之後執行邏輯。<!-- CEXT-6706 -->

### 檢視指派的來源資訊

當訂單包含具有指定存貨來源的專案時，[!DNL Commerce Admin]現在會在訂單檢視頁面和出貨來源選取畫面中標籤這些專案，讓商家可以履行來自正確來源的訂單。<!-- ACCS-941 -->

### 增強功能和錯誤修正

此版本中包括下列選取的增強功能、最佳化和錯誤修正：

* 已最佳化購物車和結帳層級價格載入，以防止大量共用目錄發生問題。<!-- ACCS-1150 -->

* 修正未遵循檔案屬性變更的問題。<!-- CCSAAS-5395 -->

* 修正產品覆寫資料不一致的問題。<!-- ACCS-1844 -->

* 修正並行的REST API請求可能會間歇性導致401錯誤的問題。<!-- CCSAAS-5417 -->

* 修正當未設定明確時間時，購物車價格規則的開始或結束日期可能意外運作的問題。<!-- ACCS-1856 -->

* 修正購物車價格規則接受不存在的開始或結束日期的問題。<!-- ACCS-1902 -->

* 修正無法儲存[!UICONTROL Catalog]設定的問題。<!-- CCSAAS-5436 -->

* 修正同時要求匯入API (`POST /V1/import/json`)時可能發生的問題。<!-- ACCS-1053 -->

* 修正可銷售數量可能多報指定存貨來源之產品可用性的問題。<!-- ACCS-1103 -->

* 修正訂單註解API (`POST /V1/orders/{id}/comments`)不區分大小寫的問題。<!-- ACCS-1752 -->

{{accs-release}}

>[!ENDSHADEBOX]

## 2026年9月 — 發行說#1

<!-- [!BADGE Sandbox]{type=Caution tooltip="The items listed are currently only available in Sandbox environments. Adobe makes new releases available in Sandbox environments first to provide time to test upcoming changes before the release is available on Production environments."} -->

[!BADGE 生產]{type=Neutral tooltip="列出的專案目前可在生產環境中使用。"}

以下專案已於2026年9月8日發佈到生產環境。

>[!BEGINSHADEBOX]

### Adobe Commerce as a Cloud Service更新至2.4.9

[!DNL Adobe Commerce as a Cloud Service]現在包含來自[!DNL Adobe Commerce]版本2.4.9的所有變更。

如需詳細資訊，請參閱[Adobe Commerce 2.4.9發行說明](https://experienceleague.adobe.com/zh-hant/docs/commerce-operations/release/notes/adobe-commerce/2-4-9)。

### 透過REST API同步沙箱和生產設定

新的[`GET`和`PUT /V1/system/config`](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/system-config) REST API端點可讓整合功能讀取和更新Commerce系統設定值，包括：

* 存放區資訊
* 送貨與稅捐設定
* 付款方式設定
* B2B和公司設定

這些端點可讓管理員以程式設計方式跨環境同步處理設定，而非手動重新設定[!DNL Commerce Admin]。 在您的沙箱環境中執行`GET /V1/system/config`，然後使用先前擷取的沙箱組態執行`PUT /V1/system/config`，可讓您將組態變更從沙箱同步到生產環境。<!-- ACCS-607, CCSAAS-5346 -->

### 透過GraphQL查詢詳細目錄可用性

新的[`sourceAvailability`](https://developer.adobe.com/commerce/webapi/graphql/schema/products/queries/source-availability) GraphQL查詢傳回一或多個SKU的每種來源庫存可用性，因此產品和類別頁面之類的店面可顯示每種庫存來源的準確庫存資訊。

[啟用&#x200B;**每個Source的可用性**](https://experienceleague.adobe.com/zh-hant/docs/commerce-admin/inventory/configuration/global-options)。<!-- ACCS-933 -->

### 透過GraphQL讀取永續性願望清單和帳戶共用設定

[`storeConfig`](https://developer.adobe.com/commerce/webapi/graphql/schema/store/queries/store-config/#query-a-stores-persistent-cart-and-account-sharing-configuration) GraphQL查詢現在會傳回`persistent_enabled`、`persistent_shopping_cart`、`persistent_options_wishlist`和`share_customer_accounts_scope`設定值，因此店面可以存取商家永久購物車和願望清單設定，而不需要連絡支援人員。<!-- USF-4051 -->

### 依產品、SKU或訂單ID搜尋客戶訂單

[`CustomerOrdersFilterInput`](https://developer.adobe.com/commerce/webapi/graphql/schema/customer/queries/customer) GraphQL輸入現在支援與訂單編號、專案SKU或專案名稱相符的選用`search`欄位，以及您提供的任何其他篩選器。<!-- USF-4290 -->

### 透過API更新和刪除自訂電子郵件範本

新的`PUT`和`DELETE` [自訂電子郵件](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/custom-email/)範本端點可讓整合更新和刪除自訂電子郵件範本。<!-- CCSAAS-5091 -->

### 透過REST API檢視產品選項群組和識別碼

`GET /V1/products/:sku/options` REST呼叫現在會傳回每個選項的`group`和`option_uids`欄位，符合透過GraphQL已可取得的識別碼。<!-- ACCS-1370 -->

### 新增共用的目錄事件

下列共用目錄事件現在可以使用[!DNL Adobe I/O Events]訂閱：<!-- ACCS-1532 -->

* 類別指派(`observer.shared_catalog_assign_categories`)
* 類別取消指派(`observer.shared_catalog_unassign_categories`)
* 公司指派(`plugin.magento.shared_catalog.api.company_management.assign_companies`)
* 公司取消指派(`plugin.magento.shared_catalog.api.company_management.unassign_companies`)
* 公司解除指派 — 全部(`plugin.magento.shared_catalog.api.company_management.unassign_all_companies`)
* 共用目錄儲存(`plugin.magento.shared_catalog.api.shared_catalog_repository.save`)
* 共用目錄刪除(`plugin.magento.shared_catalog.api.shared_catalog_repository.delete`)

### 跨採購單、報價和退貨使用公司地址

公司通訊錄現在與其他B2B工作流程整合。 使用共用通訊錄的公司會看到以下各項一致、公司範圍的地址：

* 採購單
* 立即購買
* 贈品登入
* 重新排序
* 退貨與RMA
* 發票
* 出貨
* 銷退折讓單
* 可協商的引號
* 報價範本

如需詳細資訊，包括GraphQL變動和REST端點，請參閱[店面相容性B2B封裝變更記錄檔](https://experienceleague.adobe.com/en/tools/commerce-storefront/releases/changelog/#storefront-compatibility-b2b-package-v1-0-24-2026-07-20)。

<!-- USF-3629, USF-4187, USF-4188, USF-4189, USF-4191, USF-4192, USF-4193, USF-4194, USF-4195 -->

### 在[!DNL AEM Assets]中隱藏存放區檢視中的影像

[!DNL AEM Assets]整合現在支援`hiddenStoreViews`引數，因此匯入的影像在特定存放區檢視中可將範圍設定為隱藏。 這可讓您向不同的地區或人口統計店面顯示不同的產品影像。<!-- ACAP-1308 -->

### 在網站範圍加入PayPal帳戶

商戶現在可以直接從[!DNL Commerce Admin]在網站範圍自助服務不同PayPal帳戶的上線。 Payment Services首頁現在包含&#x200B;**為網站連線其他PayPal帳戶**&#x200B;按鈕，該按鈕會重新導向至付款方法的管理員設定頁面。 如需詳細資訊，請參閱[為網站](https://experienceleague.adobe.com/zh-hant/docs/commerce/payment-services/configure/connect-website-account)連線其他PayPal帳戶。<!-- PAY-6961 -->

### 免費禮品車價格規則

[**免費贈品**&#x200B;購物車價格規則](https://experienceleague.adobe.com/zh-hant/docs/commerce-admin/marketing/promotions/cart-rules/price-rules-cart-free-gift)現在可在[!DNL Commerce Admin]中供店面使用。
<!-- AC-17678 -->

此規則可讓您在滿足規則條件時，將免費禮品新增到購物車。 當規則需要選擇時，購物者可以使用新的[`selectFreeGiftForCart`](https://developer.adobe.com/commerce/webapi/graphql/schema/cart/mutations/select-free-gift) GraphQL變異來選取禮品SKU，這支援可設定和捆綁禮品產品。

### 依日期和時間排程購物車價格規則

您現在可以設定要[購物車價格規則](https://experienceleague.adobe.com/zh-hant/docs/commerce-admin/marketing/promotions/cart-rules/price-rules-cart-create#rule-information)在[!DNL Commerce Admin]中開始或結束的當日時間。 購物車價格規則格線會顯示排程時間，而REST API會遵循在`from_date`和`to_date`上提交的時間，而不是將規則設定為午夜。<!-- ACCS-970 -->

<!-- commenting this out until the B2B compatibility package version is live. -->

<!-- ### Use a temporary shipping address at B2B checkout -->

<!-- B2B company customers can now enter a custom, temporary shipping address during checkout without saving it to the Company Address Book, when custom shipping addresses are allowed. For detailed information, see the [Storefront Compatibility B2B Package changelog](https://experienceleague.adobe.com/en/tools/commerce-storefront/releases/changelog/) and view the **Storefront Compatibility B2B Package v1.0.28** section. USF-4310 -->

### 在訂單歷史記錄中記錄訂單編輯

>[!IMPORTANT]
>
>此功能預設為停用。 若要啟用此功能，請聯絡您的Adobe Commerce客戶成功經理或建立支援票證。

編輯訂單時，Commerce現在可以向新訂單的歷史記錄新增人類看得懂的註解，該註解摘要相對於其取代的訂單所發生的變更。<!-- ACCS-1157 -->

### 增強功能和錯誤修正

此版本中包括下列選取的增強功能、最佳化和錯誤修正：

* 修正使用註冊客戶的電子郵件下訪客訂單時可能發生的問題。<!-- CCSAAS-5313 -->

* 修正重複資料匯出執行可能導致資源問題的問題。<!-- CCSAAS-5275 -->

* 修正[!DNL AEM Assets]整合中GraphQL媒體集標籤的遞補問題。<!-- ACAP-1308 -->

* 修正[!DNL PayPal]個SDK引數可能影響簽出轉譯的問題。<!-- PAY-6961 -->

* 修正結帳時可能顯示不支援的[!DNL Payment Services]付款方法的問題。<!-- PAY-6976 -->

* 修正具有陣列值欄位的事件裝載（例如共用目錄類別和公司指派事件）可能包含空白物件，而非預期資料的問題。<!-- CEXT-6554 -->

* 修正設定數個可搜尋的客戶或客戶地址屬性可能會造成顯示錯誤的問題。 客戶格線現在會在您達到限制時通知您。<!-- CCSAAS-5303 -->

* 修正類別資料匯出摘要中的類別影像URL損毀的問題。<!-- ACCS-1571 -->

* 修正同時指派或取消指派不同共用目錄中的產品可能會斷斷續續失敗的問題。<!-- CCSAAS-5287 -->

* 將&#x200B;**Use in Search Options**&#x200B;設定為[否]，可讓屬性顯示為格線欄，但不會計入16欄限制。<!-- CCSAAS-5370 -->

* 已解決可能影響管理員導覽的問題。<!-- CCSAAS-5232 -->

* 修正空白購物車可能報告非零總計的問題。<!-- ACCS-1730 -->

>[!ENDSHADEBOX]

## 2026年8月 — 發行說#1

<!-- [!BADGE Sandbox]{type=Caution tooltip="The items listed are currently only available in Sandbox environments. Adobe makes new releases available in Sandbox environments first to provide time to test upcoming changes before the release is available on Production environments."} -->

[!BADGE 生產]{type=Neutral tooltip="列出的專案目前可在生產環境中使用。"}

以下專案已於2026年8月12日發佈到生產環境。

>[!BEGINSHADEBOX]

### 訂閱商業發票付款事件

記錄商業發票付款時，會發出新的`observer.sales_order_invoice_pay`事件，因此整合功能可以訂閱事件，而非輪詢商業發票狀態變更。<!-- CEXT-5983 -->

### 增強功能和錯誤修正

此版本中包括下列選取的增強功能、最佳化和錯誤修正：

* 修正透過GraphQL擷取客戶指派的公司時速度緩慢的問題。<!-- ACCS-1425 -->

>[!ENDSHADEBOX]

## 2026年7月

[!BADGE 生產]{type=Neutral tooltip="列出的專案目前可在生產環境中使用。"}

<!-- [!BADGE Sandbox]{type=Caution tooltip="The items listed are currently only available in Sandbox environments. Adobe makes new releases available in Sandbox environments first to provide time to test upcoming changes before the release is available on Production environments."} -->

以下專案自2026年7月28日起可在生產環境中使用。

>[!BEGINSHADEBOX]

### 使用REST編輯訂單

>[!IMPORTANT]
>
>此功能預設為停用。 若要啟用此功能，請聯絡您的Adobe Commerce客戶成功經理或建立支援票證。

新的[REST API端點](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/order-management/)復寫[!DNL Commerce Admin] [!UICONTROL **編輯順序**]&#x200B;功能，可讓整合以程式設計方式編輯順序：

| 方法 | 端點 | 說明 |
| --- | --- | --- |
| `POST` | `/V1/orders/{orderId}/edit/start` | 將訂單複製到新的可編輯購物車中，並傳回購物車ID。 |
| `POST` | `/V1/orders/{orderId}/edit/submit` | 將修改後的購物車提交為新訂單，並取消原始訂單。 |

呼叫`edit/start`之後，使用標準購物車REST端點修改傳回的購物車，然後呼叫`edit/submit`。 新訂單會繼承原始訂單的付款方式，除非您透過購物車加以覆寫，而且會建立為已取消原始訂單的連結替代訂單。 兩個端點都需要`Magento_Sales::actions_edit` ACL資源。<!-- ACCS-1284 -->

### 依公司篩選訂單與發票

`GET /V1/orders`和`GET /V1/invoices` REST API端點現在支援`company_id`和`company_name`的篩選功能，可讓B2B整合功能在單一要求中擷取特定公司的訂單或發票。<!-- ACCS-1111, CCSAAS-5076 -->

### 每個檔案匯入更多優惠券代碼

如需調整每檔案大量抵用券匯入上限，請聯絡您的Adobe Commerce客戶成功經理或建立支援票證。<!-- CCSAAS-5176 -->

### 透過API管理自訂電子郵件範本

以下新的REST API端點可讓整合列出、擷取及建立[自訂電子郵件範本](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/custom-email/)：

| 方法 | 端點 | 說明 |
| --- | --- | --- |
| `GET` | `/V1/custom-email/templates` | 列出您的自訂電子郵件範本，傳回每個範本的ID、代碼、主旨和型別。 |
| `GET` | `/V1/custom-email/templates/{id}` | 擷取單一範本，包括其內文和樣式。 |
| `POST` | `/V1/custom-email/templates` | 建立自訂電子郵件範本並傳回其伺服器指派的ID。 |

使用傳回的範本識別碼搭配`POST /V1/custom-email/send`端點，而非手動查詢識別碼。

所有`custom-email`端點都需要存取`Marketing > Communications > Email template` [角色資源](https://experienceleague.adobe.com/zh-hant/docs/commerce-admin/systems/user-accounts/permissions-user-roles#step-2assign-resources)。<!-- CCSAAS-5089, CCSAAS-5090 -->

### 透過REST API管理完整的訂單序列

>[!IMPORTANT]
>
>此功能屬於實驗性質，必須透過聯絡您的Adobe Commerce客戶成功經理或建立支援票證來啟用。

新的[`orderChain` REST API端點](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/order-management/)可讓整合使用其ID修改訂單，並自動解析已編輯訂單的完整鏈結：

| 方法 | 端點 | 說明 |
| --- | --- | --- |
| `POST` | `/V1/orderChain/{orderId}/invoice` | 建立訂單的商業發票，將料號解析為跨訂單鏈的商業發票。 |
| `POST` | `/V1/orderChain/{id}/cancel` | 取消鏈結中的目前訂單。 |
| `POST` | `/V1/orderChain/{id}/hold` | 保留訂單。 |
| `POST` | `/V1/orderChain/{id}/unhold` | 移除訂單的保留。 |
| `POST` | `/V1/orderChain/{id}/emails` | 傳送訂單電子郵件通知。 |
| `POST` | `/V1/orderChain/{id}/comments` | 新增註解至訂單。 |
| `GET` | `/V1/orderChain/{id}/comments` | 擷取訂單註解。 |
| `GET` | `/V1/orderChain/{id}/statuses` | 擷取目前的訂單狀態。 |

`GET`端點支援對發票、出貨、銷退折讓單及退貨進行篩選，現在支援由`order_original_id`進行篩選。 依`order_original_id`篩選會傳回整個訂單鏈結的詳細資料，而不僅僅是單一訂單。 支援此功能的端點範例為`GET /V1/invoices`。<!-- ACCS-1004, ACCS-1005 -->

### 依自訂屬性值搜尋排序格線

>[!IMPORTANT]
>
>此功能預設為停用。 若要啟用此功能，請聯絡您的Adobe Commerce客戶成功經理或建立支援票證。

商戶現在可以透過儲存在順序自訂屬性中的值來篩選[!DNL Commerce Admin]順序格線。 排序格線篩選列中有&#x200B;[!UICONTROL **自訂屬性**]&#x200B;篩選可用。<!-- ACCS-923 -->

### 在購物車專案上設定指派的庫存來源

新的`setNominatedSourceOnCartItems` GraphQL變異會將特定存貨來源指派給購物車專案，支援店內取貨(BOPIS)和出貨地點商店等情況。 變異接受`cart_id`和專案清單，每個專案都有`cart_item_uid`和`source_code`，並傳回任何`rejected_items`和結構化的錯誤碼： `UNKNOWN_SOURCE`、`SOURCE_DISABLED`、`NOT_ENOUGH_QTY`或`SKU_SOURCE_CONFLICT`。 購物車中的每個SKU都會解析為單一指派的來源，而傳遞Null或空白`source_code`會清除指派。<!-- ACCS-932 -->

### 訂閱購物車符合提醒規則的事件

在電子郵件提醒規則執行其比對邏輯後，會發出新的`observer.reminder_matched_carts`事件，其中會包含符合之購物車的相關資訊。 整合可訂閱此事件並將資料轉送至外部系統，例如行銷平台，而非依賴原生提醒電子郵件。<!-- CCSAAS-5173 -->

### 按區域或範本隱藏異動電子郵件

新的[電子郵件隱藏](https://experienceleague.adobe.com/zh-hant/docs/commerce-admin/config/services/email-suppression)設定（[!UICONTROL **商店**] > [!UICONTROL **設定**] > [!UICONTROL **Adobe服務**] > [!UICONTROL **電子郵件隱藏**]）可讓系統管理員選擇性停止[!DNL Commerce]傳送異動電子郵件。 您可以依功能區域（客戶帳戶、Order Management、退貨、結帳、行銷或B2B）或範本識別碼的精確清單來隱藏電子郵件。<!-- ACCS-1025 -->

### 在管理員中檢視訂單修改歷史記錄

[!DNL Commerce Admin]訂單詳細資訊頁面現在會顯示訂單的完整修改順序，包括原始訂單及透過後續編輯建立的所有下階訂單。 商戶可在訂單之間切換作業選項、切換已取消訂單的可見度，並從序號檢視表中存取所有相關的商業發票、出貨、銷退折讓單及訂單註解。<!-- ACCS-968 -->

>[!NOTE]
>
>若要啟用此功能，請聯絡您的Adobe Commerce客戶成功經理。

### 在[!DNL AEM Assets]中檢視已同步化的資產

[!DNL AEM Assets]整合現在包含&#x200B;[!UICONTROL **同步狀態**]&#x200B;頁面（[!UICONTROL **商店**] > [!UICONTROL **AEM Assets**] > [!UICONTROL **同步狀態**]），其中包含所有已同步化資產的資產中心清單檢視，包括篩選、可排序的欄（例如上次同步日期）以及失敗同步的錯誤詳細資料。<!-- ACAP-1246 -->

### 增強功能和錯誤修正

此版本中包括下列選取的增強功能、最佳化和錯誤修正：

* 現在，管理員可更輕鬆管理大型共用目錄，不但縮短載入時間，也降低逾時的可能性。<!-- CCSAAS-4946, CCSAAS-4925, CCSAAS-1245, CCSAAS-1246 -->

* 修正建立包含可設定產品之訂單的出貨時，所發生的出貨建立失敗。<!-- ACCS-1095 -->

* 修正[!DNL Commerce Admin]中左側導覽功能表可能消失的問題。<!-- ACCS-1035 -->

* 改善共用目錄中指派和取消指派的效能。<!-- ACCS-1324, CCSAAS-5177, CCSAAS-5190, CCSAAS-5192 -->

* 改善[!DNL AEM Assets]整合效能。<!-- ACAP-1242 -->

* 修正在[!DNL Commerce Admin]中將簡單產品SKU新增至可設定產品時可能發生的錯誤。<!-- ACCS-1132 -->

* 修正當訊息佇列累積太多過期記錄時，訊息佇列可能會停止處理新訊息的問題。<!-- ACCS-1292 -->

* 修正管理員訂單建立失敗並出現「SKU無法用於共用目錄」錯誤的問題。<!-- ACCS-1318 -->

* 解決建立或編輯套件產品時發生的當機問題。<!-- CCSAAS-5211 -->

* 修正下單未在使用店內取貨或出貨商店之料號的指定來源預留存貨的問題。<!-- ACCS-1374 -->

* 過時的自訂費用現在可從購物車查詢回應中清除。<!-- ACCS-1400 -->

* 解決[!DNL AEM Assets]整合中，產品資產角色屬性在目錄匯出期間遺失地區設定資料的問題。<!-- ACCS-1401 -->

* 改善儲存整合時收到的警告，指出[!DNL Dynamic Media]未啟用。<!-- ACAP-1298 -->

* 當您訂閱事件時，事件名稱和別名欄位現在會驗證為小寫。<!-- CEXT-6164 -->

* 現在當您儲存條件式webhook時，系統會驗證Webhook規則模式。<!-- CEXT-6287 -->

>[!ENDSHADEBOX]

## 2026年6月 — 發行說#1

[!BADGE 生產]{type=Neutral tooltip="列出的專案目前可在生產環境中使用。"}

<!-- [!BADGE Sandbox]{type=Caution tooltip="The items listed are currently only available in Sandbox environments. Adobe makes new releases available in Sandbox environments first to provide time to test upcoming changes before the release is available on Production environments."} -->

以下專案已於2026年6月4日發佈到生產環境。

>[!BEGINSHADEBOX]

### 在「管理員」中新增及編輯自訂優惠券代碼

商戶現在可以直接從手動購物車價格規則上的[!DNL Commerce Admin] [建立和編輯自訂優惠券代碼](https://experienceleague.adobe.com/zh-hant/docs/commerce-admin/marketing/promotions/cart-rules/price-rules-cart-coupon#method-3-custom-coupon-codes)。 編輯購物車價格規則時，[!UICONTROL **管理優惠券代碼**]&#x200B;區段中提供新的&#x200B;[!UICONTROL **新增自訂優惠券**]&#x200B;按鈕。<!-- CCSAAS-4508 -->

### 使用預設和自訂承運商追蹤出貨

對於[!DNL Commerce Admin]中的預設和自訂運送業者，訂單追蹤現在相當可靠，可協助商家提供一致的購買後追蹤體驗。 先前，選取UPS或FedEx之類的電信業者並套用追蹤ID可能會阻止追蹤連結顯示 — 不需要商家採取行動來還原此行為。 使用[!DNL App Builder Integration Starter Kit]建立的[自訂電信業者](https://developer.adobe.com/commerce/extensibility/starter-kit/checkout/shipping-reference)也可使用追蹤連結支援。<!-- ACCS-891 -->

### 在「產品屬性」格線中檢視屬性輸入型別

新的&#x200B;[!UICONTROL **屬性型別**]&#x200B;欄現在顯示在（[!UICONTROL **商店**] > _[!UICONTROL Attributes]_>[!UICONTROL **產品**]）的產品屬性格線中，顯示每個產品屬性的輸入型別（例如文字欄位、下拉式清單或yes/no），包括擴充功能貢獻的型別。 這樣可讓您在使用大型屬性集時，更輕鬆地識別和管理屬性。<!-- ACCS-925 -->

### 自訂自訂電子郵件的回覆標題

商戶現在可以設定[POST /rest/V1/custom-email/send](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/custom-email/)端點使用的&#x200B;[!UICONTROL **回覆**]&#x200B;標頭，因此可將客戶的回覆路由至與寄件者不同的位址。<!-- ACCS-1037 -->

### 在大型共用目錄環境中的產品編輯頁面上檢視層級價格

擁有大量共用目錄的商家，現在可以存取[!DNL Commerce Admin]中產品編輯頁面上的唯讀&#x200B;[!UICONTROL **層級價格**]&#x200B;標籤。<!-- CCSAAS-4922 -->

### 增強功能和錯誤修正

此版本中包括下列選取的增強功能、最佳化和錯誤修正：

* 修正POST `V1/async/custom-email/send` REST端點傳回`UnstructuredArray`驗證錯誤的問題。 非同步端點現在與同步POST `V1/custom-email/send`端點一致運作。<!-- ACCS-921 -->

* 修正透過REST更新實體，但未在裝載中包含自訂屬性時，無意中清除公司(Company)等實體上自訂可序列化屬性的問題。 未提供時，現在會保留自訂屬性。<!-- ACCS-946 -->

* 解決當請求中出現`X-Adobe-Company`標頭時，可能會阻止來賓GraphQL登入的「消費者未獲授權」錯誤。<!-- ACCS-949 -->

* 修正透過PUT `V1/customers/companies` REST端點將客戶指派給公司後，在[!DNL Commerce Admin]中編輯或刪除公司可能會失敗並出現「無此實體」錯誤的問題。<!-- ACCS-856 -->

* 解決過期銷售訂單網格狀態的問題。<!-- CCSAAS-4915 -->

* 修正在[!DNL Commerce Admin]中，從產品編輯頁面存取時，附加為範例和可下載產品連結的檔案傳回`404`錯誤的問題。<!-- CCSAAS-4394 -->

* 修正建立包含可設定產品之訂單的出貨時，可能會發生的「未定義的陣列索引鍵&#39;simple_sku&#39;」錯誤。<!-- CCSAAS-4877 -->

* 使用格式錯誤的Token呼叫時，`guestOrderByToken` GraphQL查詢現在會傳回資訊更豐富的錯誤訊息，而不是內部伺服器錯誤。<!-- CCSAAS-4921 -->

* 無法載入客戶訂單時，`customer` GraphQL查詢現在會傳回資訊更豐富的錯誤訊息。<!-- ACCS-867 -->

* GET `V1/customers/{customerId}` REST端點現在會傳回`assistance_allowed`設定欄位。<!-- USF-4132 -->

>[!ENDSHADEBOX]

## 2026年5月發行說#1

[!BADGE 生產]{type=Neutral tooltip="列出的專案目前可在生產環境中使用。"}

以下專案已於2026年5月7日發佈到生產環境。

>[!BEGINSHADEBOX]

### 略過reCAPTCHA以進行程式化OTP驗證

新的組態選項可讓您略過[`exchangeOtpForCustomerToken`](https://developer.adobe.com/commerce/webapi/graphql/schema/customer/mutations/exchange-otp-customer-token) GraphQL突變的reCAPTCHA驗證。 這可啟用B2B點選工作流程。 一次性密碼(OTP)交換是以程式設計方式啟動，不需要輸入表單，因此不需要reCAPTCHA驗證。 此功能以2026年3月發行版本中引入的[一次性程式碼登入](https://experienceleague.adobe.com/zh-hant/docs/commerce-admin/customers/customer-accounts/manage/login-as-customer){target="_blank"}功能為基礎。 為客戶登入啟用reCAPTCHA時，依預設，`exchangeOtpForCustomerToken`突變仍需要reCAPTCHA。 請聯絡您的Adobe Commerce客戶成功案例經理以啟用此選項。<!-- ACCS-850 -->

### 編輯已部份開立商業發票的訂單

[!UICONTROL **編輯**]&#x200B;按鈕現在可在&#x200B;[!UICONTROL **訂單檢視**]&#x200B;畫面中用於部份開立商業發票的訂單，讓商家有更多彈性可修改仍在處理中的訂單。 以前，即使未開立商業發票的專案仍然存在，也無法編輯包含任何商業發票的訂單。 只要訂單中的任何專案仍可開立商業發票，就可以編輯訂單。 擁有自訂整合且依賴先前編輯限制的商家應檢閱其工作流程。<!-- ACCS-849 -->

### 增強功能和錯誤修正

此版本中包括下列選取的增強功能、最佳化和錯誤修正：

* 修正`GET /V1/products` REST API清單端點未傳回`stock_item`擴充功能屬性的問題。 回應現在與記錄的API合約相符。<!-- ACCS-819 -->

* 修正電子郵件中密碼重設連結傳回404錯誤的問題。<!-- ACCS-797 -->

* 已針對使用日期範圍篩選器的公司改善訂單歷史記錄查詢效能。<!-- ACCS-859 -->

* 修正B2B公司使用者在使用者加入公司前可看見來自的對等訂單的問題。<!-- ACCS-859 -->

* 解決在載入已啟用`trigger_recollect`的引號時，可能會影響REST API效能的簽出逾時問題。<!-- CCSAAS-4904 -->

* 修正在[!DNL Commerce Admin]中提交訂單後可能發生的頁面載入問題。<!-- CCSAAS-4413 -->

* 修正具有相同時間戳記的訂單可能會在銷售訂單網格中顯示過期訂單狀態資訊的問題。<!-- CCSAAS-4890 -->

>[!ENDSHADEBOX]

## 2026年4月 — 發行說#3

[!BADGE 生產]{type=Neutral tooltip="列出的專案目前可在生產環境中使用。"}

以下專案已於2026年4月27日發佈到生產環境。

>[!BEGINSHADEBOX]

### 增強功能和錯誤修正

此版本中包括下列選取的增強功能、最佳化和錯誤修正：

* 新增`GET /V1/order-statuses` REST API端點以擷取所有已設定的順序狀態及其狀態指派。<!-- CEXT-6100 -->

* 解決造成Order、Cart、Invoice、Credit Memo和Company等實體的`custom_attributes`無法顯示在REST結構描述中的問題。<!-- CCSAAS-4818 -->

* 解決非同步大量API取用者中的重複訊息處理錯誤(`MessageLockException`)。<!-- CCSAAS-4805 -->

* 為篩選選項啟用屬性時，產品屬性數量現在會在[!DNL Commerce Admin]產品格線中顯示為起始/終止範圍篩選器。<!-- ACCS-761 -->

* 修正購物車放棄提醒電子郵件在使用[!DNL AEM Assets]時未顯示產品影像的問題。<!-- ACCS-798 -->

* 修正將檔案、範例或連結新增至可下載產品時，可能顯示誤判的「最大上傳大小」錯誤的問題。<!-- ACCS-813 -->

* 修正儲存指派給數個共用目錄的產品可能會造成錯誤的問題。<!-- ACCS-788 -->

* 修正訂單歷史記錄查詢速度可能緩慢，並會導致許多訂單的公司出現資料庫記憶體不足錯誤的問題。<!-- ACCS-808 -->

* 修正匯入檔案驗證可能失敗的問題。<!-- CCSAAS-4364 -->

* 已從「**[!UICONTROL Stores]** > _[!UICONTROL Settings]_>**[!UICONTROL Configuration]**」中的「**[!UICONTROL Catalog]**」區段中移除「**[!UICONTROL Recently Viewed/Compared Products]**」設定，因為它在[!DNL Adobe Commerce as a Cloud Service]管理員中不受支援。<!-- ACCS-793 -->

>[!ENDSHADEBOX]

## 2026年4月 — 發行說#2

[!BADGE 生產]{type=Neutral tooltip="列出的專案目前可在生產環境中使用。"}

<!-- [!BADGE Sandbox]{type=Caution tooltip="The items listed are currently only available in Sandbox environments. Adobe makes new releases available in Sandbox environments first to provide time to test upcoming changes before the release is available on Production environments."} -->

以下專案已於2026年4月16日發佈到生產環境。

>[!BEGINSHADEBOX]

### 使用Webhook實作自訂報價總計

`plugin.magento.out_of_process_totals_collector.api.get_total_modifications.execute` [webhook](https://developer.adobe.com/commerce/extensibility/webhooks/)現在可在[!DNL Adobe Commerce as a Cloud Service]中使用。 透過程式外的擴充功能，使用它來實作自訂報價總計修改。<!-- CEXT-5896 -->

### 可重複使用的電子郵件提醒規則（實驗性）

>[!IMPORTANT]
>
>此功能屬於實驗性質，必須透過聯絡您的Adobe Commerce客戶成功經理或建立支援票證來啟用。

[電子郵件提醒規則](https://experienceleague.adobe.com/zh-hant/docs/commerce-admin/marketing/communications/email-reminders/email-reminder-rules#rule-repeatability)現在支援選用的規則可重複使用設定，此設定可在原始觸發條件不再套用後，將相同的規則重新套用至客戶。

例如，如果客戶放棄購物車、完成購買，並在稍後放棄新購物車，則規則可以再次觸發。 若沒有此設定，會永久將清除原始觸發器的客戶排除在相同規則的未來相符專案之外。

### 檢視「付款服務交易」報表

如果您已啟用[[!DNL Payment Services]](https://experienceleague.adobe.com/zh-hant/docs/commerce/payment-services/get-started/production)，則[!DNL Commerce Admin]中現在可以使用[儀表板UI](../payment-services/payments-home.md)，以提供[交易報表](../payment-services/reporting.md#transactions-report-view)的存取權，用於檢視和管理付款交易。<!-- PAY-6510 -->

### 增強功能和錯誤修正

此版本中包括下列選取的增強功能、最佳化和錯誤修正：

* 修正「共用目錄指派公司」頁面上的500錯誤，此錯誤可能在將大型共用目錄與Admin UI SDK搭配使用時發生。<!-- CCSAAS-4783 -->

* 修正當客戶在指派給公司前下訂單時，公司客戶無法看到自己的訂單的問題。<!-- ACCS-746 -->

>[!ENDSHADEBOX]

## 2026年4月

[!BADGE 生產]{type=Neutral tooltip="列出的專案目前可在生產環境中使用。"}

以下專案已於2026年4月1日發佈到生產環境。

>[!BEGINSHADEBOX]

### 將檔案新增至產品

[!DNL Adobe Commerce as a Cloud Service]現在支援[使用檔案型別產品屬性將檔案新增至產品](./product-files.md)。 您可以在產品編輯頁面上手動上傳檔案、以程式設計方式透過REST API，或透過以CSV提供外部URL來大量上傳。<!-- ACCS-535, ACCS-565 -->

### 透過GraphQL檢查價格和庫存警示訂閱狀態

新的GraphQL查詢[`isSubscribedProductAlertStock`](https://developer.adobe.com/commerce/webapi/graphql/schema/products/queries/is-subscribed-product-alert-stock){target="_blank"}和[`isSubscribedProductAlertPrice`](https://developer.adobe.com/commerce/webapi/graphql/schema/products/queries/is-subscribed-product-alert-price){target="_blank"}，讓店面判斷購物者是否已訂閱產品的庫存或價格警示。<!-- ACCS-334 -->

### 建立支援負值的數值產品屬性

新的`numeric` [產品屬性輸入型別](https://experienceleague.adobe.com/zh-hant/docs/commerce-admin/catalog/product-attributes/attributes-input-types)可讓商家建立支援負值的十進位屬性。<!-- ACCS-600 -->

### 在一個GraphQL請求中查詢多個表單的reCAPTCHA設定

[`recaptchaFormConfigs`查詢](https://developer.adobe.com/commerce/webapi/graphql/schema/store/queries/recaptcha-form-configs)可以在單一要求中傳回多個表單型別的組態詳細資料。<!-- ACCS-628 -->

### 檢視具有新B2B許可權的所有公司訂單

新的`view_all_company_orders` [公司角色](https://developer.adobe.com/commerce/webapi/rest/b2b/roles)可讓B2B公司客戶檢視其公司內的所有訂單，包括管理員使用者建立的歷史訂單。<!-- ACCS-675 -->

### 增強功能和錯誤修正

此版本中包括下列選取的增強功能、最佳化和錯誤修正：

* 您現在可以使用適用的自訂屬性來篩選「訂單」和「公司REST API」結果，支援公司範圍訂單搜尋等案例。<!-- ACCS-633 -->

* 解決可能出現在瀏覽器開發人員控制檯中的錯誤。<!-- CCSAAS-4650 -->

* 修正取消含有訂單註解的客體訂單時可能發生的錯誤。<!-- ACCS-674 -->

* 修正將具有多個關聯專案的已分組產品新增至請購單清單時可能發生的錯誤。<!-- ACCS-627 -->

>[!ENDSHADEBOX]

## 2026年3月 — 發行說#2

[!BADGE 生產]{type=Neutral tooltip="列出的專案目前可在生產環境中使用。"}

以下專案已於2026年3月24日發佈到生產環境。

>[!BEGINSHADEBOX]

### 使用一次性程式碼以客戶身分登入

管理員現在可以透過[!DNL Commerce Admin]和REST API產生客戶模擬的[一次性程式碼](https://experienceleague.adobe.com/zh-hant/docs/commerce-admin/customers/customer-accounts/manage/login-as-customer)。 可透過`generateCustomerToken`或`exchangeOtpForCustomerToken`個GraphQL變動，以一次性代碼交換客戶存取權杖，讓無密碼的「以客戶身分登入」流程適用於賣家協助的購物情境。<!-- ACCS-404 -->

如需使用API實作此功能的指引，請參閱[REST API](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/login-as-customer/)和[GraphQL](https://developer.adobe.com/commerce/webapi/graphql/schema/customer/mutations/generate-token)檔案。

### 透過REST API管理禮品卡帳戶

[現在可以透過REST API建立、更新、刪除及查詢](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/gift-card-accounts/)禮卡帳戶。 此外，透過`/V1/import/json`端點提供JSON大量匯入支援，啟用協力廠商整合以程式設計方式同步禮品卡。<!-- ACCS-476 -->

### 透過REST API觸發異動電子郵件

新的REST API端點(`POST /V1/custom-email/send`)可讓您指定電子郵件範本ID、收件者電子郵件和範本變數，隨時[觸發異動電子郵件](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/custom-email/)。 此API支援巢狀陣列作為複雜電子郵件內容的範本變數。<!-- ACCS-325, ACCS-481 -->

### 訂閱跨處理序送貨取得費率webhook

`plugin.out_of_process_shipping_methods.api.shipping_rate_repository.get_rates` webhook現在可在[!DNL Adobe Commerce as a Cloud Service]的Admin Webhook清單中使用。 使用它來實作[自訂送貨方法](https://developer.adobe.com/commerce/extensibility/starter-kit/checkout/shipping-use-cases#shipping-methods)。<!-- ACCS-478 -->

### 透過產品屬性上傳PDF和其他檔案

新的「檔案」[屬性輸入型別](https://experienceleague.adobe.com/zh-hant/docs/commerce-admin/catalog/product-attributes/attributes-input-types)可讓您建立屬性集，以便上傳檔案（例如PDF）至個別產品。 您可以瀏覽至&#x200B;[!UICONTROL **商店**] > [!UICONTROL **設定**] > [!UICONTROL _目錄_] > [!UICONTROL **產品檔案屬性**]，以設定允許的副檔名和最大檔案大小。<!-- ACCS-535, ACCS-565 -->

### 設定公司自訂屬性

管理員現在可以在[!DNL Commerce Admin]的公司編輯頁面上管理公司自訂屬性。 可從[!DNL Adobe Commerce as a Cloud Service]的管理員UI設定、儲存及驗證自訂屬性。

若要設定公司自訂屬性，請瀏覽至&#x200B;[!UICONTROL **客戶**] > [!UICONTROL **公司**]，並選取要開啟編輯頁面的公司。 然後選取&#x200B;[!UICONTROL **自訂屬性**]&#x200B;索引標籤以新增屬性。
<!-- ACCS-294 -->

### 透過GraphQL訂閱價格和股票警報

EDS店面現在使用[價格與庫存警示](https://experienceleague.adobe.com/zh-hant/docs/commerce-admin/inventory/configuration/product-alerts/alert-setup)。<!-- ACCS-334 -->

此外，還有數種新的GraphQL變動可供訂閱和取消訂閱價格與股票警示：

+++新的GraphQL變動

```graphql
mutation {
  subscribeProductAlertStock(input: { sku: "ADB111" }) {
    success
    message
  }
}
```

```graphql
mutation {
  unsubscribeProductAlertStock(input: { sku: "ADB111" }) {
    success
    message
  }
}
```

```graphql
mutation {
  unsubscribeProductAlertStockAll {
    success
    message
  }
}
```

```graphql
mutation {
  subscribeProductAlertPrice(input: { sku: "ADB112" }) {
    success
    message
  }
}
```

```graphql
mutation {
  unsubscribeProductAlertPrice(input: { sku: "ADB115" }) {
    success
    message
  }
}
```

```graphql
mutation {
  unsubscribeProductAlertPriceAll {
    success
    message
  }
}
```

+++

### 增強功能和錯誤修正

此版本中包括下列選取的增強功能、最佳化和錯誤修正：

* [!UICONTROL Sales] > [!UICONTROL View Orders]公司角色現在可如預期運作。<!-- ACCS-604 -->

* `last_login_at`客戶擴充功能屬性現在可透過REST API使用，可讓整合功能擷取每位客戶的最新登入日期。<!-- ACCS-555 -->

* 修正[!DNL AEM Assets]整合表單建議的問題。<!-- ACCS-209 -->

* 修正共用目錄格線上的大量公司指派和取消指派動作可能會導致錯誤的問題。<!-- CCSAAS-4614 -->

* 修正當相同的產品再次以不同的數量或自訂價格新增到購物車時，自訂購物車定價遭到覆寫的問題。<!-- ACCS-529 -->

* 請購單清單專案UID現在與購物車及願望清單專案UID一致。<!-- ACCS-349 -->

* 修正大型共用目錄可能發生的產品編輯頁面逾時問題。<!-- CCSAAS-4657 -->

* 重新啟用GET `/V1/directory/countries`和GET `/V1/directory/countries/:countryId` REST API端點以進行管理整合，允許使用者端查詢有效的國家/地區資料。<!-- ACCS-518 -->

* 修正使用者擁有大型共用目錄時，REST API中可能發生的逾時問題。<!-- ACCS-4657 -->

* 修正封鎖的B2B公司仍可新增產品至購物車的問題。<!-- ACCS-552 -->

* 如果「客戶」或「公司」網格中有大量資料，則無法再使用匯出按鈕來避免錯誤。<!-- ACCS-320 -->

* 修正附加檔案大小未正確顯示的問題。<!-- ACCS-566 -->

* 修正在[!DNL Commerce Admin]中建立和刪除「檔案」屬性型別的問題。<!-- ACCS-605, ACCS-606 -->

>[!ENDSHADEBOX]


## 2026年3月 — 發行說#1

[!BADGE 生產]{type=Neutral tooltip="列出的專案目前可在生產環境中使用。"}

下列專案已於2026年3月9日發佈到[!DNL Adobe Commerce as a Cloud Service]的生產環境。

>[!BEGINSHADEBOX]

### App Builder AI編碼工具和教學課程

您現在可以使用[AI編碼開發人員工具](https://developer.adobe.com/commerce/extensibility/developer-agent/coding-tools/){target="_blank"}來建立新的[!DNL App Builder]應用程式，並將現有的[!DNL Adobe Commerce] PHP擴充功能轉換成[!DNL App Builder]應用程式。 下列教學課程可示範如何使用工具：

* [教學課程必要條件](./tutorials/tutorial-prerequisites.md)
* [評等擴充功能教學課程](./tutorials/ratings-extension.md)
* [送貨方法擴充功能教學課程](./tutorials/shipping-method-extension.md)

### 透過管理員存取App Builder應用程式管理

[!DNL Commerce Admin]現在包含連結至[應用程式管理](https://developer.adobe.com/commerce/extensibility/app-management/){target="_blank"}的功能表專案，此統一殼層用於管理與Commerce執行個體相關聯的[!DNL App Builder]個應用程式。 這項新增功能由最新的Admin UI SDK更新提供技術支援。<!-- CEXT-5755 -->

### 請求實體建立限制變更

網站、商店和商店檢視次數限制先前上限為50次。 您現在可以提交[支援要求](https://experienceleague.adobe.com/home?lang=zh-Hant&support-tab=home#support)來修改這些限制（如有必要）。<!-- ACCS-398 -->

### 使用結構化錯誤碼自訂店面驗證訊息

[`generateCustomerToken` GraphQL突變](https://developer.adobe.com/commerce/webapi/graphql/schema/customer/mutations/generate-token){target="_blank"}現在會連同錯誤訊息傳回輸入的錯誤碼，讓儲存區域能夠依據失敗原因顯示特定的UI訊息。 可用的錯誤碼包括： `CUSTOMER_MISSING_EMAIL`、`CUSTOMER_MISSING_PASSWORD`、`CUSTOMER_SIGN_IN_INCORRECT_OR_LOCKED`、`CUSTOMER_ACCOUNT_NOT_CONFIRMED`和`CUSTOMER_GENERIC_ERROR`。<!-- ACCS-301 -->

### 傳送購物車和願望清單閒置的自動電子郵件提醒

[電子郵件提醒模組](https://experienceleague.adobe.com/zh-hant/docs/commerce-admin/marketing/communications/email-reminders/email-reminder-rules) (`Magento_Reminder`)目前在[!DNL Adobe Commerce as a Cloud Service]中處於使用中。 它可讓商家建立自動提醒規則，以根據購物車和願望清單閒置狀態觸發傳送給客戶的電子郵件。<!-- CCSAAS-4597 -->

### 訂閱類別刪除事件webhook

`observer.catalog_category_delete_before` webhook現在可在[!DNL Adobe Commerce as a Cloud Service]中使用。 在刪除類別之前使用它來執行邏輯。<!-- CEXT-5862 -->

### 追蹤透過已註冊電子郵件下單的訪客訂單

新的選用商店層級設定可讓客戶[追蹤他們進行的訪客訂單](https://experienceleague.adobe.com/zh-hant/docs/commerce-admin/stores-sales/point-of-purchase/checkout/checkout-guest#allow-guest-order-access-for-registered-emails)。 如果訂單使用的電子郵件地址符合註冊的客戶帳戶，則適用此規定。<!-- ACCS-289 -->

### 增強功能和錯誤修正

此版本中包括下列選取的增強功能、最佳化和錯誤修正：

* 修正某些組織管理員可能無每個租使用者權利而錯誤存取租使用者例項的問題。<!-- ACCS-335 -->

* 修正變更共用目錄時，可能會將使用者登出[!DNL Commerce Admin]的問題。<!-- ACCS-318 -->

* 修正造成部分Webhook欄位在[!DNL Commerce Admin] UI中顯示不正確的問題。<!-- CEXT-5874 -->

>[!ENDSHADEBOX]

## 2026年2月 — 發行說#2

[!BADGE 生產]{type=Neutral tooltip="列出的專案目前可在生產環境中使用。"}

下列專案已於2026年2月24日發佈到[!DNL Adobe Commerce as a Cloud Service]的生產環境。

>[!BEGINSHADEBOX]

### 使用商務事件傳送內容欄位

[!DNL Adobe Commerce as a Cloud Service]現在在事件裝載中支援[內容欄位](https://developer.adobe.com/commerce/extensibility/events/context-fields)，可讓您加入預設不屬於事件的資料。<!-- CEXT-5713 -->

### 使用新的webhook訂閱報價專案儲存事件

`observer.sales_quote_item_save_before` webhook現在可在[!DNL Adobe Commerce as a Cloud Service]中使用。 在儲存報價專案之前，使用它來執行邏輯。<!-- ACCS-346 -->

### 增強功能和錯誤修正

此版本中包括下列選取的增強功能、最佳化和錯誤修正：

* 修正可能導致[!DNL Commerce Admin]產品清單顯示問題的錯誤。 產品清單現在會限製為改善效能而顯示的共用目錄數量。<!-- CCSAAS-1242 -->

* 修正無法新增自訂禮品卡到購物車的GraphQL錯誤。<!-- ACCS-313 -->

>[!ENDSHADEBOX]

## 2026年2月 — 發行說#1

[!BADGE 生產]{type=Neutral tooltip="列出的專案目前可在生產環境中使用。"}

下列專案已於2026年2月10日發佈到[!DNL Adobe Commerce as a Cloud Service]的生產環境。

>[!BEGINSHADEBOX]

### 自訂送貨方法並檢視管理員報表

已對[!DNL Commerce Admin]進行下列增強功能：

* 增強處理序外[出貨webhook裝載](https://developer.adobe.com/commerce/extensibility/starter-kit/checkout/shipping-use-cases#payload)，以包含出貨地址自訂屬性。 這項變更可讓商家實作自訂送貨方法。<!-- ACCS-235 -->

* 已新增管理員報告的存取權，包括[客戶](https://experienceleague.adobe.com/zh-hant/docs/commerce-admin/start/reporting/customer-reports)、[行銷](https://experienceleague.adobe.com/zh-hant/docs/commerce-admin/start/reporting/marketing-reports)、[產品](https://experienceleague.adobe.com/zh-hant/docs/commerce-admin/start/reporting/product-reports)和[銷售](https://experienceleague.adobe.com/zh-hant/docs/commerce-admin/start/reporting/sales-reports)的報告。<!-- CCSAAS-3085 -->

>[!NOTE]
>
>在[!DNL Adobe Commerce as a Cloud Service]中無法使用的報告僅標籤為PaaS （僅[!BADGE PaaS]{type=Informative url="https://experienceleague.adobe.com/zh-hant/docs/commerce/user-guides/product-solutions" tooltip="僅適用於雲端專案（Adobe管理的PaaS基礎結構）和內部部署專案的Adobe Commerce 。"}）。

### 透過REST API擷取自訂商業發票金額

Invoice API現在支援使用擴充功能屬性的[自訂擷取金額](https://experienceleague.adobe.com/zh-hant/docs/commerce-admin/stores-sales/order-management/invoices#custom-capture-amounts)。<!-- ACCS-186, ACCS-197, ACCS-143 -->

>[!NOTE]
>
>由於法律限制，自訂擷取金額僅適用於北美(NA)地區和其他允許付款超額擷取的地區。

### 增強功能和錯誤修正

此版本中包括下列選取的增強功能、最佳化和錯誤修正：

* 修正抵用券格線篩選條件，以顯示透過API或匯入建立的所有自訂抵用券。<!-- CCSAAS-4509 -->

* 修正[!DNL Storefront Compatibility B2B Package]中`setNegotiableQuoteShippingAddress`突變未將手動輸入的地址儲存至客戶通訊錄的問題，即使`save_in_address_book`設定為`true`亦然。<!-- LYNX-1031 -->

<!-- The above change will also be covered by the B2B changelog published on February 13, 2026. -->

* 解決由於與資產角色相關的自訂屬性中`no_selection`值損毀，[!DNL Edge Delivery Services]中無法正確顯示產品影像的問題。<!-- ACAP-1206 -->

* 解決具有空名字或姓氏值的同盟使用者帳戶無法存取Commerce管理員的問題。<!-- ACCS-200 -->

* 簡化資產選擇器的設定，自動提供區域特定的IMS使用者端ID。 商戶不再需要提交支援票證來設定資產選擇器，以將產品類別影像與資產對應。 系統現在會根據Commerce地區，自動使用專屬的IMS使用者端ID。<!-- ACCS-175 -->

* 各種效能和最佳化改善專案。<!-- CCSAAS-4485, CCSAAS-4497, ACCS-196 -->

>[!ENDSHADEBOX]

## 2026年1月

[!BADGE 生產]{type=Neutral tooltip="列出的專案目前可在生產環境中使用。"}

下列專案已於2026年1月20日發佈到[!DNL Adobe Commerce as a Cloud Service]的生產環境。

>[!BEGINSHADEBOX]

### B2B下拉式清單

已對B2B下拉式元件進行下列變更：

* [!DNL Commerce Storefront on Edge Delivery Services]現在包含[B2B放置元件](https://experienceleague.adobe.com/en/tools/commerce-storefront/dropins-b2b/)。 下列B2B下拉式清單現已可供使用：

  * **[公司管理](https://experienceleague.adobe.com/en/tools/commerce-storefront/dropins-b2b/company-management/)** — 啟用Adobe Commerce店面的公司設定檔管理和角色型許可權。
  * **[公司切換器](https://experienceleague.adobe.com/en/tools/commerce-storefront/dropins-b2b/company-switcher/)** — 提供使用者介面元件，讓使用者可在相關聯的多個公司之間切換。
  * **[採購單](https://experienceleague.adobe.com/en/tools/commerce-storefront/dropins-b2b/purchase-order/)** — 管理B2B交易的採購單工作流程、核准規則和採購單歷史記錄。
  * **[報價管理](https://experienceleague.adobe.com/en/tools/commerce-storefront/dropins-b2b/quote-management/)** — 針對具有報價請求、議價及核准工作流程的B2B客戶，啟用可協商的報價。
  * **[請購單清單](https://experienceleague.adobe.com/en/tools/commerce-storefront/dropins-b2b/requisition-list/)** — 提供建立和管理重複購買及大量訂購的請購單清單的工具。

* 已發行B2B店面相容性套件。 此套件增強了[!DNL Adobe Commerce] B2B GraphQL結構描述，以協助改善B2B系統的開發。

<!-- 
* [!DNL Commerce Storefront on Edge Delivery Services] now includes [B2B drop-in components](http://experienceleague.adobe.com/en/tools/commerce-storefront/dropins-b2b/). For a complete list of available B2B drop-in blocks, refer to the [storefront documentation](http://experienceleague.adobe.com/en/tools/commerce-storefront/merchants/b2b-commerce-blocks/).

* Released the [B2B Storefront Compatibility Package](https://experienceleague.adobe.com/en/tools/commerce-storefront/setup/configuration/storefront-compatibility-b2b/). This package enhances the [!DNL Adobe Commerce] B2B GraphQL schema to help improve development on B2B systems. 
-->

### 外部送貨追蹤器的可點按連結

透過[啟用自訂追蹤URL](https://experienceleague.adobe.com/zh-hant/docs/commerce-admin/stores-sales/delivery/shipping-settings#shipment-tracking-urls)，將購物者電子郵件中包含的出貨追蹤號碼從純文字轉換為可點按的連結。 USPS、UPS、FedEx和DHL支援此功能。<!-- See PR #716 in commerce-admin -->

### Google reCAPTCHA企業支援

[!DNL Adobe Commerce as a Cloud Service]個店面現在支援[reCAPTCHA Enterprise](https://experienceleague.adobe.com/zh-hant/docs/commerce-admin/systems/security/captcha/security-google-recaptcha-enterprise)。 此功能透過使用適應性風險分析和機器學習來提供進階機器人保護，以便準確區分人類使用者與自動化機器人。 它可加強網站安全性、防止詐騙活動，並減少垃圾郵件和濫用，以維持受信任的購物體驗。<!-- CCSAAS-4242 -->

### 特定執行個體的管理員存取權

您現在可以[將使用者存取權](./user-management.md#add-users)指派給Admin Console中的個別[!DNL Adobe Commerce as a Cloud Service]執行個體。<!-- CCSAAS-4337 -->
<!-- See PR #332 -->

### 可觀察性

透過[!DNL App Builder]，您可以透過[OpenTelemetry可觀察性](https://developer.adobe.com/commerce/extensibility/observability/)更深入瞭解您的[!DNL Adobe Commerce as a Cloud Service]執行個體，現在可自動使用。 OpenTelemetry提供量度、日誌和追蹤，協助您監控效能、更快地疑難排解問題，以及最佳化店面。 此功能可讓您主動深入分析系統健康狀況，並提升客戶的可靠性。

>[!NOTE]
>
>OpenTelemetry可觀察性需要使用[!DNL App Builder]或其他處理序外擴充(OOPE)方案。

### 型錄價格規則的層級定價

您現在可以使用[目錄價格規則](https://experienceleague.adobe.com/zh-hant/docs/commerce-admin/catalog/products/pricing/product-price-tier#enable-tier-pricing-for-catalog-price-rules)，將階層式定價折扣與目錄規則折扣結合。 此增強功能可讓您建立更具活力和競爭力的定價策略，在獎勵大宗購買的同時套用促銷折扣。 如此可增加吸引客戶、增加訂單價值及促進轉換的彈性。<!-- See PR #708 in commerce-admin -->

### 增強功能和錯誤修正

此版本中包括下列選取的增強功能、最佳化和錯誤修正：

* 解決上傳檔案至S3時可能發生的錯誤。<!-- CCSAAS-4189 -->

* 解決登入Commerce Admin或存取REST API時可能出現的`User is not entitled to access this instance`錯誤。<!-- CCSAAS-4324 -->

* 修正從Newsletter範本格線預覽或佇列新聞稿時發生的錯誤。<!-- CCSAAS-4398 -->

* 修正按一下管理控制面板上的&#x200B;[!UICONTROL **重新載入資料**]&#x200B;按鈕時所發生的`404`錯誤。<!-- CCSAAS-4468 -->

* 解決啟用[!DNL AEM Assets integration]且產品具有影像時，未透過REST API更新產品自訂屬性的問題。<!-- ACAP-1178 -->

* 各種效能和最佳化改善專案。
<!-- CCSAAS-4255 -->
<!-- CCSAAS-4233 -->
<!-- CCSAAS-4220 -->
<!-- CCSAAS-4252 -->
<!-- CCSAAS-4330 -->
<!-- CCSAAS-3669 -->
<!-- CCSAAS-4462 -->

>[!ENDSHADEBOX]

## 2025年11月

>[!BEGINSHADEBOX]

### 增強功能

* [使用者管理](./user-management.md) — 已變更Admin Console中的&#x200B;**產品管理員**&#x200B;角色，以自動更新使用者對Commerce管理員的存取權。<!-- CCSAAS-3012 -->

* 新增使用[GraphQL](https://developer.adobe.com/commerce/webapi/graphql/schema/uploads/)和[REST](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/s3-uploads/)中的預先簽署URL，將可轉讓的報價附件以及與客戶和客戶地址相關的檔案和影像上傳和擷取到Amazon S3的功能。 透過REST，您還可以上傳類別影像。<!-- CCSAAS-3250 -->

* 已將`POST /V1/customers`和`PUT /V1/customers/{customerId}`端點新增至[REST API](https://developer.adobe.com/commerce/webapi/rest/reference/)，以建立和更新客戶。 這些端點需要IMS授權。<!-- CCSAAS-3112 -->

* 新增[`exchangeOtpForCustomerToken`突變](https://developer.adobe.com/commerce/webapi/graphql/schema/customer/mutations/exchange-otp-customer-token) (需要購物者的電子郵件地址和一次性密碼(OTP))，並接收交換的客戶權杖。 此突變通常用於客戶需要使用傳送至其電子郵件或電話的OTP進行驗證的情況。

* 如果在Admin的&#x200B;[!UICONTROL **存放區電子郵件地址**]&#x200B;設定畫面中定義的位址包含結尾為`example.com`的值，Commerce不會傳送電子郵件至此位址。 系統會改為記錄未傳送電子郵件。 <!-- CCSAAS-3533 -->

#### 自訂訂單屬性

* 管理員使用者現在可以直接從「管理員」面板的「訂單檢視」、「編輯」和「建立」畫面檢視和編輯[自訂訂單屬性](https://experienceleague.adobe.com/zh-hant/docs/commerce-admin/stores-sales/order-management/orders/order-processing#custom-order-attributes)。 此增強功能可改善透過GraphQL建立的自訂訂單資料的管理。<!-- CEXT-5044 -->

>[!ENDSHADEBOX]
