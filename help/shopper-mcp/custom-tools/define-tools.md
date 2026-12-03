---
title: 定義自訂工具
description: 定義購物者MCP伺服器自訂工具伺服器的自訂工具，包括工具結構、已驗證的旗標、範例工具和指引。
role: Developer
feature: Storefront, Integration
recommendations: noCatalog
source-git-commit: f23549f512134e441113cd8ac96480d5cc1cada4
workflow-type: tm+mt
source-wordcount: '464'
ht-degree: 0%
---

# 定義自訂工具

使用結構描述和處理常式定義`actions/mcp-tool/tools.js`中的每個自訂工具，然後將其新增到`TOOLS`陣列。 開始之前，請[建立自訂工具伺服器](create-server.md)。

## 工具定義欄位 {#fields}

| 欄位 | 型別 | 必填 | 說明 |
| --- | --- | --- | --- |
| `name` | 字串 | 是 | `tools/call`使用的名稱。 |
| `title`, `description` | 字串 | 否 | 顯示給AI模型和使用者端。 清楚的描述可協助模型選擇工具。 |
| `inputSchema` | Zod原始形狀 | 否 | 工具引數。 SDK會驗證這些變數，並將結構描述發佈為JSON結構描述。 |
| `annotations` | 物件 | 否 | 標準MCP提示，例如`readOnlyHint`。 |
| `authenticated` | 布林值 | 否（預設為`false`） | 當`true`時，處理常式會以`auth`的形式接收呼叫者的`{ token, clientId, scopes }`。 請參閱[已驗證的旗標](#authenticated)。 |
| `handler` | 函式 | 是 | `({ args, auth, logger }) => CallToolResult` |

## 範例：呼叫自訂後端 {#example}

下列工具會查詢產品SKU的自訂企業屬性。 以您自己的邏輯取代後端呼叫。

```js
const { z } = require('zod')

const getCustomAttribute = defineTool({
  name: 'getCustomAttribute',
  title: 'Get custom product attribute',
  description: 'Returns our custom loyalty-tier eligibility for a product SKU.',
  inputSchema: {
    sku: z.string().describe('Product SKU')
  },
  annotations: { readOnlyHint: true, openWorldHint: true },
  authenticated: true,
  handler: async ({ args, auth, logger }) => {
    // auth.token is the caller's IMS access token. Never log or return it.
    const res = await fetch(`https://api.example.com/skus/${encodeURIComponent(args.sku)}`, {
      headers: { Authorization: `Bearer ${auth.token}` }
    })
    if (!res.ok) {
      logger.warn(`lookup failed: ${res.status}`)
      return textResult('Lookup failed.', true)
    }
    return textResult(JSON.stringify(await res.json()))
  }
})

// Register the tool.
const TOOLS = [currentDate, whoAmI, getCustomAttribute]
```

新增工具到`TOOLS`之後，`tools/list`會以此格式發佈它：

```json
{
  "name": "getCustomAttribute",
  "description": "...",
  "inputSchema": {
    "type": "object",
    "properties": { "sku": { "type": "string", "description": "Product SKU" } },
    "required": ["sku"]
  },
  "_meta": { "authenticated": true }
}
```

## 已驗證的旗標 {#authenticated}

`authenticated`欄位控制處理常式是否接收呼叫者的驗證內容：

- 當`authenticated`為`true`時，自訂工具伺服器會將呼叫者的`{ token, clientId, scopes }`傳遞至處理常式，做為`auth`。
- 當`authenticated`為`false`或省略時，處理常式不會接收驗證內容。
- 伺服器載入定義時會拒絕任何非布林值。

自訂工具伺服器一律以`_meta.authenticated`發佈`tools/list`中的旗標，值為`true`或`false`。 這會告訴購物者MCP伺服器哪些工具需要呼叫者的授權標頭轉送。 MCP SDK為自訂資料保留`_meta`，因此SDK使用者端（例如`client.listTools()`）會保留欄位。

>[!IMPORTANT]
>
>將工具的`authenticated`旗標設定為`false`表示其處理常式不會接收呼叫者的驗證內容。 它不會將工具設為公用：每個MCP POST要求仍需要IMS驗證。

## 範例工具 {#example-tools}

產生的`tools.js`檔案包含兩個範例，您可做為模型和煙霧測試目標使用：

| 工具 | `authenticated` | 說明 |
| --- | --- | --- |
| `currentDate` | `false` | 從執行階段時鐘傳回目前日期和時間，可選擇格式化為IANA時區，例如`Europe/Bucharest`。 預設時區為UTC。 |
| `whoAmI` | `true` | 傳回呼叫者的IMS使用者端ID、使用者ID、權杖型別和到期日。 它不會傳回代號本身。 已在啟用範例時包含。 |

## 准則 {#guidelines}

- 僅針對需要呼叫者身分的工具設定`authenticated: true`，例如將`auth.token`轉送至其他API的工具。
- 從不記錄或傳回`auth.token`。
- 若要在處理常式中使用執行階段密碼，請將它新增為`app.config.yaml`中的動作輸入，並從動作引數中讀取它。

## 保護另一個動作 {#protect-action}

若要將相同的IMS保護套用至專案中的其他動作，請使用中介軟體鏈來包裝其處理常式：

```js
const { withMiddleware } = require('../middleware')
const { cors } = require('../middleware/cors')
const { imsAuth } = require('../middleware/ims-auth')

async function handler (params, ctx) { /* ... */ }

exports.main = withMiddleware(handler, [cors(), imsAuth()])
```

## 測試並重新部署 {#redeploy}

1. 使用產生的測試作為模型，在`test/`中為您的工具新增單元測試。
1. 執行`npm test`和`npm run lint`。
1. 執行`aio app deploy`。
1. 如果您的伺服器已經註冊，請[重新整理註冊](register.md#manage)，讓「購物者MCP伺服器」選取已變更的工具定義。

## 下一步 {#next-step}

[註冊自訂工具](register.md)
