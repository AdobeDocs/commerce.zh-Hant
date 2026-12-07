---
title: 疑難排解Shopper MCP Server
description: 解決常見的Shopper MCP Server連線、工具和自訂工具伺服器問題，並瞭解在您需要協助時如何傳送Adobe。
role: Admin, Developer
feature: Storefront, Integration
recommendations: noCatalog
source-git-commit: 8327f2d45cd404f4421e66a48fa8b05d74e328d4
workflow-type: tm+mt
source-wordcount: '324'
ht-degree: 0%
---

# 疑難排解

使用這些檢查來解決Shopper MCP伺服器連線和自訂工具伺服器的常見問題。

## 連線與工具 {#connection}

| 症狀 | 檢查 |
| --- | --- |
| 驗證或租使用者驗證錯誤 | 驗證端點、環境或租使用者ID，以及部署特定的標頭。 針對雲端基礎結構或內部部署上的[!DNL Adobe Commerce]，確認API金鑰符合選取的環境。 |
| 連線測試失敗 | 檢查網路存取、防火牆規則、TLS支援、端點路徑、請求格式和必要的標頭。 |
| 搜尋工具遺失或失敗 | 確認[!DNL Live Search]已啟用，並且目錄資料可供使用。 |
| 建議工具遺失 | 確認租使用者已啟用[!DNL Product Recommendations]。 |
| 錯誤的產品或存放區資料 | 檢查環境ID以及網站、商店和商店檢視代碼。 |
| 購物車或結帳呼叫失敗 | 確認您的部署支援該工具、有必要的購物車或地址值存在，並在適用時設定`X-Magento-Admin-Endpoint`。 |
| 管理功能表中缺少&#x200B;**[!UICONTROL OAuth 2.0 Clients]**&#x200B;或&#x200B;**[!UICONTROL Shopper MCP]** | 將&#x200B;**[!UICONTROL Agentic Commerce]**&#x200B;資源授與使用者的角色。 自訂角色不會自動接收它們。 請參閱[管理員許可權](authentication.md#admin-permissions)。 |
| `tools/list`中缺少自訂工具 | 執行`php bin/onboard-custom-tools get`以確認註冊，並在部署工具變更後執行`refresh`。 請參閱[註冊自訂工具](custom-tools/register.md)。 |

如需標頭的完整清單，請參閱[連線到購物者MCP伺服器](connect.md#headers)。

## 自訂工具伺服器 {#custom-tools}

| 狀態 | 含義 | 檢查內容 |
| --- | --- | --- |
| `401` | 遺失或格式錯誤的持有人權杖，或無效的或過期的權杖 | Token新鮮度 |
| `503` | 無法連線IMS | 重試，並檢查網路或IMS狀態。 |
| `500` | 未預期的伺服器錯誤 | 動作記錄 |

若要檢視動作記錄檔，請列出最近的啟用並開啟您想要的啟用。 伺服器會在`info`層級記錄IMS拒絕原因。

```bash
aio rt activation list
aio rt activation logs <activation-id>
```

如果您變更`.env`或工具程式碼，請再次執行`aio app deploy`。

## 聯絡Adobe {#contact}

如果問題仍然存在，請聯絡您的[!DNL Adobe Commerce]代表：

- 環境識別碼
- 端點
- 錯誤回應
- 經過淨化處理的請求範例

在傳送機密和客戶資料之前，先對其進行密文處理。
