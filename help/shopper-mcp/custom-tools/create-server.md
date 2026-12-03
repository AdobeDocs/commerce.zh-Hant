---
title: 建立自訂工具伺服器
description: 使用[!DNL Adobe App Builder]範本為購物者MCP伺服器自訂工具產生、設定、測試和部署IMS驗證的MCP伺服器。
role: Developer
feature: Storefront, Integration
recommendations: noCatalog
source-git-commit: 62592cc7a81ed0c52f9b675f069a1401e60645d6
workflow-type: tm+mt
source-wordcount: '822'
ht-degree: 0%
---

# 建立自訂工具伺服器

當您的需求超出[預設工具](../tools-reference.md)時，自訂工具會將特定企業功能新增到Shopper MCP Server。 您在[!DNL Adobe App Builder]上建立自己的MCP伺服器，將其部署到[!DNL Adobe I/O Runtime]，然後[註冊它](register.md)，讓購物者MCP伺服器將您的工具連同自己的工具一起列出。

此頁面會引導您從[!DNL Adobe App Builder]範本產生伺服器、設定驗證，以及使用範例工具進行部署。 若要新增您自己的工具，請參閱[定義自訂工具](define-tools.md)。

自訂工具支援正在[搶先存取[!DNL Adobe Commerce]在雲端基礎結構和內部部署及[!DNL Adobe Commerce as a Cloud Service]上的](../early-access.md)。 已規劃支援[!DNL Adobe Commerce Optimizer]。

<!-- TBD (SME): Confirm current Adobe Commerce Optimizer support for custom tools with Codrina. The previous draft said "planned for the first half of 2027," which might come from an outdated wiki page. -->

## 範本提供什麼 {#template}

範本可在[!DNL Adobe App Builder]範本目錄中作為`@adobe/generator-app-commerce-merchandising-mcp-custom-tools`使用。 它提供：

- 具有一個Runtime動作`mcp-tool`的[!DNL Adobe App Builder]應用程式，它使用MCP的無狀態可串流HTTP。 它會傳回JSON回應且不使用工作階段。
- 每個請求上的[!DNL Adobe Identity Management Services] (IMS) Token驗證。
- `defineTool()`協助程式可宣告具有Zod輸入結構描述和處理常式的工具，加上兩個範例工具。
- 已部署端點的單元測試、LINT設定和端對端冒煙測試。

## 先決條件 {#prerequisites}

- 您的組織已連線至Shopper MCP Server，並可提早存取自訂工具。 自訂工具可擴充現有連線。 不提供存取購物者MCP伺服器的許可權。 檢視[搶先存取](../early-access.md#request)。
- 目錄資料可透過[!DNL Catalog Service]或[購物者MCP目錄啟用模組](../install-enablement-module.md)取得。
- 已安裝[!DNL Node.js] 22或更新版本。
- 您有[!DNL Adobe I/O CLI] (`aio`)、具有[!DNL Adobe App Builder]存取權的[!DNL Adobe Developer Console]專案和執行階段工作區（中繼或生產）。
- 選用：可進行MCP測試的使用者端，例如cURL、[!DNL MCP Inspector]、[!DNL Cursor]或[!DNL Claude Desktop]。

如需一般資訊，請參閱[[!DNL Adobe App Builder] 總覽](https://developer.adobe.com/app-builder/docs/intro_and_overview/)和[快速入門手冊](https://developer.adobe.com/app-builder/docs/get_started/app_builder_get_started/app-builder-intro)。

## 建立專案 {#create-project}

1. 登入並建立專案資料夾：

   ```bash
   aio login
   mkdir my-commerce-tools
   cd my-commerce-tools
   ```

1. 從範本初始化應用程式：

   ```bash
   aio app init --template @adobe/generator-app-commerce-merchandising-mcp-custom-tools
   ```

1. 回答產生器提示。

   專案名稱（`--project-name`，預設值`commerce-merchandising-mcp`）必須包含1-64個小寫字母、數字或連字型大小，且必須以字母或數字開頭。

1. 安裝相依性；建立您的本機環境檔案，並將專案連結至您的執行階段工作區：

   ```bash
   npm install
   cp .env.example .env
   aio app use
   ```

### 產生獨立專案 {#standalone}

若要產生沒有`aio app init`的專案，請安裝套件和[Yeoman](https://yeoman.io/learning/){target="_blank"}，然後執行產生器：

```bash
npm install -g yo @adobe/generator-app-commerce-merchandising-mcp-custom-tools
yo @adobe/app-commerce-merchandising-mcp-custom-tools --skip-prompt \
  --project-name my-commerce-tools --ims-env prod
```

`--skip-prompt`選項會使用您提供的值，而非提示。

### 將範本新增至現有專案 {#existing-project}

您也可以將範本新增至現有的[!DNL Adobe App Builder]專案。 範本新增`mcp-tool`執行階段動作，它會處理MCP要求並做為伺服器端點。 這會將所需的相依性合併到專案中，並保留您現有的動作和設定。 如果名為`mcp-tool`的動作已經存在，則產生器會停止而不是取代它。 產生器也支援[!DNL Adobe App Builder]動作資料夾、設定路徑和資訊清單全鍵選項。


## 檢閱產生的檔案 {#generated-files}

```text
actions/mcp-tool/      MCP HTTP action, tool definitions, server
actions/middleware/    CORS, IMS authentication, middleware chain
actions/utils.js       Shared action utilities
test/                  Action and middleware unit tests
e2e/                   Deployed-endpoint smoke tests
app.config.yaml        Runtime web action configuration (nodejs:22, raw-http)
.env.example           Environment variable names and IMS defaults; no credentials
README.md              Deployment, client configuration, and custom-tool guide
```

`actions/mcp-tool/`目錄包含：

| 檔案 | 責任 |
| --- | --- |
| `index.js` | HTTP路由、I/O執行階段到Web要求/回應轉換，以及中介軟體鏈結 |
| `server.js` | `createMcpServer()`，註冊工具 |
| `tools.js` | 工具定義(`defineTool()`)和`registerTools()` |

### 伺服器如何處理請求 {#server-behavior}

伺服器使用正式的MCP TypeScript SDK （`McpServer`搭配`WebStandardStreamableHTTPServerTransport`）。 是無狀態：每個要求都會建立新的伺服器和傳輸、回應一律為JSON，而且伺服器不會使用SSE串流或工作階段。 此動作是與`raw-http: true`一起部署，因此要求內文到達傳輸時不會變更。

| 方法 | 行為 | Authentication |
| --- | --- | --- |
| `POST` | 透過SDK處理MCP JSON-RPC訊息或批次。 | 需要IMS權杖 |
| `GET` | 傳回健康情況檢查，例如`{ "status": "healthy", ... }`。 具有`Accept: text/event-stream`的要求傳回`405`。 | 無 |
| `OPTIONS` | 處理CORS預檢要求並傳回`204`。 | 無 |
| `DELETE` | 傳回`200`。 沒有要結束的工作階段。 | 需要IMS權杖 |

因為伺服器沒有狀態，請勿在呼叫之間依賴記憶體中的狀態。

## 設定驗證 {#authentication}

每個MCP `POST`要求都必須包含具有IMS存取權杖的`Authorization`標頭。 只有`GET`健康情況檢查和`OPTIONS`預檢要求是公開的。

在`.env`中設定IMS環境：

```bash
IMS_ENV=prod
```

<!-- TBD (SME): The previous draft said both "Choose the IMS environment that matches the environment that issues your tokens" and "Set IMS_ENV to prod in all cases." Confirm whether any other value is ever valid. -->

伺服器會快取權杖驗證結果長達5分鐘。 在快取其驗證結果時，它可能仍會接受撤銷的Token。 伺服器一律會拒絕過期的權杖。

## 本機測試 {#test}

執行單元測試和篩選：

```bash
npm test
npm run lint
```

`npm test`會執行動作和中介軟體單元測試，並以文字摘要和LCOV格式將`actions/`的涵蓋範圍寫入`coverage/`。 `npm run lint`執行ESLint。

選擇性地在本機執行作業：

```bash
aio app dev
```

透過`aio app dev`，預設會在`localhost:9080`上本機執行動作。 透過`aio app run`，在UI本機執行時，會部署動作並從[!DNL Adobe I/O Runtime]提供服務。 如需詳細資訊，請參閱[aio應用程式開發與aio應用程式執行](https://developer.adobe.com/app-builder/docs/guides/development/#aio-app-dev-vs-aio-app-run)的比較，以及[在 [!DNL Visual Studio Code]](https://developer.adobe.com/app-builder/docs/guides/development/#debugging)中進行偵錯。

## 部署 {#deploy}

建置和部署應用程式：

```bash
aio app build
aio app deploy
```

`aio app deploy`會將所有動作部署到[!DNL Adobe I/O Runtime]，並將任何靜態檔案部署到CDN。 輸出會列出Web動作URL，這是您的MCP端點：

```text
https://<namespace>.adobeioruntime.net/api/v1/web/<runtime-package>/mcp-tool
```

儲存此URL。 您需要它[註冊您的伺服器](register.md)。

若要稍後移除部署，請執行`aio app undeploy`。

## 下一步 {#next-step}

[定義自訂工具](define-tools.md)

## 引用 {#references}

- [範本來源](https://github.com/adobe/commerce-merchandising-mcp-custom-tools-template)
- [模型內容通訊協定TypeScript SDK](https://github.com/modelcontextprotocol/typescript-sdk)
