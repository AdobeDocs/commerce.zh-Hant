---
title: 設定Adobe Commerce Optimizer的購物者驗證
description: 向MCP登入登入登入您的OAuth 2.0授權伺服器和使用者端，將登入結果轉送至MCP驗證伺服器，並讓您的自訂工具要求購物者登入[!DNL Adobe Commerce Optimizer]。
role: Admin, Developer
feature: Storefront, Integration
recommendations: noCatalog
source-git-commit: 22fcfefc59f343a04e289023495023c6b877f90f
workflow-type: tm+mt
source-wordcount: '2542'
ht-degree: 0%
---

# 設定[!DNL Adobe Commerce Optimizer]的購物者驗證

購物者驗證可讓AI代理程式代表登入的購物者呼叫您的自訂工具。 購物者於[!DNL Adobe Commerce Optimizer]登入&#x200B;**您自己的** OAuth 2.0授權伺服器：

- Adobe從未看到購物者的密碼。
- Adobe可取得、加密、儲存及重新整理購物者的代號。 代理程式一律不會收到購物者代號。 他們只會收到登入連結。
- 您的自訂工具會在`X-Tool-Authorization`標頭中接收購物者的存取Token，並像對API的其他任何請求一樣加以驗證。

本頁適用於商家。 代理程式建置器會遵循[為購物者驗證設定AI代理程式](aco-agent.md)。

## 元件 {#components}

| 元件 | 擁有者 | 角色 |
| --- | --- | --- |
| 購物者MCP伺服器 | Adobe | 代理程式呼叫的`/mcp`端點。 驗證代理程式、呼叫您的自訂工具，並要求MCP驗證伺服器提供購物者代號。 |
| MCP登入 | Adobe | 儲存您的OAuth 2.0伺服器和使用者端註冊、您的自訂工具執行階段以及代理程式註冊。 您可呼叫其GraphQL API。 |
| MCP驗證伺服器 | Adobe | 使用PKCE對您的授權伺服器執行OAuth 2.0授權代碼流程、儲存、加密和重新整理購物者權杖，並通知代理程式。 |
| 您的OAuth 2.0授權伺服器 | 商家 | 簽署購物者並向MCP驗證伺服器發出權杖。 |
| 您的重新導向頁面(`redirect_uri`) | 商家 | 在登入後接收授權代碼和狀態，將它們轉送到MCP驗證伺服器，並告訴購物者結果。 |
| AI代理程式 | 代理程式產生器 | 呼叫購物者MCP伺服器、傳送購物者以登入、接收通知並重試。 |

## 運作方式 {#how-it-works}

1. 代理程式會使用其代理程式認證和購物者的工作階段ID (`X-Session-Id`)，呼叫`/mcp`上的其中一個自訂工具。
1. 購物者MCP伺服器會呼叫您的自訂工具執行階段。 呼叫不含購物者權杖，因此您的執行階段回答HTTP `401`。
1. 購物者MCP伺服器要求MCP驗證伺服器取得此租使用者、代理程式和工作階段的權杖。 尚未存在任何專案，因此工具會傳回`auth_required`並附上登入連結(`authorizationUrl`)。
1. 代理程式會顯示購物者的連結，購物者會在您的授權伺服器上登入並同意。
1. 您的授權伺服器會將購物者重新導向至您的`redirect_uri`。 您的後端將查詢字串（未變更）轉送給MCP驗證伺服器回呼。
1. MCP驗證伺服器會在您的權杖端點交換程式碼、儲存權杖，並通知代理程式的webhook (`AUTHORIZED`)。
1. 代理程式會使用相同的`X-Session-Id`重試相同的工具呼叫。 購物者MCP伺服器使用`X-Tool-Authorization: Bearer <shopper-access-token>`再次呼叫您的執行階段。 您的執行階段會驗證權杖並傳回結果。

之後使用相同工作階段ID的呼叫會重複使用權杖。 當伺服器發出重新整理權杖時，MCP驗證伺服器會自動重新整理存取權杖，讓購物者不必再次登入。

>[!NOTE]
>
>購物者代號已繫結至一個租使用者、一個代理程式和一個購物者工作階段。

## 開始之前 {#before-you-begin}

- 您的[!DNL Adobe Commerce Optimizer]執行個體已上線到購物者MCP伺服器。 檢視[搶先存取](../early-access.md)。
- 您擁有適用於購物者的OAuth 2.0授權伺服器，可支援以PKCE (`S256`)和機密使用者端（HTTP基本使用者端驗證）授與授權代碼。
- 您有一個公用HTTPS網站，您可以在其中託管重新導向頁面。
- 您已部署您的自訂工具執行階段。 請參閱[建立自訂工具伺服器](../custom-tools/create-server.md)。
- 您有Adobe提供的OAuth伺服器對伺服器認證，可取得IMS服務權杖。 您將此Token傳送到MCP登入及MCP驗證伺服器回呼。

### 必要資訊 {#required-information}

| 資訊 | 說明 | 範例 |
| --- | --- | --- |
| 租使用者ID | 代理程式在`X-Environment-Id`中傳送之[!DNL Adobe Commerce Optimizer]執行個體的執行個體識別碼。 在每次註冊中使用相同的值。 | `89136eae-ac79-40d7-984c-39baa7dd4e9f` |
| 檢視ID | 您的[!DNL Adobe Commerce Optimizer]檢視識別碼(`X-View-Id`)。 | `<your-view-id>` |
| 店面URL | 店面(`websiteUrl`)的公用HTTPS URL。 | `https://www.example.com` |
| 授權端點 | 購物者登入的HTTPS URL。 | `https://login.example.com/oauth2/authorize` |
| 權杖端點 | 可透過網際網路存取發出權杖的HTTPS URL。 | `https://login.example.com/oauth2/token` |
| 使用者端ID和使用者端密碼 | 您在授權伺服器上為Shopper MCP伺服器建立的機密使用者端。 | `smcp-client` |
| 重新導向URI | 您網站上登入後接收購物者的頁面。 請參閱[步驟6](#redirect-page)。 | `https://www.example.com/oauth/smcp-callback` |
| 範圍（選擇性） | 您的自訂工具所需的OAuth 2.0範圍。 | `openid orders:read` |
| 執行階段URL | [!DNL Adobe I/O Runtime]上自訂工具執行階段的MCP端點。 請參閱[步驟2](#custom-tools)。 | `https://<namespace>.adobeioruntime.net/api/v1/web/<package>/<action>` |
| IMS服務認證 | 用於呼叫MCP登入和MCP驗證伺服器回呼的OAuth伺服器對伺服器認證。 | Adobe/提供 |

### 依環境的端點 {#endpoints}

| 服務 | 生產 | 沙箱 |
| --- | --- | --- |
| 購物者MCP伺服器（代理程式） | `https://commerce-storefront.adobe.io/mcp` | `https://commerce-storefront-sandbox.adobe.io/mcp` |
| MCP登入GraphQL API | 歐盟： `https://eu1.api.commerce.adobe.com/mcp-registry/api/graphql`<br>NA： `https://na1.api.commerce.adobe.com/mcp-registry/api/graphql` | `https://na1-sandbox.api.commerce.adobe.com/mcp-registry/api/graphql` |
| MCP驗證伺服器回呼 | `https://commerce-merchandising-mcp-auth-server.adobe.io/oauth2/callback` | `https://commerce-merchandising-mcp-auth-server-sandbox.adobe.io/oauth2/callback` |

>[!TIP]
>
>在沙箱環境中開始。 註冊是根據環境而定。 當您準備好上線時，請在生產環境中重複這些步驟。

## 步驟1：取得IMS服務權杖 {#ims-token}

使用Adobe在[!DNL Adobe Developer Console]中提供的OAuth伺服器對伺服器認證來要求權杖：

```bash
curl -X POST 'https://ims-na1.adobelogin.com/ims/token/v3' \
  --data-urlencode 'grant_type=client_credentials' \
  --data-urlencode 'client_id=<your-client-id>' \
  --data-urlencode 'client_secret=<your-client-secret>' \
  --data-urlencode 'scope=<your-adobe-scopes>'
```

將每個MCP登入要求以GraphQL `POST`的形式傳送至您環境的登入，在`Authorization: Bearer`標頭中加上權杖。 若要檢查您的存取權，請執行：

```bash
curl -X POST 'https://na1-sandbox.api.commerce.adobe.com/mcp-registry/api/graphql' \
  -H 'Content-Type: application/json' \
  -H 'Authorization: Bearer <ims-service-token>' \
  -d '{"query": "query { getOAuth2ServerTenant(tenantId: \"<tenant-id>\") { tenantId } }"}'
```

回應會傳回`null`，直到您在[步驟3](#register-server)中註冊授權伺服器為止。 將秘密作為GraphQL變數傳遞，而非內嵌。

## 步驟2：註冊您的自訂工具 {#custom-tools}

只有自訂工具才能要求購物者登入[!DNL Adobe Commerce Optimizer]。 請先註冊自訂工具執行階段的MCP端點：

```bash
curl -X POST 'https://na1-sandbox.api.commerce.adobe.com/mcp-registry/api/graphql' \
  -H 'Content-Type: application/json' \
  -H 'Authorization: Bearer <ims-service-token>' \
  -d '{
    "query": "mutation($input: CustomToolsInput!) { onboardCustomTools(input: $input) { success error } }",
    "variables": {
      "input": {
        "tenantId": "<tenant-id>",
        "runtimeUrl": "https://<namespace>.adobeioruntime.net/api/v1/web/<package>/<action>",
        "createdBy": "<your-name>"
      }
    }
  }'
```

登入使用您提供的確切URL，而且不會附加`/mcp`。 在您部署工具變更後，請呼叫`refreshCustomTools(tenantId: "<tenant-id>")`。

<!-- TBD (SME): Link the ACO custom tools setup guide when it is published. -->

## 步驟3：準備您的OAuth 2.0授權伺服器 {#prepare-server}

在您的授權伺服器上建立Shopper MCP Server的&#x200B;**機密使用者端**，並檢查下列需求：

| 需求 | 詳細資料 |
| --- | --- |
| 授權端點 | 支援`response_type=code`與PKCE `S256`的絕對`https://` URL。 它不能已經包含MCP驗證伺服器新增的任何引數(`response_type`、`client_id`、`redirect_uri`、`state`、`code_challenge`、`code_challenge_method`、`scope`)，而且不能包含片段(`#`)。 |
| 重新導向URI | 您的重新導向頁面（[步驟6](#redirect-page)），與您在[步驟5](#register-client)中登入時的完全相同。 |
| 權杖端點 | 公用主機上的絕對`https://` URL。 解析為私人、回送、連結 — 本機或其他保留位址的主機會被拒絕。 接受`grant_type=authorization_code` （含`code`、`redirect_uri`和`code_verifier`）和`grant_type=refresh_token`的表單本文的HTTP基本使用者端驗證(`client_secret_basic`)。 在5秒內回答。 |
| 權杖回應 | 包含非空白的`access_token`和`token_type` `Bearer`。 `expires_in`必須超過5分鐘，因為權杖會在到期前5分鐘重新整理。 若沒有`expires_in`，則假設為30分鐘。 `refresh_token`為選用專案，但建議使用：若未使用，當存取Token過期時，購物者會再次登入。 `scope`是選用專案，若有的話，必須是空格分隔的字串。 已授與的範圍會從其中讀取，否則會從存取權杖(JWT)的`scope`宣告中讀取。 如果您的伺服器授與的範圍比要求的少，登入仍只會以授與的範圍成功。 |
| 範圍（選擇性） | 使用`scopes_supported`在`https://<storefront-host>/.well-known/oauth-authorization-server`發佈授權伺服器中繼資料(RFC 8414)。 登入範圍時，登入會讀取它（[步驟5](#register-client)）。 如果您的授權伺服器執行於店面以外的網域，請將`/.well-known/oauth-authorization-server`從店面CDN路由到授權伺服器。 |

## 步驟4：註冊您的OAuth 2.0授權伺服器 {#register-server}

```bash
curl -X POST 'https://na1-sandbox.api.commerce.adobe.com/mcp-registry/api/graphql' \
  -H 'Content-Type: application/json' \
  -H 'Authorization: Bearer <ims-service-token>' \
  -d '{
    "query": "mutation($input: OAuth2ServerTenantInput!) { registerOAuth2ServerTenant(input: $input) { tenantId authorizationEndpoint tokenEndpoint createdAt lastModifiedAt } }",
    "variables": {
      "input": {
        "tenantId": "<tenant-id>",
        "authorizationEndpoint": "https://login.example.com/oauth2/authorize",
        "tokenEndpoint": "https://login.example.com/oauth2/token",
        "type": "ACO",
        "storefronts": [
          {
            "viewId": "<view-id>",
            "locale": "en_US",
            "websiteUrl": "https://www.example.com",
            "privacyPolicyUrl": "https://www.example.com/privacy",
            "termsOfServiceUrl": "https://www.example.com/terms"
          }
        ]
      }
    }
  }'
```

| 欄位 | 必填 | 附註 |
| --- | --- | --- |
| `tenantId` | 是 | 您的租使用者識別碼(`X-Environment-Id`)。 |
| `authorizationEndpoint` | 是 | 絕對`https://` URL。 請參閱[步驟3](#prepare-server)。 |
| `tokenEndpoint` | 是 | 公用主機上的絕對`https://` URL。 請參閱[步驟3](#prepare-server)。 |
| `type` | 與`storefronts` | `ACO` |
| `storefronts` | 如果您使用範圍 | 每個[!DNL Adobe Commerce Optimizer]檢視一個專案。 每個專案都需要`viewId`。 所有URL都是絕對`https://` URL。 第一個具有`websiteUrl`的店面是用來讀取您的領域中繼資料。 |
| `customerAccountType` | 否 | `GLOBAL`或`WEBSITE`：客戶帳戶的共用方式。 |

>[!CAUTION]
>
>再次登入相同租使用者會取代除`createdAt`以外的每個欄位。 您遺漏的欄位會被清除，因此請一律傳送完整註冊。

## 步驟5：註冊您的OAuth 2.0使用者端 {#register-client}

```bash
curl -X POST 'https://na1-sandbox.api.commerce.adobe.com/mcp-registry/api/graphql' \
  -H 'Content-Type: application/json' \
  -H 'Authorization: Bearer <ims-service-token>' \
  -d '{
    "query": "mutation($input: OAuth2ClientTenantInput!) { registerOAuth2ClientTenant(input: $input) { tenantId redirectUri clientId scopes secretRotatedAt previousSecretExpiresAt createdAt lastModifiedAt } }",
    "variables": {
      "input": {
        "tenantId": "<tenant-id>",
        "redirectUri": "<redirect-uri>",
        "clientId": "<client-id>",
        "clientSecret": "<client-secret>"
      }
    }
  }'
```

- `redirectUri`是&#x200B;**您的**&#x200B;重新導向頁面（[步驟6](#redirect-page)），不是Adobe URL。 它必須與授權伺服器上為使用者端設定的重新導向URI相符。
- 使用者端密碼會在儲存前進行加密，且不會傳回或記錄。
- `scopes`是選用專案。 除了空格、`"`和`\`以外，每個範圍都是1-256個可列印的ASCII字元。 您最多可以註冊50個不同的範圍。 系統會移除重複專案，而範圍會區分大小寫。 先使用店面`websiteUrl`註冊伺服器（[步驟4](#register-server)）：每個範圍都必須列在`https://<websiteUrl-host>/.well-known/oauth-authorization-server`的`scopes_supported`中，這是以5秒逾時讀取且沒有後續重新導向。
- 每個使用者端ID的範圍都是固定的。 若要變更，請在授權伺服器上建立新的使用者端，並註冊其使用者端ID和密碼。

### 登入錯誤 {#registry-errors}

| 程式碼 | 含義 | 該做什麼 |
| --- | --- | --- |
| `BAD_REQUEST` | 欄位遺失或無效，例如`https` URL、無效範圍或不支援的範圍。 訊息會為欄位命名，而非密碼。 | 修正欄位並再次傳送請求。 未儲存任何內容。 |
| `INTERNAL_ERROR` | `Secret encryption is temporarily unavailable, try again later`或其他伺服器錯誤。 | 請稍後再試。 重試是安全的。 |

## 步驟6：託管重新導向頁面 {#redirect-page}

登入後，您的授權伺服器會將購物者的瀏覽器重新導向至您具有`code`和`state`或具有`error`和`state`的`redirect_uri`。 在&#x200B;**您的伺服器**&#x200B;上，頁面必須：

1. 將查詢字串&#x200B;**unchanged**&#x200B;轉送至MCP驗證伺服器回呼`GET https://<mcp-auth-server-host>/oauth2/callback?<original-query-string>` （含`Authorization: Bearer <ims-service-token>`）。
1. 將瀏覽器(`302`)重新導向至其URL有&#x200B;**no** `code`或`state`的結果頁面，並根據結果顯示訊息。 檢視購物者[&#128279;](#shopper-messages)的訊息。 如果購物者重新整理結果頁面，則不會再次傳送回呼。

重新導向處理常式（Node.js和Express）範例：

```javascript
// Your redirect_uri, for example https://www.example.com/oauth/smcp-callback
app.get("/oauth/smcp-callback", async (req, res) => {
  const queryStart = req.originalUrl.indexOf("?");
  const query = queryStart >= 0 ? req.originalUrl.slice(queryStart) : "";
  const response = await fetch(`https://<mcp-auth-server-host>/oauth2/callback${query}`, {
    headers: { Authorization: `Bearer ${await getImsServiceToken()}` },
  });
  const result = await response.json();
  const outcome =
    result.status === "AUTHORIZED" ? "signed-in"
    : result.status === "DENIED" ? "declined"
    : result.error === "invalid_state" ? "expired"
    : "failed";
  // The result page URL carries no code or state, so a refresh does not repeat the callback.
  res.redirect(302, `/oauth/smcp-result?outcome=${outcome}`);
});
```

### 回呼回應 {#callback-responses}

| 狀況 | HTTP | 回應 | 其含義 |
| --- | --- | --- | --- |
| 已登入 | `200` | `{"status":"AUTHORIZED"}` | 會儲存權杖並通知代理程式。 |
| 購物者或您的授權伺服器已拒絕要求 | `200` | `{"status":"DENIED","error":"access_denied"}` （範例） | 不會儲存任何專案並通知代理程式。 `error`是伺服器傳回的OAuth 2.0錯誤碼。 當程式碼不是標準OAuth 2.0錯誤時，則會省略。 |
| 您的伺服器授與的範圍比要求的少 | `200` | `{"status":"AUTHORIZED"}` | Token只會與已授與的範圍一起儲存，並且會通知代理程式。 您的自訂工具會處理需要遺失範圍的呼叫（[步驟7](#custom-tool-responses)）。 檢查您的伺服器授與此使用者端的範圍。 |
| 遺失、重複或額外的`code`或`error` | `400` | `invalid_request` | 轉寄原始查詢字串不變。 |
| 不明、過期或已使用的狀態 | `400` | `invalid_state` | 登入連結的有效期限為10分鐘，且只能使用一次。 開始新的登入。 |
| 您的Token端點已拒絕代碼 | `400` | `invalid_grant` | 開始新的登入。 |
| 使用者端設定錯誤 | `502` | `server_error` | 修正您的註冊或授權伺服器，然後開始新的登入。 請參閱[疑難排解](#troubleshooting)。 |
| 相依性無法使用 | `503` | `temporarily_unavailable` | 開始新的登入。 如果重試傳回`invalid_state`，則表示嘗試已被使用。 |

錯誤回應（`4xx`和`5xx`）為JSON， `{"error": "<code>", "error_description": "..."}`。 此表格顯示`error`程式碼。

### 給購物者的訊息 {#shopper-messages}

針對每個結果向購物者顯示訊息：

| 結果 | 回呼回應 | 建議的訊息 |
| --- | --- | --- |
| 已登入 | `"status": "AUTHORIZED"` | 您已登入。 您可以返回交談。 |
| 已拒絕 | `"status": "DENIED"` | 拒絕存取。 您可以從交談中重試。 |
| 連結已過期或已使用 | `"error": "invalid_state"` | 此連結已過期或已使用。 從交談中要求新的交談。 |
| 任何其他錯誤或無回應 | 任何其他錯誤或逾時 | 無法完成登入。 請再試一次。 |

## 步驟7：讓您的自訂工具要求購物者登入 {#custom-tool-responses}

回答購物者MCP伺服器的每個要求，如下所示：

| 請求 | 回應方式 |
| --- | --- |
| `initialize`, `tools/list` | 正常回應。 永遠不要在此為遺失的購物者回答`401`： `initialize`上的`401`表示購物者MCP伺服器的服務認證已被拒絕。 |
| `tools/call`適用於需要購物者、沒有`X-Tool-Authorization`或具有無效或已過期權杖的工具 | http狀態`401`。 接著，購物者MCP伺服器會啟動購物者登入。 |
| `tools/call`與`X-Tool-Authorization: Bearer <shopper-access-token>` | 針對您的授權伺服器驗證權杖（簽名或內省、到期、對象和範圍）、識別其中的購物者，並傳回結果。 |
| `tools/call`包含有效權杖，但缺少工具所需的範圍 | 說明缺少許可權的一般工具結果。 不要回答`401`，因為再次登入會授予相同的範圍。 |
| `tools/call`針對不需要購物者的工具 | 正常的結果。 |

>[!IMPORTANT]
>
>僅從驗證的Token識別購物者，絕不從工具引數識別。 如果您的執行階段仍在重試時使用權杖回應`401`，則代理程式會接收`auth_unavailable`，而不是新的登入連結。

## 步驟8：驗證設定 {#verify}

1. 查詢您的伺服器註冊並檢查端點和店面：

   ```bash
   curl -X POST 'https://na1-sandbox.api.commerce.adobe.com/mcp-registry/api/graphql' \
     -H 'Content-Type: application/json' \
     -H 'Authorization: Bearer <ims-service-token>' \
     -d '{
       "query": "query($tenantId: String!) { getOAuth2ServerTenant(tenantId: $tenantId) { tenantId authorizationEndpoint tokenEndpoint type storefronts { viewId websiteUrl } } }",
       "variables": { "tenantId": "<tenant-id>" }
     }'
   ```

1. 如果您使用範圍，請檢查`https://<storefront-host>/.well-known/oauth-authorization-server`是否列出這些範圍。

1. 使用代理程式產生器，在沙箱中執行端對端測試：

   1. 呼叫需要購物者的自訂工具，並搭配新的`X-Session-Id`。 預期`auth_required`。
   1. 在瀏覽器中開啟`authorizationUrl`，然後使用測試購物者登入。
   1. 確認您的重新導向頁面顯示成功訊息，且回呼傳回`AUTHORIZED`。
   1. 確認代理程式的webhook會收到具有相同`state`的`{"status": "AUTHORIZED"}`。
   1. 使用相同的`X-Session-Id`重試工具呼叫。 期待購物者的資料。
   1. 稍後使用相同的`X-Session-Id`再次呼叫工具。 不需要新登入。

   您的執行階段僅在重試時接收`X-Tool-Authorization`，而代理程式從未看到購物者代號。

## 維護您的註冊 {#maintain}

| 任務 | 如何 |
| --- | --- |
| 輪換使用者端密碼（建議每年一次） | &#x200B;1. 新增密碼至授權伺服器上的使用者端，並保留舊密碼。<br>2. 呼叫`rotateOAuth2ClientSecret`，如此表格之後所示。 先前密碼仍會作為遞補使用7天。<br>3。 在這7天內從授權伺服器移除舊密碼。 |
| 變更範圍 | 在您的授權伺服器上建立新的使用者端，並註冊其使用者端識別碼和密碼（[步驟5](#register-client)）。 核發至舊使用者端的Token會持續運作，直到過期為止。 |
| 更新端點或店面 | 使用完整的輸入再次註冊（[步驟4](#register-server)）。 |
| 移除購物者驗證 | 呼叫刪除變動，如本表所示。 |

旋轉使用者端密碼：

```bash
curl -X POST 'https://na1-sandbox.api.commerce.adobe.com/mcp-registry/api/graphql' \
  -H 'Content-Type: application/json' \
  -H 'Authorization: Bearer <ims-service-token>' \
  -d '{
    "query": "mutation($secret: String!) { rotateOAuth2ClientSecret(input: { tenantId: \"<tenant-id>\", clientSecret: $secret }) { tenantId clientId secretRotatedAt previousSecretExpiresAt } }",
    "variables": { "secret": "<new-client-secret>" }
  }'
```

移除購物者驗證和自訂工具註冊：

```bash
curl -X POST 'https://na1-sandbox.api.commerce.adobe.com/mcp-registry/api/graphql' \
  -H 'Content-Type: application/json' \
  -H 'Authorization: Bearer <ims-service-token>' \
  -d '{"query": "mutation { deleteOAuth2ClientTenant(tenantId: \"<tenant-id>\") deleteOAuth2ServerTenant(tenantId: \"<tenant-id>\") deleteCustomTools(tenantId: \"<tenant-id>\") { success error } }"}'
```

## 限制和逾時 {#limits}

| 專案 | 值 |
| --- | --- |
| 登入連結(`state`) | 有效期為10分鐘。 只能使用一次。 |
| 存取權杖重新整理 | 到期前5分鐘。 假設沒有`expires_in`，則為30分鐘。 |
| 重新整理權杖保留 | 365天後。 |
| 權杖端點 | 每個請求5秒。 必須位於公用主機上。 |
| 輪換後的使用者端密碼 | 先前的秘密會保留7天作為遞補內容。 |
| 範圍 | 最多50個不同的範圍，每個1-256個字元。 |
| 自訂工具探索 | 15秒，每個回應4 MB，總計8 MB，以及1000個工具。 |

## 疑難排解 {#troubleshooting}

| 問題 | 解決方案 |
| --- | --- |
| 向`BAD_REQUEST`登入領域失敗。 | 請先在有`websiteUrl`的店面註冊伺服器。 `https://<websiteUrl-host>/.well-known/oauth-authorization-server`必須在5秒內接聽（沒有重新導向），並在`scopes_supported`中列出每個領域。 拒絕將相同的使用者端ID註冊到不同的範圍。 使用新使用者端。 |
| 回呼傳回`502` `server_error`。 | 使用者端註冊或授權伺服器設定錯誤。 檢查使用者端識別碼和密碼是否與您的授權伺服器相符，以及權杖端點是否為公用並以`access_token`、`token_type`、`Bearer`和`expires_in`回應，時間超過5分鐘。 |
| 代理程式取得`auth_unavailable`而非登入連結。 | 檢查授權伺服器（[步驟4](#register-server)）和使用者端（[步驟5](#register-client)）是否已針對此租使用者註冊，以及授權端點是否沒有片段(`#`)且尚未包含OAuth 2.0引數，例如`client_id`或`scope`。 也請檢查您的執行階段在重試時是否接受購物者代號。 |
| 回呼傳回`invalid_state`。 | 連結已過期（10分鐘）、已使用，或要求已轉送兩次。 讓代理程式再次呼叫工具以取得新連結。 |

### 常見問題集 {#faq}

**代理程式是否曾看到購物者的密碼或代號？**

不適用。 購物者登入您的授權伺服器。 Adobe會儲存加密的權杖，並只傳送給您的自訂工具。

**哪些工具要求購物者登入？**

只有在`tools/call`回應HTTP `401`的自訂工具。 請參閱[步驟7](#custom-tool-responses)。

**我需要重新整理Token嗎？**

否，但若未提供，每次存取Token過期時，購物者都會再次登入。

**我的Token端點是否可以在私人網路上？**

不適用。 它必須只解析為公用位址、使用`https://`，並且可以從網際網路連線。

## 下一步 {#next-step}

與代理程式建置者共用您的租使用者ID、檢視識別碼和購物者MCP伺服器端點，建置者會遵循[為購物者驗證設定AI代理程式](aco-agent.md)。
