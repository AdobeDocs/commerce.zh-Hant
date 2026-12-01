---
title: '[!DNL Adobe Brand Visibility]整合的必要條件'
description: 檢閱將商務目錄連線至[!DNL Adobe Brand Visibility]的存取、環境和店面需求。
role: Admin, Developer
recommendations: noCatalog
source-git-commit: 804a514d75227867c7f7b25fda62e8b67a35e732
workflow-type: tm+mt
source-wordcount: '234'
ht-degree: 0%
---
# [!DNL Adobe Brand Visibility]整合的必要條件

連線目錄之前，請先確認這些需求。 若要存取商務目錄整合，請聯絡您的技術客戶經理。

## 所有目錄來源 {#all-sources}

- **布建：**&#x200B;您的組織已布建[!DNL Adobe Brand Visibility]，且您擁有管理品牌連線的許可權。
- **範圍：**&#x200B;您知道要連線的品牌和商店檢視，包括店面URL和任何地區設定或路徑前置詞。
- **環境：**&#x200B;您知道您是設定沙箱還是生產環境。 請勿將沙箱專案連線到生產Commerce資料，除非是有意為之。
- **角色：[!DNL Adobe Experience Cloud]和Commerce中的**&#x200B;使用者角色會為核准部署的人員提供他們在這兩個系統中所需的許可權。
- **可抓取性：**&#x200B;以LLM為導向和代理的機器人可以抓取您要分析的店面URL。 機器人規則、驗證、地理封鎖和重度個人化可能會減少涵蓋範圍。 請參閱[限制和邊界](boundaries-limits.md#crawling)。

## Source特定需求 {#source-specific}

| 目錄來源 | 其他需求 |
| --- | --- |
| 雲端基礎結構或內部部署上的[!DNL Adobe Commerce]，或[!DNL Adobe Commerce as a Cloud Service] | 必要的Commerce服務和目錄連線已啟用且狀況良好。 Commerce管理員可提供環境ID、網站、商店和商店檢視程式碼，以及API金鑰。 |
| [!DNL Adobe Commerce Optimizer] | 目錄可供使用且已在[!DNL Adobe Commerce Optimizer]中同步。 您的技術帳戶管理員可用於完成租使用者連線。 |
| 協力廠商商務平台 | [!DNL Adobe Commerce Optimizer]租使用者、[!DNL Adobe Developer Console]專案和必要的API服務。 請參閱[第三方必要條件](connect-to-abv/third-party/overview.md#prerequisites)。 |

## 下一步 {#next-step}

[選擇連線路徑](connect-to-abv/overview.md)。
