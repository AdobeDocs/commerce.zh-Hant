---
title: 連線到Shopper MCP伺服器
description: 透過識別您的環境、設定必要的標頭、初始化工作階段以及驗證工具，將MCP使用者端連線到Shopper MCP Server。
role: Admin, Developer
feature: Storefront, Integration
recommendations: noCatalog
source-git-commit: 857146011e06d8c810072e2811dbf4a3a79c82c7
workflow-type: tm+mt
source-wordcount: '823'
ht-degree: 1%
---

# 連線到Shopper MCP伺服器

將您的MCP使用者端連線到指派給您環境的購物者MCP伺服器端點，傳送必要的標頭，並驗證是否傳回預期的工具和目錄資料。

## 開始之前 {#before-you-begin}

- 確認您的部署符合[必要條件](prerequisites.md)。
- 針對購物車、訂單和帳戶工具，[設定購物者驗證](authentication.md)。 在[!DNL Adobe Commerce Optimizer]，[設定自訂工具的購物者驗證](authentication/aco-merchant.md)。
- 使用支援HTTP POST和JSON-RPC 2.0的MCP使用者端。
- 在非生產環境中啟動。

## 步驟1：識別環境 {#identify-environment}

尋找您要連線之Commerce執行個體和環境的識別碼。 資料空間和租使用者是隔離的，因此請勿跨環境重複使用識別碼。

| 部署 | 識別碼 | 在哪裡可以找到它 |
| --- | --- | --- |
| 雲端基礎結構或內部部署上的[!DNL Adobe Commerce] | 環境ID或SaaS資料空間ID (UUID) | 在Commerce Admin中，前往「**[!UICONTROL System]** > **[!UICONTROL Services]** > **[!UICONTROL Commerce Services Connector]**」，然後選取生產或非生產資料空間。 |
| [!DNL Adobe Commerce as a Cloud Service] | 租使用者ID或例項ID （短、非UUID值）和儲存格ID | 在[!DNL Commerce Cloud Manager]，或店面GraphQL端點或`config.json`的租使用者區段中。 儲存格ID是您的地區。 例如，在北美為`na1`，而歐洲為`eu1`。 |
| [!DNL Adobe Commerce Optimizer] | 指派的租使用者或執行個體識別碼，以及檢視識別碼(`X-View-Id`) | 與您的[!DNL Adobe Commerce]代表確認這兩個值。 |

## 步驟2：取得端點 {#get-endpoint}

使用指派給您的租使用者與環境的端點。 下列陣列僅供參照。 您指派的端點具有權威性。

| 部署 | 端點模式 |
| --- | --- |
| 雲端基礎結構或內部部署（生產）上的[!DNL Adobe Commerce] | `https://commerce-storefront.adobe.io/mcp` |
| 雲端基礎結構或內部部署（沙盒）上的[!DNL Adobe Commerce] | `https://commerce-storefront-sandbox.adobe.io/mcp` |
| [!DNL Adobe Commerce as a Cloud Service] （`<cell-id>`是您的地區，例如`na1`） | `https://<cell-id>[-sandbox].api.commerce.adobe.com/<tenant-id>/storefront/mcp` |
| [!DNL Adobe Commerce Optimizer] （生產） | `https://commerce-storefront.adobe.io/mcp` |
| [!DNL Adobe Commerce Optimizer] （沙盒） | `https://commerce-storefront-sandbox.adobe.io/mcp` |

### 依區域和環境的端點 {#endpoints}

[!DNL Adobe Commerce as a Cloud Service]和[!DNL Adobe Commerce Optimizer]使用下列MCP登入和MCP驗證伺服器端點進行購物者驗證。 有關「購物者MCP伺服器」端點，請參閱此步驟中的表格。

| 服務 | 生產 | 沙箱 |
| --- | --- | --- |
| MCP登入GraphQL API | `https://<region>1.api.commerce.adobe.com/mcp-registry/api/graphql`，其中`<region>`是您所在地區的雙字母代碼。 請參閱區域[&#128279;](#registry-endpoints)的MCP登入端點。 | `https://na1-sandbox.api.commerce.adobe.com/mcp-registry/api/graphql` |
| MCP驗證伺服器回呼 | `https://commerce-merchandising-mcp-auth-server.adobe.io/oauth2/callback` | `https://commerce-merchandising-mcp-auth-server-sandbox.adobe.io/oauth2/callback` |

沙箱環境僅在北美(NA)提供，因此每個區域都使用北美洲沙箱端點。

#### MCP登入端點（依區域） {#registry-endpoints}

使用租使用者所在地區的生產端點：

| 地區 | 生產MCP登入GraphQL API |
| --- | --- |
| 北美(NA) | `https://na1.api.commerce.adobe.com/mcp-registry/api/graphql` |
| 歐盟 | `https://eu1.api.commerce.adobe.com/mcp-registry/api/graphql` |
| 英國（英國） | `https://uk1.api.commerce.adobe.com/mcp-registry/api/graphql` |
| 新加坡（新加坡） | `https://sg1.api.commerce.adobe.com/mcp-registry/api/graphql` |
| 澳洲（澳洲） | `https://au1.api.commerce.adobe.com/mcp-registry/api/graphql` |
| 印度(IN) | `https://in1.api.commerce.adobe.com/mcp-registry/api/graphql` |
| 日本(JP) | `https://jp1.api.commerce.adobe.com/mcp-registry/api/graphql` |

## 步驟3：收集標頭值 {#headers}

在Commerce管理員的&#x200B;**[!UICONTROL Stores]** > **[!UICONTROL All Stores]**&#x200B;下尋找網站、商店和商店檢視代碼。 複製每個值，與設定完全相同。

如果您搭配[!DNL Adobe Brand Concierge]使用Shopper MCP Server，則會自動擷取網站、商店和商店檢視代碼。

| 頁首 | 說明 | 套用至 |
| --- | --- | --- |
| `X-Environment-Id` | 來自[步驟1](#identify-environment)的識別碼。 | 所有部署均需要 |
| `X-Website-Code` | 要定位的網站。 常見的預設值為`base`。 | 所有部署均需要 |
| `X-Store-Code` | 儲存群組至目標。 | 所有部署均需要 |
| `X-Store-View-Code` | 決定傳回地區設定和相關存放區檢視資料的存放區檢視。 | 所有部署均需要 |
| `X-View-Id` | 檢視用於租使用者路由的識別碼。 | 僅[!DNL Adobe Commerce Optimizer] |
| `X-Api-Key` | 生產或沙箱環境的公用Commerce服務聯結器API金鑰。 | [!DNL Adobe Commerce]僅位於雲端基礎結構或內部部署 |
| `X-Magento-Admin-Endpoint` | Commerce GraphQL URL，通常為商店基底URL加上`/graphql`。 將購物車和結帳請求路由至Commerce後端。 | [!DNL Adobe Commerce]僅位於雲端基礎結構或內部部署 |
| `X-Customer-Group` | 客戶群組ID。 如果省略，則預設為`0`。 | 可選 |
| `X-Agent-ID`, `X-Agent-Key`, `X-Session-Id`, `X-Mcp-Registry` | 代理程式認證、購物者工作階段和登入查閱。 需要`X-Mcp-Registry: true`才能載入商家的自訂工具。 請參閱[為購物者驗證設定AI代理程式](authentication/aco-agent.md#headers)。 | 僅[!DNL Adobe Commerce Optimizer]購物者驗證 |

>[!WARNING]
>
>`X-Api-Key`是公開金鑰，而非Commerce服務聯結器金鑰組的私密一半。 請勿在MCP要求標頭中放入私密金鑰或其他秘密。

## 步驟4：初始化連線 {#initialize}

傳送具有必要標頭的`initialize`要求。 將預留位置取代為您的環境值，並在您的部署需要時新增`X-Api-Key`、`X-Magento-Admin-Endpoint`或`X-View-Id`。

```http
POST /mcp HTTP/1.1
Content-Type: application/json
Accept: application/json, text/event-stream
X-Environment-Id: <environment-or-tenant-id>
X-Website-Code: <website-code>
X-Store-Code: <store-code>
X-Store-View-Code: <store-view-code>

{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "initialize",
  "params": {
    "protocolVersion": "2024-11-05",
    "capabilities": {},
    "clientInfo": {
      "name": "your-agent-name",
      "version": "1.0.0"
    }
  }
}
```

儲存傳回的`Mcp-Session-Id`，並依照您的MCP使用者端要求，將其納入之後的要求。

## 步驟5：驗證連線 {#verify}

1. 呼叫`tools/list`並確認預期的工具已出現。

   工具集因部署、功能啟用和租使用者設定而異。 檢視部署[&#128279;](overview.md#availability)的可用性。

1. 傳送基本`product_search`要求。
1. 確認回應包含[!DNL Adobe Commerce Optimizer]的預期存放區檢視或目錄檢視中的產品。

同時確認下列專案：

- 環境或租使用者ID與網站、商店和商店檢視代碼符合預期商店。
- 目錄同步處理已完成。
- 如果[!DNL Product Recommendations]已啟用，`product_recommendations`會傳回結果。
- 購物車和結帳工具僅在非生產環境中測試。

如果檢查失敗，請參閱[疑難排解](troubleshooting.md)。

## 選用：在自訂網域中路由 {#custom-domain}

您可以使用CDN反向Proxy在您控制的網域（例如`https://yourdomain.com/mcp`）上公開MCP端點。 設定Proxy將`/mcp`路徑路由至Adobe指派的端點，並傳遞或設定必要的標頭。

與您的CDN提供者和[!DNL Adobe Commerce]代表協調設定，然後驗證端點、標題和TLS設定。

## 後續步驟 {#next-steps}

- 檢閱[工具參考](tools-reference.md)。
- [針對特定企業功能建立自訂工具](custom-tools/create-server.md)。
