---
title: 設定AI代理以在Adobe Commerce Optimizer上進行購物者驗證
description: 透過MCP登入啟動您的AI代理程式，將代理程式認證和購物者工作階段傳送至購物者MCP伺服器、處理登入要求、接收webhook通知，以及為[!DNL Adobe Commerce Optimizer]商家重試工具呼叫。
role: Developer
feature: Storefront, Integration
recommendations: noCatalog
source-git-commit: 857146011e06d8c810072e2811dbf4a3a79c82c7
workflow-type: tm+mt
source-wordcount: '1091'
ht-degree: 0%
---

# 設定購物者驗證的AI代理程式

使用本指南將購物者登入新增到為[!DNL Adobe Commerce Optimizer]商家呼叫購物者MCP伺服器的AI代理程式。 您將瞭解如何載入代理程式，並在要求中包含其憑證和購物者工作階段ID。 指南也涵蓋如何處理登入要求、接收通知及重試通話

如需流量運作方式及商家設定的專案，請參閱[運作方式](aco-merchant.md#how-it-works)。

## 開始之前 {#before-you-begin}

- 您有Adobe提供的OAuth伺服器對伺服器認證，可取得MCP登入API的IMS服務權杖。 請參閱[取得IMS服務權杖](aco-merchant.md#ims-token)。
- 您有一個可接收webhook通知的公用HTTPS端點。
- 您可以在這裡儲存秘密（代理程式API金鑰），例如秘密管理員。
- 從商家那裡，您有租使用者識別碼(`X-Environment-Id`)和檢視識別碼(`X-View-Id`)。

如需購物者MCP伺服器和MCP登入URL，請參閱[依區域和環境取得端點](../connect.md#get-endpoint)和[端點](../connect.md#endpoints)。

## 步驟1：註冊代理程式 {#register-agent}

使用您的webhook URL在MCP登入上呼叫`onboardAgent`：

```bash
curl -X POST 'https://na1-sandbox.api.commerce.adobe.com/mcp-registry/api/graphql' \
  -H 'Content-Type: application/json' \
  -H 'Authorization: Bearer <ims-service-token>' \
  -d '{"query": "mutation { onboardAgent(input: { webhookUrl: \"https://agent.example.com/smcp/webhook\" }) { agentId apiKey } }"}'
```

- `webhookUrl`是公用主機上的絕對`https://` URL，最多2048個字元。 請參閱[步驟4](#webhook)。
- 回應包含您的`agentId`和`apiKey` （64個小寫十六進位字元）。 一律如傳回般傳送金鑰。
- 代理註冊不與一個商家繫結。 對每個[!DNL Adobe Commerce Optimizer]租使用者使用相同的認證。

>[!WARNING]
>
>API金鑰只會顯示一次。 將其儲存在密碼管理員中。 切勿將其放在原始檔控制、URL或記錄檔中。

## 步驟2：傳送代理程式認證和購物者工作階段 {#headers}

在每次呼叫購物者MCP伺服器時傳送這些標頭：

| 頁首 | 必填 | 值 |
| --- | --- | --- |
| `X-Agent-ID` | 一直 | 您的`agentId`。 |
| `X-Agent-Key` | 一直 | 您的`apiKey`，與註冊時傳回的一模一樣。 |
| `X-Environment-Id` | 一直 | 商家的租使用者ID。 |
| `X-View-Id` | 一直 | 商家的[!DNL Adobe Commerce Optimizer]檢視識別碼。 必須將通話路由為[!DNL Adobe Commerce Optimizer]。 |
| `X-Session-Id` | 工具需要購物者時 | 您購物者交談的識別碼：至少32個字元，來自`A-Z`、`a-z`、`0-9`、`.`、`_`和`-`。 在該交談的每次通話中傳送。 |
| `X-Mcp-Registry` | 一直 | `true`. 然後購物者MCP伺服器會從MCP登入讀取商家註冊。 若沒有此標題，商家的自訂工具便無法載入，購物者登入亦無法使用。 |

```bash
curl -X POST 'https://commerce-storefront-sandbox.adobe.io/mcp' \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H 'X-Agent-ID: <agent-id>' \
  -H 'X-Agent-Key: <agent-api-key>' \
  -H 'X-Environment-Id: <merchant-tenant-id>' \
  -H 'X-View-Id: <merchant-view-id>' \
  -H 'X-Session-Id: <shopper-session-id>' \
  -H 'X-Mcp-Registry: true' \
  -d '{
    "jsonrpc": "2.0",
    "method": "tools/call",
    "params": { "name": "<custom-tool-name>", "arguments": {} },
    "id": 1
  }'
```

- 使用安全的隨機產生器產生工作階段識別碼，例如`python3 -c "import secrets; print(secrets.token_urlsafe(32))"` （43個字元）。
- 將工作階段ID視為工作階段Cookie：無法猜測、從未出現在URL或記錄中，且從未在購物者之間共用。
- 工作階段ID屬於您的代理。 如果其他代理程式傳送相同的工作階段ID，則會取得個別的工作階段及其本身的登入。
- 重複使用相同工作階段ID以重複使用購物者的登入。 當存取權杖到期後5分鐘內，下一次呼叫會重新整理它，或如果沒有可用的重新整理權杖，會要求購物者重新登入。 使用新的工作階段ID來重新開始，例如，當購物者登出或其他購物者使用代理時。
- 遺失或錯誤的代理程式認證傳回HTTP為`401`的`{"error": "unauthorized", "message": "Invalid agent credentials."}`。

## 步驟3：處理登入要求 {#sign-in-requests}

當工具在沒有登入購物者的情況下無法執行時，工具結果為`isError: true`，其文字內容為JSON物件：

```json
{
  "error": "auth_required",
  "authorizationUrl": "https://login.example.com/oauth2/authorize?response_type=code&client_id=...&redirect_uri=...&state=Qm9...&code_challenge=E9M...&code_challenge_method=S256",
  "state": "Qm9...",
  "expiresAt": "2026-01-15T10:10:00.000Z",
  "hint": "The shopper must log in. Send the shopper to authorizationUrl, then retry this tool call with the same X-Session-Id after your webhook is notified for this state."
}
```

| `error` | 時間 | 該做什麼 |
| --- | --- | --- |
| `auth_required` | 購物者尚未登入，或必須重新登入。 | 向購物者顯示`authorizationUrl`。 10分鐘後於`expiresAt`到期。 記住`state`此交談並等待webhook （[步驟4](#webhook)）。 |
| `session_id_required` | `X-Session-Id`遺失或格式錯誤。 | 傳送有效的`X-Session-Id`並重試。 |
| `auth_unavailable` | 登入暫時無法使用，或商家的執行階段拒絕購物者的代號。 | 請稍後再試。 如果錯誤持續發生，請聯絡商家。 |

>[!NOTE]
>
>切勿自行傳遞購物者代號。 工具不接受`auth_token`引數，而且您傳送的`Authorization`標頭絕不會轉送至[!DNL Adobe Commerce]或自訂工具。

## 步驟4：接收webhook通知 {#webhook}

登入完成後，MCP驗證伺服器會傳送：

```http
POST https://agent.example.com/smcp/webhook
Content-Type: application/json

{"tenantId": "<merchant-tenant-id>", "state": "Qm9...", "status": "AUTHORIZED"}
```

| `status` | 時間 | `error` |
| --- | --- | --- |
| `AUTHORIZED` | 購物者已登入且已儲存代號。 | 不存在 |
| `DENIED` | 購物者或商家的授權伺服器已拒絕要求。 | OAuth 2.0錯誤碼，例如`access_denied`或`invalid_scope`。 授權伺服器傳回非標準程式碼時不存在。 |
| `FAILED` | 無法完成登入。 | `invalid_grant`、`temporarily_unavailable`或`server_error` |

- 在5秒內以任何`2xx`回答。 `5xx`個回應、逾時和連線錯誤會重試，從0.5秒開始總共3次嘗試和指數回退。 未重試`3xx`和`4xx`回應，且未遵循重新導向。
- 交付已盡最大努力。 如果沒有收到通知，請讓購物者告訴您他們已經完成，然後仍然重試。
- 使用`tenantId`和`state`尋找交談。

>[!IMPORTANT]
>
>通知未經簽署，且絕不包含代號或工作階段ID。 將它們視為要重試的訊號，而不是登入的證明。

## 步驟5：重試工具呼叫 {#retry}

| 通知 | 下一步 |
| --- | --- |
| `AUTHORIZED` | 使用相同的`X-Session-Id`和標頭重試相同的工具呼叫。 購物者MCP伺服器現在會將購物者的代號傳遞至自訂工具。 |
| `DENIED` | 檢查`error`。 針對`access_denied`或沒有錯誤，請告訴購物者登入已取消。 再次呼叫工具會開始新的登入。 對於`temporarily_unavailable`，請稍後再試。 對於任何其他程式碼，例如`invalid_scope`、`unauthorized_client`或`server_error`，商家必須先修正其組態。 請勿在回圈中重試。 |
| `FAILED` | 若為`invalid_grant`或`temporarily_unavailable`，請再次呼叫工具以開始新的登入。 對於`server_error`，商家必須先修正其設定。 |

## 管理代理程式認證 {#manage}

輪換API金鑰：

```bash
curl -X POST 'https://na1-sandbox.api.commerce.adobe.com/mcp-registry/api/graphql' \
  -H 'Content-Type: application/json' \
  -H 'Authorization: Bearer <ims-service-token>' \
  -d '{"query": "mutation { rotateAgentApiKey(agentId: \"<agent-id>\") { agentId apiKey } }"}'
```

新金鑰只會顯示一次。 前一個金鑰會持續運作，直到快取驗證過期為止，最長約為2分鐘（120秒）。

刪除代理程式：

```bash
curl -X POST 'https://na1-sandbox.api.commerce.adobe.com/mcp-registry/api/graphql' \
  -H 'Content-Type: application/json' \
  -H 'Authorization: Bearer <ims-service-token>' \
  -d '{"query": "mutation { deleteAgent(agentId: \"<agent-id>\") }"}'
```

## 疑難排解 {#troubleshooting}

| 問題 | 解決方案 |
| --- | --- |
| 代理程式取得HTTP `401` `Invalid agent credentials.` | 檢查`X-Agent-ID`和`X-Agent-Key`，並檢查金鑰是否未輪換以及代理程式是否未刪除。 |
| `onboardAgent`或`rotateAgentApiKey`失敗，錯誤為`Agent key generation is temporarily unavailable`。 | 未建立或變更代理程式或金鑰。 請稍後重試呼叫。 |
| `tools/list`中缺少商家的自訂工具。 | 傳送`X-Mcp-Registry: true`。 自訂工具只會從MCP登入載入。 |
| 代理程式取得`auth_unavailable`而非登入連結。 | 檢查您是否傳送`X-Mcp-Registry: true`。 如果您這麼做，則會錯誤設定商家註冊或執行階段。 請參閱[商家疑難排解](aco-merchant.md#troubleshooting)。 |
| webhook從未送達。 | 檢查webhook URL是否為公用`https://` URL、在5秒內回答`2xx`且不會重新導向。 已盡力傳送，因此請仍重試工具呼叫。 |

## 限制 {#limits}

| 專案 | 值 |
| --- | --- |
| 登入連結(`state`) | 有效期為10分鐘。 只能使用一次。 |
| `X-Session-Id` | 來自`A-Z`、`a-z`、`0-9`、`.`、`_`和`-`的至少32個字元。 |
| Webhook | 3次嘗試，每次5秒，從0.5秒以指數回退。 |
| Webhook URL | `https://`，公用主機，最多2048個字元。 |

## 下一步 {#next-step}

[連線到購物者MCP伺服器](../connect.md)，並確認商家的自訂工具出現在`tools/list`中。
