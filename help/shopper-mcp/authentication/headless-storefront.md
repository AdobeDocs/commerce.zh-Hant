---
title: 準備Headless店面登入頁面
description: 使用[!DNL Adobe Commerce] GraphQL API在自訂Headless店面的登入和建立帳戶頁面上實作AI代理程式的OAuth 2.0移交。
role: Admin, Developer
feature: Storefront, Integration
recommendations: noCatalog
source-git-commit: df4bb2d3f11d1dcae60c8eeb33108b4584601b3a
workflow-type: tm+mt
source-wordcount: '292'
ht-degree: 0%
---

# 準備Headless店面登入頁面

如果您的店面不是在[!DNL Edge Delivery Services]支援的Commerce店面上建置，請在登入和建立帳戶頁面上實施此合約。 這些頁面會使用[!DNL Adobe Commerce] GraphQL API完成OAuth 2.0請求。

1. 從登入頁面的查詢字串讀取要求引數：

   | 引數 | 必填 | 說明 |
   | --- | --- | --- |
   | `response_type` | 是 | 必須為`code`。 |
   | `client_id` | 是 | 在Commerce管理員中註冊的OAuth 2.0使用者端識別碼。 |
   | `redirect_uri` | 是 | 必須與使用者端登入的重新導向URI完全相符。 |
   | `code_challenge` | 是 | PKCE程式碼挑戰。 |
   | `code_challenge_method` | 是 | 必須為`S256`。 |
   | `scope` | 否 | 以空格分隔的領域。 若沒有它，則會套用使用者端的允許範圍。 |
   | `state` | 否 | 未變更傳回給使用者端。 |

1. 當購物者登入或建立帳戶時（例如在`sessionStorage`中）保留引數，以用於目前的瀏覽器分頁。 不包含秘密。

1. 照常將購物者簽入，例如`generateCustomerToken`突變。

1. 呼叫HTTPS上的`issueOauthAuthorizationCode`突變，並在`Authorization: Bearer`標頭中使用客戶權杖：

   ```graphql
   mutation {
     issueOauthAuthorizationCode(input: {
       client_id: "<client_id>"
       redirect_uri: "<redirect_uri>"
       scope: "<scope>"
       state: "<state>"
       code_challenge: "<code_challenge>"
       code_challenge_method: "S256"
     }) {
       redirect_url
     }
   }
   ```

1. 將瀏覽器傳送至`redirect_url`，例如`window.location.assign()`。 URL攜帶`code`、`state`和`iss`，或代理程式處理的OAuth 2.0 `error`。 程式碼只能使用一次，並在5分鐘後過期。

如果突變傳回GraphQL錯誤，請勿重新導向。 改為向購物者顯示錯誤。 當使用者端或重新導向URI無效、請求未使用HTTPS或權杖不是客戶權杖時，就會發生這種情況。

若要讓購物者看見並移除他們連結的代理程式（例如在帳戶頁面上），請使用`customerOauthAuthorizations`查詢和`revokeOauthAuthorization(client_id)`突變。

## 下一步 {#next-step}

返回[設定購物者驗證](../authentication.md#activate)並啟用購物者MCP。
