---
title: '[!DNL Adobe Commerce Optimizer Connector]發行說明'
description: 瞭解[!DNL Adobe Commerce Optimizer Connector]發行說明，包括目錄同步和匯出的新功能、錯誤修正和已知問題。
autotag-review: '2026-06-17T15:08:59.000Z'
feature: Release Notes
TQID: 'https://experienceleague.adobe.com/6NeLAfThvIWIyV4Y6OWtL8V9mC7lPy7UH-Zli8E-WEk'
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
  - id: b974b164-8a4e-43b8-a9e2-8e67ec131677
    internal-label: Commerce on Prem
  - id: cdf0c6dd-1717-4e20-9530-a24eee57088b
    internal-label: Commerce on Cloud
feature_v2:
  - id: f08fa0de-a550-4acd-b570-f81cf1d03aaf
    internal-label: Commerce ecosystem
  - id: e7dae43f-215c-4cdf-90d3-c5a461a6e669
    internal-label: Admin tools and workspace
  - id: adedf70c-c1e1-5734-acdc-c5c43b114964
    internal-label: Release Notes
subfeature_v2:
  - id: dad884f1-e840-49a1-970e-2f965bdbc410
    internal-label: Extensions
  - id: a40ebd6b-b542-4432-a730-1803ef74518d
    internal-label: Data Transfer
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
  - id: f8a45b24-4be7-4f1b-909b-60d06b483a20
    internal-label: Leader
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
source-git-commit: d5196ad9e89d07f203b04e5a376c57ba7b18ce77
workflow-type: tm+mt
source-wordcount: '672'
ht-degree: 0%
---
# Adobe Commerce Optimizer Connector發行說明

以下版本說明說明[!DNL Adobe Commerce Optimizer Connector]的所有版本，包括：

![新](../assets/new.svg)新功能
![已修正問題](../assets/fix.svg)修正和改良
![已知問題](../assets/bug.svg)已知問題

## 2026版本

### 1.2.2版本

_2026年12月4日_

![修正](../assets/fix.svg) **已改善API要求的URL驗證。** 此修正可減少認證向非預期目的地公開的風險。<!--MDEE-1495-->

### 1.2.1版

_2026年10月19日_

![修正](../assets/fix.svg) **保留的類別同步化行為**-Adobe Commerce Optimizer聯結器會保留URL路徑，並將檢視程式碼儲存為類別摘要識別碼，以維持正確的同步化。 當類別在類別樹狀結構中移動時，新路徑會同步化，先前的路徑會被移除。<!--MDEE-1473-->

### 1.2.0版本

_2026年10月13日_

![修正](../assets/fix.svg)啟用付款服務的存放區摘要。 <!--MDEE-1459-->
![修正](../assets/fix.svg)產品影片現在已同步處理至[!DNL Adobe Commerce Optimizer]，保留其已設定的排序順序。<!--DATA-7320-->

### 1.1.1版本

_2026年9月30日_

![修正](../assets/fix.svg)產品影像順序會保留在商務體驗中 — 現在[!DNL Adobe Commerce Optimizer Connector]會將每個產品影像的排序順序同步至Adobe Commerce Optimizer，因此產品影像會以預期的順序顯示。<!--MDEE-1468-->

### 1.1.0版本

_2026年9月2日_

![新的](../assets/new.svg) **類別屬性現在包含在目錄同步中** - [!DNL Adobe Commerce Optimizer Connector]現在會將類別屬性及其中繼資料同步至[!DNL Adobe Commerce Optimizer]，因此自訂類別屬性可用於銷售。<!--MDEE-1373-->

### 1.0.17版

_2026年9月1日_

![修正](../assets/fix.svg) **為擁有多個商店檢視的商店加快目錄同步處理速度**- [!DNL Adobe Commerce Optimizer Connector]現在會先依商店檢視篩選產品和類別，再擷取摘要資料，而不是擷取每個商店檢視並在之後捨棄無關的結果。 此更新大幅減少具有許多存放區檢視的目錄的同步和重新同步時間。<!--MDEE-1441-->

### 1.0.16版

_2026年8月7日_

![修正](../assets/fix.svg) **目錄同步不再停留在無效的設定上** — 修正了如果[!DNL Adobe Commerce Optimizer Connector]設定遺失或無效，目錄同步處理可能會無限期執行的問題。 同步現在完成並記錄警告，而非繼續執行。<!--MDEE-1413-->

![修正](../assets/fix.svg) **更可靠的[!DNL Adobe Commerce Optimizer]管理員要求** — 修正[!DNL Adobe Commerce Optimizer Connector]可能對[!DNL Adobe Commerce Optimizer]個管理員要求使用不正確URL的問題，此問題可能導致這些要求失敗。<!--COMOPT-2288-->

![修正](../assets/fix.svg) **更可靠的重新整理和修補程式作業** — 修正重新整理和修補程式作業可能針對錯誤環境的問題，此問題可能導致要求失敗。<!--COMOPT-2288-->

### 1.0.15版

_2026年7月10日_

![修正](../assets/fix.svg)已新增排序支援至類別摘要。<!--MDEE-1409-->

### 1.0.14版本

_2026年6月11日_

![修正](../assets/fix.svg) **PHP 8.5相容性** - [!DNL Adobe Commerce Optimizer Connector]現在支援PHP 8.5，因此您可以升級[!DNL Adobe Commerce]環境，而不會中斷聯結器功能或目錄同步處理。<!--MDEE-1388-->

![修正](../assets/fix.svg) **貨幣變更後價格簿更新** — 貨幣變更後，更新的價格會自動反映在Adobe Commerce Optimizer中。<!--MDEE-1384-->

![修正](../assets/fix.svg) **導覽遵循已停用或隱藏的父類別** — 來自已停用或隱藏類別階層的產品不再意外出現在導覽體驗中。<!--MDEE-1385-->

![修正](../assets/fix.svg) **中繼更新後一致的類別URL** — 套用中繼更新後，類別連結和導覽仍會維持正確。<!--MDEE-1395-->

### 1.0.13版本

_2026年5月6日_

![修正](../assets/fix.svg) **已改善[!DNL Adobe Commerce Optimizer Connector]設定指示** — 已更新Commerce管理員中的[!DNL Adobe Commerce Optimizer]設定頁面，以連結至&#x200B;_[!DNL Adobe Commerce Optimizer Connector]整合指南_。
<!--COMOPT-1922-->

![修正](../assets/fix.svg) **[!DNL Adobe Commerce Optimizer Connector]中繼資料增強功能** - [!DNL Adobe Commerce Optimizer Connector]現在會在中繼資料標頭中包含已安裝版本。 這項改善可讓團隊快速識別在疑難排解或支援工作期間使用的聯結器版本。<!--MDEE-1323-->

### 1.0.12版

_2026年4月2日_

![新的](../assets/new.svg) **已在`saas:resync`命令中新增類別摘要的支援** — 您現在可以使用`saas:resync` CLI命令輕鬆重新整理並檢視您最新的類別資料：

```shell
bin/magento saas:resync --feed=categories
```

### 1.0.11版

_2026年3月10日_

![已修正問題](../assets/fix.svg)修正相容性問題，當[!DNL Adobe Commerce Optimizer Connector]安裝在[!DNL Adobe Commerce]執行個體上時，會封鎖從Commerce管理員&#x200B;**[!UICONTROL System]**&#x200B;與&#x200B;**[!UICONTROL Configuration]**&#x200B;功能表存取[!DNL Commerce Services Connector]設定頁面。  現在，您可以在同時安裝兩個擴充功能時存取[!DNL Commerce Services Connector]設定頁面。<!--MDEE-1322-->


### 1.0.10版本

_2026年3月9日_

![修正](../assets/fix.svg)如果您在完成聯結器設定之前存取&#x200B;**[!UICONTROL Data Feed Sync Status]**&#x200B;頁面，現在會自動重新導向至聯結器設定頁面。 此引導式流程可確保聯結器設定完成，並有助於防止遺失組態設定所造成的錯誤，這些設定可能導致狀態專案失敗或不完整。<!--MDEE-1296-->

### v1.0.9版本

_2026年3月01日_

[!DNL Adobe Commerce Optimizer Connector]的一般可用性版本。

>[!NOTE]
>
>如果您已參與[!DNL Adobe Commerce Optimizer Connector]的Beta程式，且已安裝舊版擴充功能，請升級至「一般可用性」版本，以接收最新更新。
