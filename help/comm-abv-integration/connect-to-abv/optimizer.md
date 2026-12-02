---
title: 將[!DNL Adobe Commerce Optimizer]目錄連線至[!DNL Adobe Brand Visibility]
description: 將Adobe Commerce Optimizer目錄（包含協力廠商商務目錄的目錄）連線至[!DNL Adobe Brand Visibility]。
role: Admin, User
recommendations: noCatalog
source-git-commit: 804a514d75227867c7f7b25fda62e8b67a35e732
workflow-type: tm+mt
source-wordcount: '287'
ht-degree: 0%
---
# 將[!DNL Adobe Commerce Optimizer]目錄連線至[!DNL Adobe Brand Visibility]

在[!DNL Adobe Brand Visibility]中新增商店檢視，然後與您的技術帳戶管理員合作以連線您的[!DNL Adobe Commerce Optimizer]租使用者。 核准的目錄擴充以名為[!DNL Adobe Brand Visibility]的圖層形式儲存在[!DNL Adobe Commerce Optimizer]中。 您的基礎目錄未變更。

>[!IMPORTANT]
>
>如果您的目錄來自協力廠商商務平台，則這是[協力廠商設定](third-party/overview.md#implementation-lifecycle)的最後一步。 完成[步驟1：擷取目錄](third-party/ingest-catalog.md)和[步驟2：先將擴充的資料同步回](third-party/sync-back.md)。

## 開始之前 {#before-you-begin}

- 完成[必要條件](../prerequisites.md)。
- 確認目錄是否可用且已在[!DNL Adobe Commerce Optimizer]中同步。
- 擁有來自[!DNL Commerce Cloud Manager]的[!DNL Adobe Commerce Optimizer]租使用者ID、地區和環境型別（沙箱或生產）。

<!-- TBD (SME): Confirm whether the catalog view ID is entered anywhere in Adobe Brand Visibility or provided to the Technical Account Manager. -->

## 新增商店檢視 {#add-store-view}

1. 在[!DNL Adobe Brand Visibility]中，在左側邊欄上，移至&#x200B;**[!UICONTROL Configuration]** > **[!UICONTROL Brands management]**。
1. 尋找您要設定的品牌，然後按一下其鉛筆圖示。

   ![品牌管理中的品牌卡，鉛筆編輯圖示反白顯示](../assets/brand-management-edit-icon.png)

1. 按一下&#x200B;**[!UICONTROL Manage connections]**。
1. Select **[!UICONTROL Commerce]**&#x200B;索引標籤，然後按一下&#x200B;**[!UICONTROL Add Store View]**。

   ![Commerce設定表單](../assets/abv-commerce-config.png)

1. 填妥欄位。 請參閱[欄位說明](#field-descriptions)。
1. 按一下&#x200B;**[!UICONTROL Save]**。

若要移除存放區檢視設定，請開啟其專案並按一下&#x200B;**[!UICONTROL Delete]**。

## 連線您的租使用者 {#connect-tenant}

1. 請與您的技術帳戶管理員合作，將[!DNL Adobe Commerce Optimizer]目錄連線至您的[!DNL Adobe Brand Visibility]租使用者。
1. 請等待初始同步或驗證工作完成，然後再依賴目錄或稽核結果來存放區檢視。
1. 驗證[!DNL Adobe Brand Visibility]中是否有目錄和店面資料。

<!-- TBD (SME): Describe how Adobe Brand Visibility shows that the connection is active. -->

## 欄位說明 {#field-descriptions}

| 欄位 | 必填 | 說明 |
| --- | --- | --- |
| [!UICONTROL Store View URL] | 是 | 商店檢視的店面URL，包括任何地區設定或路徑前置詞，例如`https://brand.example.com/`或`https://brand.example.com/fr/`。 [!DNL Adobe Brand Visibility]會將此URL視為目錄和稽核工作流程的領域。 |
| [!UICONTROL Environment ID] | 是 | 識別[!DNL Adobe Brand Visibility]所連線的[!DNL Adobe Commerce Optimizer]環境。 |
| [!UICONTROL Limit maximum characters for product name] | 否 | 產生的產品名稱建議的最大字元數。 |
| [!UICONTROL Limit maximum characters for product description] | 否 | 產生的產品說明建議的最大字元數。 |

<!-- TBD (SME): Confirm that Environment ID here refers to the Adobe Commerce Optimizer environment (the previous draft said "Adobe Commerce on Cloud or on-premises"). Also confirm whether the character-limit options are available only for Adobe Commerce Optimizer. -->

## 下一步 {#next-steps}

[檢閱擴充機會](../enrich-products/overview.md)。
