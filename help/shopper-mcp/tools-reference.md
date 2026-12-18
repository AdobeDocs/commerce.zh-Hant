---
title: 購物者MCP伺服器工具參考
description: 檢閱Shopper MCP Server提供的產品探索、購物車管理和結帳工具，以及每個工具的相依性和呼叫順序。
role: Developer
feature: Storefront, Integration
recommendations: noCatalog
source-git-commit: afadc9ce864a922e23ec7931137ee6442e2d87e5
workflow-type: tm+mt
source-wordcount: '997'
ht-degree: 0%
---

# 工具參考

購物者MCP伺服器提供產品探索、購物車管理、結帳和付款的工具。 可用的工具取決於您的部署。 檢視部署[&#128279;](overview.md#availability)的可用性。 您連線的即時`tools/list`回應是授權的。

## 產品探索 {#product-discovery}

| 工具 | 用途 | 相依性或附註 |
| --- | --- | --- |
| `product_search` | 使用片語、篩選器、排序和分頁來搜尋產品。 | 需要[!DNL Adobe Commerce]上的[!DNL Live Search]雲端基礎結構或內部部署。 |
| `searchable_attributes` | 列出可用於篩選和排序的屬性代碼。 | 需要[!DNL Adobe Commerce]上的[!DNL Live Search]雲端基礎結構或內部部署。 在搜尋篩選條件中使用這些屬性代碼。 |
| `product_facets` | 傳回搜尋內容的可用篩選值和計數。 | 需要[!DNL Adobe Commerce]上的[!DNL Live Search]雲端基礎結構或內部部署。 |
| `search_categories` | 尋找片語的候選類別。 | 需要[!DNL Adobe Commerce]上的[!DNL Live Search]雲端基礎結構或內部部署。 |
| `product_data` | 依確切的SKU擷取產品詳細資料。 | 目錄資料必須可供使用。 如果您需要尋找SKU，請先搜尋。 |
| `product_variants` | 擷取可設定產品的變體與選項組合。 | 目錄資料必須可供使用。 |
| `categories_data` | 依類別ID擷取類別和最多三個層級的子代。 | 使用Commerce類別資料。 |
| `product_recommendations` | 擷取產品和頁面內容的建議單位。 | 需要[!DNL Adobe Commerce]上的[!DNL Product Recommendations]雲端基礎結構或內部部署。 |

## 購物車管理 {#cart-management}

作用於已登入購物者的購物車的購物車工具需要購物者驗證。 訪客購物車流程不需要驗證。

針對MCP登入中具有OAuth 2.0使用者端的租使用者，請改為傳送`X-Agent-ID`、`X-Agent-Key`和`X-Session-Id`，然後MCP取得權杖。 檢視必要標頭的[完整清單](./authentication/aco-agent.md#headers)。 MCP可能傳回：

- `auth_required`：開啟`authorizationUrl`，並在webhook確認登入後重試
- `session_id_required`
- `agent_auth_required`
- `auth_unavailable`

| 工具 | 用途 | 相依性或附註 |
| --- | --- | --- |
| `add_to_cart` | 視需要建立訪客購物車並新增產品。 | 儲存傳回的購物車ID，以供後續作業使用。 |
| `get_cart` | 擷取購物車內容、專案詳細資料和總計。 | 需要購物車ID。 |
| `remove_from_cart` | 依購物車專案UID的專案移除購物車專案。 | 需要購物車ID和專案UID。 |
| `update_cart_items` | 變更現有購物車專案的數量。 數量`0`會移除專案。 | 需要購物者代號。 |
| `merge_guest_cart` | 在購物者登入後，將訪客購物車移至購物者的購物車。 如果購物者的作用中購物車是空的，則會將訪客購物車指派給購物者，並保持其結帳狀態(merge_strategy： &quot;assigned&quot;)；否則，訪客專案會合併到購物者的購物車中，且訪客購物車會停用(merge_strategy： &quot;merged&quot;)。 | 需要購物者代號。 |

## 結帳與付款 {#checkout}

只有北美(NA)、歐盟(EU)、英國(UK)、新加坡(SG)和澳洲(AU)才有[提早存取](early-access.md)的結帳和付款工具。 印度(IN)和日本(JP)尚未提供這些選項。 檢視[地區可用性](early-access.md#regions)。

| 工具 | 用途 | 相依性或附註 |
| --- | --- | --- |
| `set_guest_email` | 設定訪客購物車上的電子郵件地址。 | 用於訪客簽出。 |
| `set_shipping_address` | 設定購物車的送貨地址。 | 在擷取送貨方法之前必須先完成。 |
| `get_available_shipping_methods` | 擷取購物車的送貨方法。 | 請先設定送貨地址。 |
| `set_shipping_method` | Select送貨方法。 | 使用`get_available_shipping_methods`傳回的方法。 |
| `set_billing_address` | 設定帳單地址，或指出帳單地址與送貨地址相符。 | 在您擷取付款方式並下訂單之前需要此專案。 |
| `get_available_payment_methods` | 擷取購物車可用的付款方法。 | 請先設定帳單地址。 |
| `get_payment_configuration` | 列出為店面位置啟用的[[!DNL Payment Services]](/help/payment-services/guide-overview.md)付款方法，例如結帳或購物車。 唯讀。 不需要購物車。 | 需要[!DNL Payment Services]。 在`create_payment_order`之前呼叫它以確認是否已啟用公事包方法。 如果回應包含`capability`值，則不會為該位置啟用方法。 |
| `create_payment_order` | 建立購物車的[!DNL Payment Services] ([!DNL PayPal])訂單。 | 需要[!DNL Payment Services]。 在`set_payment_method`之前呼叫任何公事包方法（[!DNL Google Pay]、[!DNL Apple Pay]或[!DNL PayPal]智慧型按鈕）。 非等冪：每個呼叫都會建立新的[!DNL PayPal]順序，因此請勿在逾時或錯誤之後重試，直到您確認先前的呼叫失敗為止。 |
| `set_payment_method` | Select付款方法。 | 使用為Commerce存放區設定的方法。 若為[!DNL Payment Services]公事包方法，請傳遞`create_payment_order`傳回的`mp_order_id`和`id`。 |
| `get_payment_order` | 擷取[!DNL Payment Services] ([!DNL PayPal])訂單的狀態。 唯讀。 | 需要[!DNL Payment Services]。 在呼叫`place_order`之前，先確認狀態為`APPROVED`。 如果狀態仍為`CREATED`，則購物者尚未確認付款，且`place_order`失敗。 |
| `place_order` | 提交購物車作為訂單。 | 無法復原。 需要購物車專案、帳單地址和付款方法。 除非購物車是虛擬的，否則還需要運送地址和運送方法。 |
| `guest_order` | 依訂單編號、電子郵件及帳單姓氏擷取來賓訂單詳細資料。 | 詳細資料必須符合順序。 |
| `guest_order_by_token` | 依據`place_order`傳回的訂單Token擷取客體訂單詳細資料。 | 當您有權杖時，請使用該權杖而非`guest_order`。 它適用於每個Commerce版本，而`guest_order`所需的查閱欄位在發行版本之間有所不同。 |
| `customer_orders` | 擷取已登入客戶的訂單、最新的優先訂單，或依訂單編號完整擷取一份訂單的詳細資料。 | 需要購物者代號。 對已註冊的客戶使用它而非`guest_order`，因為訪客訂單查詢不會傳回他們的訂單。 僅從連線的商店檢視傳回訂單。 |

<!-- TBD (SME): The place_order response example shows only order_number and order_date. Confirm that place_order returns the order token used by guest_order_by_token. Also confirm whether create_payment_order requires the shopper token for guest carts (the source says both "requires the shopper token" and "auth_token can be empty for guest carts"). -->

付款工具會選取已針對Commerce商店設定的付款方法。 [!DNL Payment Services]個公事包方法使用其他工具。 請參閱[設定 [!DNL Google Pay]](payments-integration.md)和[付款服務公事包付款的通話訂單](#wallet-payments)。 如需其他付款處理整合，請連絡您的[!DNL Adobe Commerce]代表。

### 來賓結帳的呼叫順序 {#guest-checkout}

1. 設定具有`set_guest_email`的來賓電子郵件。
1. 使用`set_shipping_address`設定送貨地址。
1. 使用`get_available_shipping_methods`擷取送貨方法，然後使用`set_shipping_method`選取一個方法。
1. 設定帳單地址為`set_billing_address`。
1. 使用`get_available_payment_methods`擷取付款方法，然後使用`set_payment_method`選取付款方法。
1. 與購物者檢閱購物車並取得其確認。
1. 與`place_order`一起提交訂單。

>[!CAUTION]
>
>`place_order`是不可逆的。 呼叫前，請務必先取得購物者的確認。

### [!DNL Payment Services]個錢包付款的通話訂單 {#wallet-payments}

針對[!DNL Google Pay]、[!DNL Apple Pay]和[!DNL PayPal]智慧型按鈕，請將[來賓結帳呼叫訂單](#guest-checkout)的步驟5取代為下列步驟：

1. 確認已使用`get_payment_configuration`啟用公事包方法。
1. 使用`create_payment_order`建立[!DNL Payment Services]訂單，並儲存傳回的`id`和`mp_order_id`。
1. 請購物者確認錢包中的付款。
1. 使用`set_payment_method`設定付款方式。 傳遞`mp_order_id`為`payments_order_id`，傳遞`id`為`paypal_order_id`。
1. 確認訂單狀態為`APPROVED`且`get_payment_order`。

然後與購物者檢閱購物車並與`place_order`提交訂單。

如需完整的[!DNL Google Pay]流程，包括應用程式發出的[!DNL PayPal]呼叫和範常式式碼，請參閱[設定 [!DNL Google Pay]](payments-integration.md)。

<!-- TBD (SME): Confirm whether the shopper confirms the payment in the wallet before or after set_payment_method. -->

## 自訂工具 {#custom-tools}

您註冊的自訂工具會與預設工具一起出現在`tools/list`中。 請參閱[建立自訂工具伺服器](custom-tools/create-server.md)。
