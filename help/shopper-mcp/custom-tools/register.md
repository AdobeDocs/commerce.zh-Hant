---
title: 註冊自訂工具
description: 使用onboard-custom-tools指令碼將您部署的自訂工具伺服器註冊到Shopper MCP Server，然後重新整理或移除註冊。
role: Admin, Developer
feature: Storefront, Integration
recommendations: noCatalog
source-git-commit: f23549f512134e441113cd8ac96480d5cc1cada4
workflow-type: tm+mt
source-wordcount: '381'
ht-degree: 2%
---

# 註冊自訂工具

在您[部署自訂工具伺服器](create-server.md#deploy)之後，請向購物者MCP伺服器註冊其MCP端點。 註冊會將您的端點新增至您[!DNL Adobe Commerce]執行個體的Commerce Shopper MCP Server Registry。 然後，購物者MCP伺服器會列出您的工具及其預設工具，並在代理程式使用自訂工具時呼叫您的端點。

您可以使用Adobe提供的`bin/onboard-custom-tools`指令碼註冊端點，該指令碼是您從Commerce執行個體執行的。

## 開始之前 {#before-you-begin}

- 部署您的自訂工具伺服器並記下其MCP端點URL。 端點必須在`<namespace>.adobeioruntime.net`或`runtime.adobe.io`上使用HTTPS。 指令碼會拒絕其他主機。
- 將`onboard-custom-tools`指令碼上傳至[!DNL Adobe Commerce]根資料夾中的`bin`資料夾。
- 確認Commerce服務聯結器使用[!DNL Adobe Commerce] JWT認證（`Magento_JWT`模式）。 指令碼會使用這些憑證來簽署請求。 如果聯結器使用IMS技術帳戶認證，指令碼會警告登入可能會拒絕請求。

<!-- TBD (SME): Say where to get the onboard-custom-tools script (for example, from your Adobe Commerce representative or a repository). -->

## 註冊您的端點 {#register}

從[!DNL Adobe Commerce]根資料夾執行這些命令。 以您自己的部署中的端點取代URL。 登入使用您提供的確切URL，而且不會附加`/mcp`。

1. 預覽註冊要求而不進行傳送：

   ```bash
   php bin/onboard-custom-tools onboard --dry-run \
     --runtime-url=https://<namespace>.adobeioruntime.net/api/v1/web/<package>/mcp-tool
   ```

1. 註冊端點：

   ```bash
   php bin/onboard-custom-tools onboard --env=production --created-by="<your-name>" \
     --runtime-url=https://<namespace>.adobeioruntime.net/api/v1/web/<package>/mcp-tool
   ```

   若要將自訂工具伺服器新增至沙箱登入，請使用`--env=sandbox`。

1. 確認註冊和發現的工具：

   ```bash
   php bin/onboard-custom-tools get
   ```

1. 在您的MCP使用者端中，呼叫`tools/list`並確認您的自訂工具已出現。

## 管理註冊 {#manage}

| 任務 | 命令 |
| --- | --- |
| 在您部署工具變更後重新整理工具定義 | `php bin/onboard-custom-tools refresh` |
| 顯示目前的註冊與儲存工具 | `php bin/onboard-custom-tools get` |
| 取代註冊的端點 | 使用新的`--runtime-url`再次執行`onboard` |
| 移除註冊 | `php bin/onboard-custom-tools delete` |

## 命令參考 {#reference}

### 命令 {#commands}

| 命令 | 說明 |
| --- | --- |
| `onboard` | 註冊或取代執行階段URL並擷取其工具。 需要`--runtime-url`。 |
| `refresh` | 從註冊的執行階段擷取更新的工具定義。 |
| `get` | 顯示目前的註冊與儲存工具。 |
| `delete` | 移除註冊。 |

### 選項 {#options}

| 選項 | 說明 |
| --- | --- |
| `--env=production\|sandbox` | 選取Services Connector機碼和登入。 預設為`magento_saas/environment`，然後`production`。 |
| `--runtime-url=<url>` | `onboard`使用的完整MCP端點URL。 指令碼未附加`/mcp`。 |
| `--created-by=<text>` | 與註冊一併儲存的可選作者名稱。 |
| `--tenant-id=<id>` | 覆寫租使用者ID。 預設為服務聯結器環境ID。 |
| `--registry-url=<url>` | 覆寫登入GraphQL端點。 |
| `--dry-run` | 顯示端點、裝載和遮罩的標頭，而不傳送要求。 |
| `-h`, `--help` | 顯示使用狀況。 |

### 登入端點 {#registry-endpoints}

| 環境 | GraphQL端點 |
| --- | --- |
| 生產 | `https://commerce-storefront.adobe.io/mcp-registry/graphql` |
| 沙箱 | `https://commerce-storefront-sandbox.adobe.io/mcp-registry/graphql` |

## 相關主題 {#related}

- [疑難排解](../troubleshooting.md#custom-tools)
