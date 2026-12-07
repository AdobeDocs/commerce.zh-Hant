---
title: Commerce產品解決方案
description: 瞭解如何使用徽章來識別適用於不同Adobe Commerce解決方案（SaaS、PaaS、內部部署）的檔案。
feature: Paas, Saas
recommendations: noDisplay, noCatalog
hide: true
exl-id: 5ba1fa65-391f-4af7-8c40-d8314ec9d3e5
TQID: 'https://experienceleague.adobe.com/oZhTlFfL9a27vwbBhbSVS2NYptl13DDkYJZcuV0cM5U'
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: ba9e5be9-7de1-4f71-a5d2-baead0e425ee
    internal-label: Security
  - id: 00451af3-7b97-5414-9992-3a6c269e413f
    internal-label: Paas
  - id: d3b92bef-63fa-5031-a925-d04d9362d616
    internal-label: Saas
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: f8a45b24-4be7-4f1b-909b-60d06b483a20
    internal-label: Leader
topic_v2:
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
source-git-commit: 0361b1e5a37dc34cedd49d78c3efe196d6b0d3ca
workflow-type: tm+mt
source-wordcount: '600'
ht-degree: 0%
---
# Adobe Commerce產品解決方案

Adobe提供數種解決方案來滿足電子商務業務的需求。 有關[Experience League](https://experienceleague.adobe.com/zh-hant/docs/commerce)和[Adobe Developer](https://developer.adobe.com/commerce/docs/)網站的Adobe Commerce檔案為客戶提供自助服務資源，以支援所有解決方案。 但是，如果沒有指引，導覽如此大量的內容可能具有挑戰性。

>[!NOTE]
>
>如需[!DNL Adobe Commerce as a Cloud Service] (SaaS)中可用功能的詳細資訊，以及這些功能如何與其他版本的Adobe Commerce (例如[!DNL Adobe Commerce on Cloud]和[!DNL Adobe Commerce on Premises] (PaaS))一致，請參閱[功能比較](../cloud-service/feature-comparison.md)。

## 徽章

徽章可協助您快速識別Commerce檔案與特定產品解決方案的相關性。 當內容僅套用至一個解決方案時，此徽章系統特別實用。

如果顯示徽章，表示內容僅套用至指定的解決方案。 如果未顯示徽章，則表示內容適用於所有Adobe Commerce解決方案。

例如，如果您使用Adobe Commerce as a Cloud Service，您應該忽略關於[安裝](../product-recommendations/install-configure.md#install-product-recommendations) Product Recommendations擴充功能和[設定](../product-recommendations/install-configure.md#configure-product-recommendations) Commerce Services Connector的內容。 當您建立執行個體時，Adobe會自動完成這些步驟。

### 定義

下表定義在Adobe Commerce檔案中顯示的徽章：

>[!BEGINSHADEBOX]

![資訊](../cloud-service/assets/Smock_InfoOutline_18_N.svg)此處說明的徽章特別適用於Adobe Commerce檔案。 它們不代表檔案在其他Adobe Experience Cloud產品中如何使用徽章。

>[!ENDSHADEBOX]

#### 僅[!BADGE SaaS]{type=Positive tooltip="僅適用於Adobe Commerce as a Cloud Service和Adobe Commerce Optimizer專案（Adobe管理的SaaS基礎結構）。"}

此徽章僅識別[Adobe Commerce as a Cloud Service](../cloud-service/overview.md)和[Adobe Commerce Optimizer](../optimizer/overview.md)專案的檔案。 這些專案會在完全受管理的SaaS平台上執行，Adobe會處理更新、安全性和擴充性，讓客戶可以專注於其業務。

#### 僅[!BADGE 個PaaS]{type=Informative tooltip="僅適用於雲端專案（Adobe管理的PaaS基礎結構）和內部部署專案的Adobe Commerce 。"}

此徽章只會識別與Cloud[&#128279;](https://experienceleague.adobe.com/zh-hant/docs/commerce-on-cloud/user-guide/overview)和內部部署專案上的Adobe Commerce相關的檔案。 雲端上的Adobe Commerce專案在預先布建的環境中於雲端原生、完全受管理的平台即服務(PaaS)解決方案上託管，該解決方案具有Adobe Commerce的所有核心功能。 內部部署專案在客戶管理的基礎架構上託管。

>[!NOTE]
>
>除非另有說明，否則此定義也包含根據Magento Open Source程式碼庫自行託管的專案。

#### [!BADGE 藍圖]{type=Neutral tooltip="即將推出"}

此徽章會識別計畫於未來發行的功能檔案。 這些功能目前處於開發或規劃階段，尚未開放一般使用。 藍圖徽章可協助客戶瞭解即將推出的功能，並據此規劃未來的實施。

### 規則

請使用下列規則來瞭解適用於各個Adobe Commerce解決方案的內容：

- **頁面層級徽章**：這些徽章會顯示在頁面頂端（在頁面標題上方）。 它們表示頁面上的&#x200B;_所有_&#x200B;內容僅適用於指定的解決方案。

- **區段層級徽章**：這些徽章會立即顯示在頁面上所有其他標題下方（頁面標題除外）。 註解會指出該區段中的內容僅適用於指定的解決方案。

- **內嵌徽章**：這些徽章會顯示在所有非標題頁面元素中，例如表格、段落和清單。 其會指出該元素中的內容僅適用於指定的解決方案。

>[!NOTE]
>
>徽章旨在互斥。 這表示您不會在同一頁面或區段中看到多個頁面或區段層級徽章。 不過，同一頁面或同一區段中有多個內嵌徽章是可能的。
