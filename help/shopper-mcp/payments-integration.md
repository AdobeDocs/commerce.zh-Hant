---
title: 設定[!DNL Google Pay]
description: 透過Shopper MCP Server （含[!DNL Payment Services]）接受[!DNL Google Pay]，包括付款流程、您實作的元件和範常式式碼。
role: Admin, Developer
feature: Storefront, Integration, Payments
recommendations: noCatalog
source-git-commit: 857146011e06d8c810072e2811dbf4a3a79c82c7
workflow-type: tm+mt
source-wordcount: '438'
ht-degree: 0%
---

# 設定[!DNL Google Pay]

購物者可在網路或聊天介面中透過[!DNL Google Pay]付款，或透過代理商代為付款。 購物者MCP伺服器會處理付款的Commerce端。 您的應用程式會收集[!DNL Google Pay]權杖、以[!DNL PayPal]核准該權杖並下訂單。

>[!NOTE]
>
>結帳和付款工具處於[搶先存取](early-access.md)狀態。 透過Shopper MCP Server的[!DNL Google Pay]可在雲端基礎結構或內部部署上供[!DNL Adobe Commerce]使用，以及[!DNL Adobe Commerce as a Cloud Service]，僅限北美(NA)、歐盟(EU)、英國(UK)、新加坡(SG)和澳洲(AU)使用。 印度(IN)和日本(JP)尚未提供此功能。

## 先決條件 {#prerequisites}

- [[!DNL Payment Services]](/help/payment-services/guide-overview.md)已上線，已啟用[[!DNL Google Pay]](/help/payment-services/payments-options.md#google-pay-button)。
- [!DNL Google Pay]付款動作設為&#x200B;**[!UICONTROL Authorize]**&#x200B;或&#x200B;**[!UICONTROL Authorize and Capture]** (**[!UICONTROL Stores]** > _[!UICONTROL Settings]_>**[!UICONTROL Configuration]**>**[!UICONTROL Sales]**>**[!UICONTROL Payment Methods]**>_[!UICONTROL [!DNL Payment Services]]_ > _[!UICONTROL Google Pay]_)。 請參閱[設定 [!DNL Google Pay]](/help/payment-services/configure-admin.md#google-pay)。
- 您有責任遵守[!DNL Google Pay] API服務條款、可接受的使用原則及品牌方針。
- 結帳頁面是透過HTTPS提供。

## 購物者MCP伺服器/提供 {#provided}

| 工具 | 使用 |
| --- | --- |
| `get_payment_configuration` | [!DNL PayPal]使用者端識別碼、商家識別碼和環境 |
| `get_cart` | 購物車總計；確認已設定地址和運送 |
| `create_payment_order` | 建立付款單。 傳回[!DNL PayPal]訂單ID與付款訂單ID |
| `set_payment_method` | 將[!DNL Google Pay]設定為購物車的付款方式 |
| `place_order` | 下訂單。 Commerce授權或擷取付款 |

如需每個工具的詳細資訊，請參閱[工具參考](tools-reference.md#checkout)。

## 您實作的專案 {#implement}

| 元件 | 用途 |
| --- | --- |
| [!DNL Google Pay]設定 | 呼叫[!DNL PayPal] `GetGooglePayConfig`以取得[!DNL Google Pay]要求的閘道設定 |
| 權杖集合 | 網頁： [!DNL Google Pay]按鈕和付款表。 代理程式：代理程式平台傳回`paymentMethodData` |
| 付款核准 | 呼叫[!DNL PayPal] `ApproveGooglePayPayment`以將權杖附加至[!DNL PayPal]順序 |
| 結算 | 在應用程式代碼中依序執行付款步驟 |

## 付款流程 {#payment-flow}

1. 設定購物車上的送貨地址、帳單地址和送貨方法。 檢視來賓結帳的[呼叫順序](tools-reference.md#guest-checkout)。
1. 建置[!DNL Google Pay]請求：先呼叫`get_payment_configuration`，然後呼叫[!DNL PayPal] `GetGooglePayConfig`，將購物車總金額從`get_cart`設為最終價格(`totalPriceStatus: FINAL`)。
1. 收集購物者的[!DNL Google Pay]權杖(`paymentMethodData`)。 在Web上，僅在`isReadyToPay`成功時顯示[!DNL Google Pay]按鈕。
1. 呼叫`create_payment_order`。
1. 使用權杖和[!DNL PayPal]訂單ID呼叫[!DNL PayPal] `ApproveGooglePayPayment`。
1. 使用兩個訂單ID呼叫`set_payment_method`。
1. 撥打`place_order`並傳回訂單號碼。

>[!IMPORTANT]
>
>發生第一次錯誤時停止。 請勿自動重試步驟4至7，因為每個步驟都會建立或變更付款。

## 安全性與付款處理 {#security}

- 只將[!DNL Google Pay]權杖傳送給[!DNL PayPal]。 請勿將其記錄或傳遞至語言模型。
- 在應用程式程式碼中執行結算，而不是作為語言模型選擇的工具呼叫。
- 處理[!DNL PayPal]傳回`PAYER_ACTION_REQUIRED`時的3-D Secure。 範例不包含此內容。

## 測試 {#testing}

- 使用[!DNL PayPal]沙箱。 [!DNL Google Pay]在`TEST`模式下執行。 請參閱[沙箱測試](/help/payment-services/sandbox.md)。
- 使用[!DNL PayPal]的[!DNL Google Pay]測試卡，例如Visa `4566 2015 6284 9481`。
- 瀏覽器允許`http://localhost`進行本機測試。

## 範常式式碼 {#example-code}

`call_tool(name, args)`是您的MCP使用者端呼叫，並傳回剖析後的JSON結果。 代理程式略過瀏覽器範例，並從代理程式平台傳遞`paymentMethodData`給`settle_google_pay`。

### 伺服器(Python) {#server-python}

```python
import httpx

METHOD = "payment_services_paypal_google_pay"
PAYPAL = {"sandbox": "https://www.sandbox.paypal.com", "production": "https://www.paypal.com"}
GOOGLE_ENV = {"sandbox": "TEST", "production": "PRODUCTION"}

GET_CONFIG = """
query getGooglePayConfig($clientId: String!, $merchantId: [String]!,
                         $merchantOrigin: String!) {
  googlePayConfig(clientId: $clientId, merchantId: $merchantId,
                  merchantOrigin: $merchantOrigin) {
    isEligible apiVersion apiVersionMinor countryCode
    allowedPaymentMethods {
      type
      parameters { allowedAuthMethods allowedCardNetworks billingAddressRequired
                   assuranceDetailsRequired billingAddressParameters { format } }
      tokenizationSpecification { type parameters { gateway gatewayMerchantId } }
    }
    merchantInfo { merchantOrigin merchantId }
  }
}"""

APPROVE = """
mutation ApproveGooglePayPayment($paymentMethodData: GooglePayPaymentMethodData!,
    $orderID: String!, $clientID: String!, $productFlow: String) {
  approveGooglePayPayment(paymentMethodData: $paymentMethodData, orderID: $orderID,
    clientID: $clientID, productFlow: $productFlow)
}"""


async def paypal(env, operation, query, variables):
    async with httpx.AsyncClient(timeout=10) as http:
        resp = await http.post(f"{PAYPAL[env]}/graphql?{operation}",
                               json={"query": query, "variables": variables},
                               headers={"x-app-name": "sdk-googlepay"})
    body = resp.json()
    if body.get("errors"):
        raise RuntimeError(f"{operation}: {body['errors'][0].get('message')}")
    return body["data"]


async def merchant(call_tool):
    config = await call_tool("get_payment_configuration", {"location": "CHECKOUT"})
    m = next(m for m in config["methods"] if m["code"] == METHOD)
    return m["provider_config"], m.get("environment") or "sandbox"


async def google_pay_request(call_tool, cart_id, origin):
    provider, env = await merchant(call_tool)
    gp = (await paypal(env, "GetGooglePayConfig", GET_CONFIG, {
        "clientId": provider["client_id"],
        "merchantId": [provider["merchant_id"]],
        "merchantOrigin": origin,  # e.g. "shop.example.com"
    }))["googlePayConfig"]
    if not gp["isEligible"]:
        raise RuntimeError("Merchant is not eligible for Google Pay")

    cart = (await call_tool("get_cart", {"cart_id": cart_id}))["data"]["cart"]
    total = cart["prices"]["grand_total"]
    return {
        "environment": GOOGLE_ENV[env],
        "apiVersion": gp["apiVersion"],
        "apiVersionMinor": gp["apiVersionMinor"],
        "allowedPaymentMethods": gp["allowedPaymentMethods"],
        "merchantInfo": gp["merchantInfo"],
        "transactionInfo": {
            "totalPriceStatus": "FINAL",
            "totalPrice": f"{total['value']:.2f}",
            "currencyCode": total["currency"],
            "countryCode": gp["countryCode"],
        },
    }


async def settle_google_pay(call_tool, cart_id, payment_method_data):
    provider, env = await merchant(call_tool)

    order = await call_tool("create_payment_order", {
        "cart_id": cart_id, "method_code": METHOD,
        "payment_source": "googlepay", "location": "CHECKOUT",
    })

    await paypal(env, "ApproveGooglePayPayment", APPROVE, {
        "paymentMethodData": payment_method_data,
        "orderID": order["id"],
        "clientID": provider["client_id"],
        "productFlow": "CUSTOM_DIGITAL_WALLET",
    })

    await call_tool("set_payment_method", {
        "cart_id": cart_id,
        "payment_method": {"code": METHOD, METHOD: {
            "payments_order_id": order["mp_order_id"],
            "paypal_order_id": order["id"],
            "payment_source": "googlepay",
        }},
    })

    placed = await call_tool("place_order", {"cart_id": cart_id})
    return {"order_number": placed["number"]}
```

### 瀏覽器 {#browser}

```html
<div id="google-pay"></div>
<script src="https://pay.google.com/gp/p/js/pay.js"></script>
<script>
async function post(url, body) {
  const res = await fetch(url, { method: 'POST',
    headers: { 'Content-Type': 'application/json' }, body: JSON.stringify(body) });
  return res.json();
}

async function showGooglePay(cartId) {
  const req = await post('/payments/google-pay/request', { cart_id: cartId });
  const client = new google.payments.api.PaymentsClient({ environment: req.environment });
  const base = { apiVersion: req.apiVersion, apiVersionMinor: req.apiVersionMinor,
                 allowedPaymentMethods: req.allowedPaymentMethods };

  if (!(await client.isReadyToPay(base)).result) return;

  document.getElementById('google-pay').appendChild(client.createButton({
    buttonType: 'pay',
    allowedPaymentMethods: req.allowedPaymentMethods,
    onClick: async () => {
      const data = await client.loadPaymentData({ ...base,
        merchantInfo: req.merchantInfo, transactionInfo: req.transactionInfo });
      const res = await post('/payments/google-pay/complete',
        { cart_id: cartId, payment_method_data: data.paymentMethodData });
      alert(`Order #${res.order_number} placed`);
    },
  }));
}
</script>
```
