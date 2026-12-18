---
title: 設定購物者驗證
description: 讓購物者從AI代理程式登入其[!DNL Adobe Commerce]帳戶，讓購物者MCP伺服器可以代表他們管理購物車、訂單和設定檔。
role: Admin, Developer
feature: Storefront, Integration
recommendations: noCatalog
source-git-commit: 857146011e06d8c810072e2811dbf4a3a79c82c7
workflow-type: tm+mt
source-wordcount: '1591'
ht-degree: 3%
---

# 設定購物者驗證

購物者驗證可讓購物者從AI代理程式登入其[!DNL Adobe Commerce]帳戶，以便代理程式可以登入購物者的身分傳送要求給購物者MCP伺服器。

[!DNL Adobe Commerce]用作OAuth 2.0授權伺服器。 購物者一律會登入您的店面，因此代理商不會看到購物者的密碼：

1. 代理程式會將購物者傳送至您的店面登入頁面。
1. 購物者登入或建立帳戶。
1. [!DNL Adobe Commerce]傳回一次性授權碼給代理程式。
1. 代理程式會交換存取權杖和重新整理權杖的代碼。
1. 購物者MCP伺服器使用存取權杖呼叫[!DNL Adobe Commerce] GraphQL API。 代號只能呼叫其範圍所涵蓋的GraphQL作業。

此流程使用OAuth 2.0授權代碼與PKCE （代碼交換的校訂金鑰）一起授予。 產品探索不需要購物者驗證。

>[!NOTE]
>
>在[!DNL Adobe Commerce Optimizer]，購物者登入您自己的OAuth 2.0授權伺服器，只有您的自訂工具會收到購物者的代號。 請參閱[設定Adobe Commerce Optimizer的購物者驗證](authentication/aco-merchant.md)，以及代理程式建置者的[設定購物者驗證的AI代理程式](authentication/aco-agent.md)。

## 開始之前 {#before-you-begin}

- 確認您的部署符合[必要條件](prerequisites.md)。
- 確定您的店面和[!DNL Adobe Commerce]執行個體是透過HTTPS提供。
- 僅[!BADGE PaaS]{type=Informative url="https://experienceleague.adobe.com/zh-hant/docs/commerce/user-guides/product-solutions" tooltip="僅適用於雲端專案（Adobe管理的PaaS基礎結構）和內部部署專案的Adobe Commerce 。"} [安裝購物者MCP驗證啟用模組](authentication/install-module.md)。
- 請確定您的管理員角色可以存取「購物者MCP」頁面。 具有所有資源（例如&#x200B;**[!UICONTROL Administrators]**）存取權的角色已具有存取權。 自訂角色不會自動接收新資源。 請參閱[管理員許可權](#admin-permissions)。

## 管理員許可權 {#admin-permissions}

購物者MCP在角色資源樹狀結構的最上層新增&#x200B;**[!UICONTROL Agentic Commerce]**&#x200B;資源。 若要將其授與自訂角色，請前往「**[!UICONTROL System]** > _[!UICONTROL Permissions]_>**[!UICONTROL User Roles]**」，開啟該角色，然後選取「**[!UICONTROL Role Resources]**」標籤上的資源。 檢視[使用者角色](https://experienceleague.adobe.com/zh-hant/docs/commerce-admin/systems/user-accounts/permissions-user-roles)。

>[!NOTE]
>
>[!BADGE 僅限SaaS]{type=Positive url="https://experienceleague.adobe.com/zh-hant/docs/commerce/user-guides/product-solutions" tooltip="僅適用於Adobe Commerce as a Cloud Service專案（Adobe管理的SaaS基礎結構）。"}每個執行個體都包含預設角色。 **[!UICONTROL Administrators (Default)]**&#x200B;和&#x200B;**[!UICONTROL Integrations (Default)]**&#x200B;擁有所有資源的存取權，包括&#x200B;**[!UICONTROL Agentic Commerce]**。 **[!UICONTROL Developers (Default)]**&#x200B;和&#x200B;**[!UICONTROL Users (Default)]**&#x200B;不包含&#x200B;**[!UICONTROL Agentic Commerce]**&#x200B;資源。 您無法重新命名或刪除預設角色，但可以相同方式編輯其資源。 在您按一下「**[!UICONTROL Save Role]**」之前，請開啟「**[!UICONTROL Role Info]**」標籤，然後按一下「**[!UICONTROL Verify Identity with Adobe IMS]**」旁的「**[!UICONTROL Confirm Identity]**」。 在驗證您的Adobe身分之前，不會儲存角色。

| 資源 | 授予的存取權 | 資源ID |
| --- | --- | --- |
| **[!UICONTROL Agentic Commerce]** > **[!UICONTROL OAuth 2.0 Clients]** | **[!UICONTROL OAuth 2.0 Clients]**&#x200B;頁面 | `AdobeCommerce_Oauth2Server::clients` |
| **[!UICONTROL Agentic Commerce]** > **[!UICONTROL Shopper MCP]** | **[!UICONTROL Shopper MCP]**&#x200B;頁面和&#x200B;**[!UICONTROL Stores]** > **[!UICONTROL Settings]** > **[!UICONTROL Configuration]** > **[!UICONTROL Adobe Services]** > **[!UICONTROL Shopper MCP]** | `AdobeCommerce_ShopperMcpEnablement::shopper_mcp` |
| **[!UICONTROL Agentic Commerce]** > **[!UICONTROL Configuration]** | **[!UICONTROL Stores]** > **[!UICONTROL Settings]** > **[!UICONTROL Configuration]** > **[!UICONTROL Adobe Services]** > **[!UICONTROL OAuth2]** | `AdobeCommerce_Oauth2Server::config` |

**[!UICONTROL Agentic Commerce]** > **[!UICONTROL Shopper MCP]**&#x200B;和&#x200B;**[!UICONTROL Agentic Commerce]** > **[!UICONTROL Configuration]**&#x200B;資源會在Commerce設定頁面上顯示「購物者MCP」和「OAuth2」區段，但不會授與頁面本身的存取權。 若要開啟設定頁面(**[!UICONTROL Stores]** > **[!UICONTROL Settings]** > **[!UICONTROL Configuration]**)，角色也需要相同名稱的核心資源。 角色資源樹狀結構中的Select 。

角色變更會在使用者下次登入時生效。 變更角色後，請具有該角色的使用者登出並重新登入。

這些頁面位於不同的功能表中，具體取決於管理員UI：

| 管理員UI | Oauth 2.0使用者端 | 購物者MCP |
| --- | --- | --- |
| Unified Shell UI僅[!BADGE SaaS]{type=Positive tooltip="僅適用於Adobe Commerce as a Cloud Service和Adobe Commerce Optimizer專案（Adobe管理的SaaS基礎結構）。"} | **[!UICONTROL System]** > **[!UICONTROL OAuth 2.0 Clients]** | **[!UICONTROL System]** > **[!UICONTROL Shopper MCP]** |
| 傳統UI | **[!UICONTROL System]** > **[!UICONTROL Agentic Commerce]** > **[!UICONTROL OAuth 2.0 Clients]** | **[!UICONTROL System]** > **[!UICONTROL Agentic Commerce]** > **[!UICONTROL Shopper MCP]** |

## 步驟1：註冊OAuth 2.0使用者端 {#register-client}

OAuth 2.0使用者端會識別要求購物者存取權的應用程式。

1. 在Commerce Admin中，開啟&#x200B;**[!UICONTROL OAuth 2.0 Clients]**&#x200B;頁面。 如需功能表路徑，請參閱[管理員許可權](#admin-permissions)。

1. 按一下&#x200B;**[!UICONTROL New Client]**。

1. 輸入&#x200B;**[!UICONTROL Name]**。 新使用者端處於作用中狀態。

1. 在&#x200B;**[!UICONTROL Redirect URIs]**&#x200B;中，每行輸入一個網址。 每個請求的重新導向URI都必須完全符合其中一個值。

   每個URI都必須是絕對的，而且沒有片段(`#`)。 使用`localhost`、`127.0.0.1`或`[::1]`上的`https`、`http`進行本機測試，或使用`com.example.app:`等私人使用配置進行原生應用程式。

1. 在&#x200B;**[!UICONTROL Allowed Scopes]**&#x200B;中，選取使用者端可要求的範圍。 檢視[領域](#scopes)。

1. 按一下&#x200B;**[!UICONTROL Save Client]**。

   ![OAuth 2.0使用者端表單](assets/oauth2-client-form.png){width="500" zoomable="yes"}

1. 從確認訊息中複製&#x200B;**[!UICONTROL Client ID]**&#x200B;和使用者端密碼。

>[!WARNING]
>
>使用者端密碼只會顯示一次。 將其儲存在密碼管理員中。 切勿將其放在店面程式碼、MCP請求標頭或原始檔控制中。

>[!IMPORTANT]
>
>透過Headless店面登入時，不會要求購物者在同意畫面上核准使用者端。 註冊使用者端會核准每個登入的購物者。 僅註冊您信任的使用者端，並僅授與他們所需的範圍。

<!-- TBD (SME): How the client ID, client secret, and redirect URI are provided to Shopper MCP Server (MCP Registry), and which redirect URI Shopper MCP Server requires. -->

### 範圍 {#scopes}

| 範圍 | 允許代理程式 |
| --- | --- |
| `cart_read` | 閱讀購物者的購物車 |
| `cart_write` | 新增、更新和移除購物車專案，以及結帳 |
| `customer_orders_read` | 閱讀購物者的訂單 |
| `customer_profile_read` | 閱讀購物者的帳戶資訊 |
| `customer_profile_write` | 更新購物者的帳戶資訊 |
| `customer_addresses_read` | 讀取購物者的地址 |
| `customer_addresses_write` | 新增、更新及刪除購物者的地址 |
| `wishlist_read` | 閱讀購物者的願望清單 |

存取權杖只能呼叫繫結至其範圍的GraphQL作業。 其他所有作業都因`graphql-authorization`錯誤而遭到拒絕。 目錄、存放區和CMS查詢不需要範圍。

## 步驟2：設定店面設定 {#storefront-settings}

購物者MCP伺服器會接收每個商店檢視的店面URL和原則URL。 Commerce會使用登入URL將購物者傳送至正確的登入頁面。

1. 在Commerce Admin中，前往「**[!UICONTROL Stores]** > **[!UICONTROL Settings]** > **[!UICONTROL Configuration]** > **[!UICONTROL Adobe Services]** > **[!UICONTROL Shopper MCP]**」。

1. 在&#x200B;**[!UICONTROL Scope]**&#x200B;選擇器中Select商店檢視。

1. 展開&#x200B;**[!UICONTROL Storefront]**&#x200B;區段並檢閱值。 空白欄位會顯示建議值。

   | 欄位 | 說明 |
   | --- | --- |
   | **[!UICONTROL Storefront URL]** | 購物者繼續購物車的店面首頁。 |
   | **[!UICONTROL Sign-in URL]** | 購物者登入以將其帳戶與AI代理連結的店面頁面。 請參閱[步驟3](#sign-in-page)。 [!BADGE 僅限PaaS]{type=Informative url="https://experienceleague.adobe.com/zh-hant/docs/commerce/user-guides/product-solutions" tooltip="僅適用於雲端專案（Adobe管理的PaaS基礎結構）和內部部署專案的Adobe Commerce 。"}建議值是原生登入頁面(`customer/account/login`)，或是[!DNL Fastly] CDN模組設定了服務ID和API權杖，且[!DNL Fastly]服務路由至[!DNL Edge Delivery Services]時的`customer/login`。 |
   | **[!UICONTROL Privacy Policy URL]** | 店面的隱私權原則頁面。 |
   | **[!UICONTROL Terms of Service URL]** | 店面的服務條款頁面。 |

   所有值都必須是絕對`https` URL。

   ![購物者MCP店面設定](assets/shopper-mcp-storefront-settings.png){width="500" zoomable="yes"}

1. 按一下&#x200B;**[!UICONTROL Save Config]**。

   儲存之前，店面URL和登入URL會使用建議值。 隱私權原則和服務條款URL只會在您儲存後發佈。

## 步驟3：準備登入頁面 {#sign-in-page}

登入頁面是代理程式傳送購物者的位置。 頁面在其查詢字串中接收OAuth 2.0要求引數(`response_type`、`client_id`、`redirect_uri`、`scope`、`state`、`code_challenge`、`code_challenge_method`)。

遵循店面指南：

| 店面 | 指南 |
| --- | --- |
| 由[!DNL Edge Delivery Services]提供支援的Commerce店面 | [準備Commerce Storefront登入頁面](authentication/eds-storefront.md) |
| 其他Headless店面 | [準備Headless店面登入頁面](authentication/headless-storefront.md) |
| 僅限Luma店面[!BADGE PaaS]{type=Informative url="https://experienceleague.adobe.com/zh-hant/docs/commerce/user-guides/product-solutions" tooltip="僅適用於雲端專案（Adobe管理的PaaS基礎結構）和內部部署專案的Adobe Commerce 。"} | [準備Luma店面登入頁面](authentication/luma-storefront.md) |

### 在[!DNL Fastly]中路由OAuth 2.0路徑 {#fastly}

僅[!BADGE 個PaaS]{type=Informative url="https://experienceleague.adobe.com/zh-hant/docs/commerce/user-guides/product-solutions" tooltip="僅適用於雲端專案（Adobe管理的PaaS基礎結構）和內部部署專案的Adobe Commerce 。"}

您可以在&#x200B;**[!UICONTROL Stores]** > **[!UICONTROL Settings]** > **[!UICONTROL Configuration]** > **[!UICONTROL Adobe Services]** > **[!UICONTROL OAuth2]** > **[!UICONTROL Issuer]**&#x200B;中設定授權伺服器的簽發者。 如果將此欄位保留為空白，伺服器會使用存放區檢視的安全基底URL。

如果[!DNL Fastly]在相同網域上同時提供您的[!DNL Edge Delivery Services]店面和[!DNL Adobe Commerce]，請設定Fastly將下列路徑的請求路由到[!DNL Adobe Commerce]：

- `/oauth2ac/*`：授權端點
- `/rest/V1/oauth2ac/*`：權杖、撤銷和自省端點
- `/.well-known/oauth-authorization-server`：授權伺服器中繼資料
- `/.well-known/oauth2ac/jwks`：簽署金鑰

如果[!DNL Adobe Commerce]在店面以外的網域上執行，請將&#x200B;**[!UICONTROL Issuer]**&#x200B;設定為店面網域，並將相同的路徑從店面CDN路由至[!DNL Adobe Commerce]。 中繼資料會建置來自簽發者的每個端點。

保留[!DNL Adobe Commerce]傳送的快取標頭：無法快取權杖回應，而且中繼資料和簽署金鑰可在短時間內快取。

## 步驟4：啟動購物者MCP {#activate}

Activation會將您的商店註冊到購物者MCP伺服器，這樣AI代理就可以找到您的店面並登入您的購物者。

1. 在Commerce Admin中，開啟&#x200B;**[!UICONTROL Shopper MCP]**&#x200B;頁面。 如需功能表路徑，請參閱[管理員許可權](#admin-permissions)。

1. 按一下&#x200B;**[!UICONTROL Activate]**。

   **[!UICONTROL Status]**&#x200B;變更為&#x200B;**[!UICONTROL Active]**，且&#x200B;**[!UICONTROL Last published]**&#x200B;顯示啟用的日期和時間。 **[!UICONTROL Registry entry]**&#x200B;列出已發佈的端點和存放區檢視。

   ![購物者MCP頁面](assets/shopper-mcp-activate.png){width="500" zoomable="yes"}

若要在您新增或變更商店檢視或變更店面設定之後套用更新，請按一下&#x200B;**[!UICONTROL Republish]**。

若要停用購物者MCP，請按一下&#x200B;**[!UICONTROL Deactivate]**。  停用不會從登入中移除您的存放區。

Commerce Services Connector環境會決定登入：發佈至生產環境的生產機碼，以及發佈至沙箱的沙箱機碼。 如需登入端點，請參閱[依區域和環境區分的端點](connect.md#endpoints)。

## 步驟5：驗證設定 {#verify}

1. 開啟授權伺服器中繼資料，並確認它傳回`200`您的簽發者、端點和範圍：

   | 部署 | 中繼資料URL |
   | --- | --- |
   | 雲端基礎結構或內部部署[!BADGE 僅限的[!DNL Adobe Commerce]PaaS]{type=Informative url="https://experienceleague.adobe.com/zh-hant/docs/commerce/user-guides/product-solutions" tooltip="僅適用於雲端專案（Adobe管理的PaaS基礎結構）和內部部署專案的Adobe Commerce 。"} | `https://<store-domain>/.well-known/oauth-authorization-server` |
   | [!DNL Adobe Commerce as a Cloud Service]僅[!BADGE SaaS]{type=Positive url="https://experienceleague.adobe.com/zh-hant/docs/commerce/user-guides/product-solutions" tooltip="僅適用於Adobe Commerce as a Cloud Service專案（Adobe管理的SaaS基礎結構）。"} | `https://<tenant-base-url>/public/oauth2ac/metadata` |

   <!-- TBD (SME): Confirm the production public endpoint pattern for Adobe Commerce as a Cloud Service. -->

1. 確認「購物者MCP」頁面顯示&#x200B;**[!UICONTROL Active]**。

1. 在非生產環境中，連線AI代理，要求它顯示您的購物車，並在它將您傳送到店面時登入。 確認代理程式會傳回您的購物車。

中繼資料會列出權杖、撤銷和自省端點、簽署金鑰(JWKS)以及支援的使用者端驗證方法(`client_secret_basic`、`client_secret_post`)。

## 下一步 {#next-step}

[連線到Shopper MCP伺服器](connect.md)
