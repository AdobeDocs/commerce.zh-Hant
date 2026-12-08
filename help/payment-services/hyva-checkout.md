---
title: 安裝[!DNL Payment Services]以進行Hyva簽出
description: 安裝並設定Hyva簽出的付款服務相容性模組。
role: Admin, Developer
feature: Payments, Checkout, Install, Paas
badgePaas: label="僅限PaaS" type="Informative" url="https://experienceleague.adobe.com/zh-hant/docs/commerce/user-guides/product-solutions" tooltip="僅適用於雲端專案（Adobe管理的PaaS基礎結構）和內部部署專案的Adobe Commerce 。"
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
  - id: cdf0c6dd-1717-4e20-9530-a24eee57088b
    internal-label: Commerce on Cloud
  - id: b974b164-8a4e-43b8-a9e2-8e67ec131677
    internal-label: Commerce on Prem
feature_v2:
  - id: 3dcbfa9e-51f8-569c-a0e4-7f59098f730f
    internal-label: Payments
  - id: 8cd50456-5eb0-5364-922a-f14161feb828
    internal-label: Checkout
  - id: 6388cf7b-8a81-5248-a1e4-7bb57bbe250f
    internal-label: Install
  - id: 00451af3-7b97-5414-9992-3a6c269e413f
    internal-label: Paas
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
source-git-commit: c6d8e4ba578069e1b3ed22100aa81233d92bdfd4
workflow-type: tm+mt
source-wordcount: '340'
ht-degree: 1%
---

# 安裝[!DNL Payment Services]以進行Hyva簽出

安裝[!DNL Payment Services]相容性模組，以便在雲端或內部部署或[!DNL Magento Open Source]上將[!DNL Payment Services]與[!DNL Adobe Commerce]上的Hyva簽出搭配使用。

## 需求

| 元件 | 所需版本 |
| --- | --- |
| [!DNL Adobe Commerce]或[!DNL Magento Open Source] | 2.4.6或更新版本 |
| [!DNL Payment Services] (`magento/payment-services`) | 2.17.0或更新版本 |
| Hyva簽出 | 1.3.6或更新版本 |
| PHP | 您所安裝的Commerce版本支援的版本 |

安裝相容性模組之前：

* [安裝 [!DNL Payment Services]](install.md)，完成[上線](onboard.md)，並[設定擴充功能](configure-admin.md)。
* 確認Hyva簽出為作用中。
* 確認您擁有Magento和Hyva存放庫的撰寫器存取權。

## 安裝模組

從您的Commerce專案根目錄執行以下命令。

針對雲端基礎結構上的[!DNL Adobe Commerce]，將這些變更合併到您專案的建置和部署工作流程中。 請參閱[安裝 [!DNL Payment Services] 擴充功能](install.md)，以取得雲端和內部部署安裝慣例。

1. 安裝套件：

   ```bash
   composer require magento/hyva-checkout-adobe-payment-services
   ```

1. 啟用模組並更新資料庫：

   ```bash
   bin/magento module:enable Magento_PaymentServicesHyvaCheckout
   bin/magento setup:upgrade
   ```

1. 僅在生產模式下，編譯相依性插入並部署靜態內容：

   ```bash
   bin/magento setup:di:compile
   bin/magento setup:static-content:deploy en_GB
   ```

   將`en_GB`取代為您部署所使用的地區設定。

1. 清除快取：

   ```bash
   bin/magento cache:clean
   ```

## 設定付款方法

1. 在&#x200B;_管理員_&#x200B;側邊欄上，移至&#x200B;**[!UICONTROL Stores]** > _[!UICONTROL Settings]_>**[!UICONTROL Configuration]**。
1. 在左側面板中，展開&#x200B;**[!UICONTROL Sales]**&#x200B;並選擇&#x200B;**[!UICONTROL Payment Methods]**。
1. 展開&#x200B;**[!UICONTROL FEATURED ADOBE PAYMENT SOLUTION]**，然後展開&#x200B;**[!UICONTROL Payment Services]**。
1. 設定您要在產品頁面、迷你購物車和購物車頁面上提供的付款方法和位置。 請參閱[Apple Pay](configure-admin.md#apple-pay)、[Google Pay](configure-admin.md#google-pay)和[PayPal付款按鈕](configure-admin.md#paypal-payment-buttons)，包括「先買後付」和Venmo。
1. 按一下&#x200B;**[!UICONTROL Save Config]**&#x200B;以儲存變更。
1. 導覽至&#x200B;**[!UICONTROL System]** > **[!UICONTROL Cache Management]**，然後按一下&#x200B;**[!UICONTROL Flush Cache]**&#x200B;以重新整理所有無效的快取。

如有需要，您也可以調整&#x200B;**[!UICONTROL Hyvä Checkout Messages]**。 預設會啟用所有訊息，且訊息持續時間為5秒。

## 可用性和限制

* Hyva相容性模組不支援Fastlane，且會自動從Hyva簽出中隱藏。
* 只有當購物者的裝置、瀏覽器、國家/地區和公事包符合資格時，才會顯示公事包按鈕。
* Apple Pay需要驗證使用其按鈕的每個網域。 請參閱[Apple Pay設定](configure-admin.md#apple-pay)。

若要驗證您的付款設定，請參閱[測試及驗證](test-validate.md)。
