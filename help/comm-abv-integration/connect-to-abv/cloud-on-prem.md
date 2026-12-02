---
title: 將[!DNL Adobe Commerce]目錄連線至[!DNL Adobe Brand Visibility]
description: 在檢視商機之前，請將雲端基礎結構、內部部署或Adobe Commerce as a Cloud Service上的Adobe Commerce目錄連線至[!DNL Adobe Brand Visibility]。
role: Admin, User
recommendations: noCatalog
source-git-commit: 804a514d75227867c7f7b25fda62e8b67a35e732
workflow-type: tm+mt
source-wordcount: '251'
ht-degree: 0%
---
# 將[!DNL Adobe Commerce]目錄連線至[!DNL Adobe Brand Visibility]

設定存放區檢視連線，讓[!DNL Adobe Brand Visibility]可以存取您的[!DNL Adobe Commerce]目錄。 核准的目錄擴充已套用至此目錄中的產品欄位。

這些步驟對雲端基礎結構或內部部署上的[!DNL Adobe Commerce]和[!DNL Adobe Commerce as a Cloud Service]是相同的。

<!-- TBD (SME): Confirm which values Adobe Commerce as a Cloud Service users enter for Environment ID (for example, the tenant ID), API Key, Host Name, and Adobe Commerce Endpoint, and where they find them. -->

<!-- TBD (SME): The previous draft of this page said approved catalog enrichments are "stored in Adobe Commerce Optimizer as a layer" for this source. Other pages say they are applied to the Commerce catalog. Confirm which is correct. -->

## 開始之前 {#before-you-begin}

完成[必要條件](../prerequisites.md)，然後向您的Commerce管理員取得下列資訊：

- 存放區檢視URL
- 環境ID
- 網站代碼、商店代碼和商店檢視代碼
- API金鑰
- 主機名稱和[!DNL Adobe Commerce]端點（如果您的環境需要它們）

<!-- TBD (SME): Explain when Host Name and Adobe Commerce Endpoint are required, and where an administrator creates or finds the API key. -->

## 新增商店檢視 {#add-store-view}

1. 在[!DNL Adobe Brand Visibility]中，在左側邊欄上，移至&#x200B;**[!UICONTROL Configuration]** > **[!UICONTROL Brands management]**。
1. 尋找您要設定的品牌，然後按一下其鉛筆圖示。

   ![品牌管理中的品牌卡，鉛筆編輯圖示反白顯示](../assets/brand-management-edit-icon.png)

1. 按一下&#x200B;**[!UICONTROL Manage connections]**。
1. Select **[!UICONTROL Commerce]**&#x200B;索引標籤，然後按一下&#x200B;**[!UICONTROL Add Store View]**。

   ![Commerce設定表單，包含必要的商店檢視URL、環境ID、網站代碼、商店代碼和商店檢視代碼欄位](../assets/abv-commerce-paas-config.png)

1. 填妥欄位。 請參閱[欄位說明](#commerce-connection-fields)。
1. 按一下&#x200B;**[!UICONTROL Save]**。

若要移除存放區檢視設定，請開啟其專案並按一下&#x200B;**[!UICONTROL Delete]**。

## 欄位說明 {#commerce-connection-fields}

| 欄位 | 必填 | 說明 |
| --- | --- | --- |
| [!UICONTROL Store View URL] | 是 | 商店檢視的店面URL，包括任何地區設定或路徑前置詞，例如`https://brand.example.com/fr/`。 |
| [!UICONTROL Environment ID] | 是 | 識別[!DNL Adobe Brand Visibility]所連線的[!DNL Adobe Commerce]環境。 |
| [!UICONTROL Website Code] | 是 | [!DNL Adobe Commerce]網站的程式碼。 |
| [!UICONTROL Store Code] | 是 | [!DNL Adobe Commerce]存放區的代碼。 |
| [!UICONTROL Store View Code] | 是 | [!DNL Adobe Commerce]存放區檢視的程式碼。 |
| [!UICONTROL Host Name] | 否 | 您的[!DNL Adobe Commerce]執行個體的主機名稱。 |
| [!UICONTROL Adobe Commerce Endpoint] | 否 | [!DNL Adobe Commerce]執行個體的URL。 |
| [!UICONTROL API Key] | 是 | 驗證[!DNL Adobe Commerce] API的要求。 按一下&#x200B;**[!UICONTROL Copy]**&#x200B;以複製儲存的金鑰。 |

## 下一步 {#next-steps}

[檢閱擴充機會](../enrich-products/overview.md)。
