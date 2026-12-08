---
title: 付款選項
description: 設定付款選項，以自訂商店客戶可用的方式。
role: Admin, User
level: Intermediate
exl-id: 95e648e6-6cb8-4226-b5ea-e1857212f20a
feature: Payments, Checkout, Configuration, Paas, Saas
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
  - id: de2e2e68-c5d7-4efe-be7b-27528698f06b
    internal-label: Commerce as a Cloud Service
  - id: cdf0c6dd-1717-4e20-9530-a24eee57088b
    internal-label: Commerce on Cloud
  - id: b974b164-8a4e-43b8-a9e2-8e67ec131677
    internal-label: Commerce on Prem
feature_v2:
  - id: 3dcbfa9e-51f8-569c-a0e4-7f59098f730f
    internal-label: Payments
  - id: 8cd50456-5eb0-5364-922a-f14161feb828
    internal-label: Checkout
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
  - id: 00451af3-7b97-5414-9992-3a6c269e413f
    internal-label: Paas
  - id: d3b92bef-63fa-5031-a925-d04d9362d616
    internal-label: Saas
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
source-git-commit: 5b127d6721f1ff8c81faf6224650fe1aa52da01a
workflow-type: tm+mt
source-wordcount: '2455'
ht-degree: 0%
---
# 付款選項

透過[!DNL Adobe Commerce]和[!DNL Magento Open Source] [!DNL Payment Services]，您有多個可用的付款選項。

您可以在[住家設定](payments-home.md)或[商店設定](configure-admin.md) （建議用於舊版付款選項或多商店設定）中設定這些付款選項。

根據您在結帳過程中的位置，每種付款方式都有不同的行為：

* 產品頁面 — 專案的產品頁面
* 迷你購物車 — 當產品加入購物車後，按一下購物車圖示即可使用
* 購物車 — 按一下&#x200B;_從迷你購物車檢視及編輯購物車_&#x200B;即可使用
* 結帳檢視 — 按一下&#x200B;_從迷你購物車或購物車前往結帳_&#x200B;即可使用

>[!IMPORTANT]
>
>必須完成[!DNL Payment Services]上線才能處理付款。

## 標準與進階付款經驗

[!DNL Payment Services]會根據您營運的國家/地區，提供&#x200B;**進階** （完全支援）和&#x200B;**標準** （快速結帳）付款選項和上線流程。

* **進階** — 所有可用的[付款選項](../payment-services/payments-options.md)都適用於目前的[完整支援的國家](compatibility.md#standard-vs-advanced-payment-services-experience)。 在上線以啟用即時付款時，請選取[進階上線選項](../payment-services/production.md#advanced-onboarding)。

* **標準** — 付款選項（快速結帳） （PayPal信用卡和借記卡）的子集適用於其他支援的國家/地區。 [信用卡欄位](#credit-card-fields)和[Apple Pay](#apple-pay-button)不適用於此上線選項。 在上線以啟用即時付款時，請選取[標準上線選項](../payment-services/production.md#standard-onboarding)。

如需完成「進階」和「標準」上線的相關資訊，請參閱[為生產啟用 [!DNL Payment Services] &#x200B;](../payment-services/production.md#complete-merchant-onboarding)。

## [!UICONTROL Credit Card Fields]

[!UICONTROL Credit Card Fields]提供簡易且安全的信用卡或扣帳卡付款方式結帳。 當購物者使用信用卡欄位結帳時，他們會輸入自己的姓名、帳單地址以及信用卡或扣帳卡資訊來下訂單。 客戶資訊在購買作業期間會安全地使用，以順暢地引導他們完成結帳流程。

![結帳中的信用卡欄位](assets/credit-card-fields.png){width="500" zoomable="yes"}

## [!UICONTROL Digital Wallets]

### [!DNL Fastlane]按鈕

[!DNL Fastlane]提供快速、安全且輕鬆的線上付款方式。 在&#x200B;**訪客結帳**&#x200B;期間，您可以安全地儲存您的卡片及運送詳細資料，以便日後更快地進行購買。

>[!NOTE]
>
> [Hyva主題](hyva-themes.md#availability-and-limitations)或[Hyva簽出](hyva-checkout.md#availability-and-limitations)相容性模組不支援Fastlane。

* **即時存取認證的購物者**：辨識數百萬回頭的客戶，並能在數秒內完成順暢的付款。
* **提高收入**：透過更多完成的購買來提高轉換和授權率。
* **加速簽出**：透過安全、無密碼的登入體驗，簡化簽出程式。

啟用[!DNL Fastlane]時，系統預設會停用[!UICONTROL Credit Card Fields]選項。

>[!NOTE]
>
> 在沙箱執行個體中，Fastlane異動不會在「異動活動」檢視中顯示出貨地址。

如需詳細資訊，請參閱[PayPal快速通道](https://www.paypal.com/us/fastlane){target=_blank}主題。

### [!DNL Apple Pay]按鈕

透過[!DNL Apple Pay]，商家可提供安全、精簡的結帳體驗（每個商家帳戶最多99個網域），進而提高轉換率。

* **Safari （macOS和iOS）** — [!DNL Apple Pay]按鈕會在開始結帳（快速）和最終結帳頁面上，直接從客戶的Apple裝置自動填寫儲存的付款、聯絡人和運送詳細資料。
* **Chrome、Firefox和Microsoft Edge** — 購物者可以在&#x200B;**快速結帳**&#x200B;期間和&#x200B;**最後結帳步驟**&#x200B;使用[!DNL Apple Pay]。 在案頭上顯示&#x200B;**QR碼**，讓購物者使用相機應用程式在&#x200B;**iPhone** （iOS 18或更新版本）上的Apple付款表上完成付款，以開啟錢包流程。

請參閱[Wallet的新功能和 [!DNL Apple Pay]](https://developer.apple.com/videos/play/wwdc2024/10108/?time=35){target=_blank} （Apple開發人員，WWDC24），以取得Apple對此流程的概觀。

迷你藝術中的![Apple付款按鈕](assets/applepay-button.png){width="500" zoomable="yes"}

啟用後，[!DNL Apple Pay]按鈕會從產品頁面、迷你購物車、購物車和結帳檢視中顯示。 您可以在存放區設定或擴充功能的Home中設定[!DNL Apple Pay]。

客戶可以在[!DNL Apple Pay]快速結帳期間&#x200B;**套用或移除單一購物車價格規則（優惠券）代碼**。

>[!NOTE]
>
> Apple Pay網域驗證憑證已包含在[!DNL Payment Services]程式碼中。 確認路徑`/.well-known/apple-developer-merchantid-domain-association`傳回200回應代碼。 請參閱[PayPal開發人員檔案以與Apple Pay](https://developer.paypal.com/v5/apple-pay/integrate#download-and-host-sandbox-domain-association-file)整合。

如需有關&#x200B;**Apple支付網域驗證**&#x200B;憑證的詳細資訊。

如需詳細資訊，請參閱[設定](configure-admin.md#apple-pay)。

#### [!DNL Apple Pay]快速運算的限制

[!DNL Apple Pay]工資單中的&#x200B;**促銷代碼**

* 在[!DNL Apple Pay]工資單中輸入的促銷代碼只適用於快速流程。 在標準結帳頁面上選取[!DNL Apple Pay]時，不會套用這些值。
* 每[!DNL Apple Pay]張工資單只能套用&#x200B;**一個**&#x200B;促銷代碼。
* 沒有[!DNL Apple Pay]檢閱頁面；購物者直接從工資單完成購買。
* 如果購物者關閉並重新開啟[!DNL Apple Pay]付款表，則不會記住先前輸入的促銷代碼 — 只有折扣金額會保留在總計中。

**非Safari瀏覽器**

* [!DNL Apple Pay]按鈕無法在快速或標準簽出流程的Android裝置上轉譯。
* 對於&#x200B;**虛擬產品**，[!DNL Apple Pay]付款單仍會提示您輸入送貨地址。 此地址會用作帳單地址的最佳預估來計算總計，因為Apple在購物者授權付款前不會提供帳單地址。

### [!DNL Google Pay]按鈕

將[!DNL Google Pay]整合到您的結帳體驗中，商戶可以從購物者的Google帳戶收集儲存的付款、連絡人及運送資訊，在支援的瀏覽器和應用程式中提供方便且簡化的結帳。

[!DNL Google Pay]僅適用於特定國家或地區以及特定裝置。 如需詳細資訊，請參閱[[!DNL Google Pay] 檔案](https://developer.paypal.com/v5/google-pay/integrate#link-googlepayintegration)。

結帳中的![Google付款按鈕](assets/google-pay-button.png){width="500" zoomable="yes"}

啟用後，[!DNL Google Pay]按鈕會從產品頁面、迷你購物車、購物車和結帳檢視中顯示。 如需詳細資訊，請參閱[設定](configure-admin.md)。

[!DNL Google Pay] **快速**&#x200B;結帳可以在Google薪資表中顯示&#x200B;**送貨方法**，支援選擇性的&#x200B;**檢閱**&#x200B;步驟（設定&#x200B;**[略過檢閱](configure-admin.md#google-pay)**），並在結帳期間包含&#x200B;**促銷代碼**&#x200B;欄位。

>[!NOTE]
>
> [!DNL Google Pay] API只能在安全內容中的網站上使用。 如需詳細資訊，請參閱[疑難排解](https://developers.google.com/pay/api/web/support/troubleshooting)檔案。

#### [!DNL Google Pay]快速運算的限制

**在付款表中送貨**

* 只有在[Google付款組態](configure-admin.md#google-pay)中的&#x200B;**[!UICONTROL Skip Review]**&#x200B;設定為`Yes`時，**出貨工作表**&#x200B;行為（使用者端出貨回撥）才可用。

[!DNL Google Pay]工資單中的&#x200B;**促銷代碼**

* 在[!DNL Google Pay]工資單中輸入的促銷代碼只適用於快速流程。 在標準結帳頁面上選取[!DNL Google Pay]時，不會套用這些值。
* 每個[!DNL Google Pay]張工資單只能套用&#x200B;**一個**&#x200B;促銷代碼，即使您的商店每張訂單允許多張優惠券亦然。 （標準購物車和結帳仍支援多張優惠券。）
* 促銷代碼無法套用至禮品卡產品。
* Android裝置&#x200B;**不支援促銷代碼欄位**。
* 新增至[!DNL Google Pay]工資表的代碼只能從工資表中移除 — 不能從Commerce購物車頁面移除。
* 在Adobe Commerce 2.4.4-2.4.6中，[!DNL Google Pay]張工資表中的折扣行由於平台限制可能無法顯示任何值。
* 在Adobe Commerce 2.4.7上，由於GraphQL回應中的平台限制，某些產品（主要是可下載的產品）的折扣值可能不會顯示在[!DNL Google Pay]工資單中。
* 如果套用自動[購物車價格規則](https://experienceleague.adobe.com/zh-hant/docs/commerce-admin/marketing/promotions/cart-rules/price-rules-cart) （例如，「超過$200時優惠$50」），該規則會與購物者套用在工資單中的任何程式碼結合。 因此，[!DNL Google Pay]工資單中所顯示的總數可能與訂單摘要不同。

### [!DNL PayPal Payment Buttons]

透過[!DNL PayPal payment buttons]，購物者可以使用儲存的付款方式或其他選項PayPal優惠方案結帳。 PayPal可以儲存其送貨和帳單地址以及付款詳細資料，以供日後購買之用。

![PayPal按鈕](assets/paypal-button.png){width="350" zoomable="yes"}

您可以在存放區組態或[!DNL Payment Services]首頁中設定[!UICONTROL PayPal payment buttons]。

在PayPal的[付款方式檔案](https://developer.paypal.com/payment-methods)中，瞭解依國家/地區的付款方式可用性。

#### [!DNL PayPal]按鈕

客戶可以使用PayPal按鈕輕鬆自信地結帳

產品頁面、迷你購物車、購物車和結帳檢視中會顯示[!DNL PayPal]按鈕。

#### PayPal Express檢閱頁面

在[!DNL Payment Services] 2.17.0或更新版本中，商家可以設定PayPal Express結帳的選用商家評論頁面。 此頁面與PayPal付款模式不同，可讓購物者在下訂單前檢閱最終訂單總計及適用條款與條件。

若要控制此步驟，請在[PayPal付款按鈕設定](configure-admin.md#paypal-payment-buttons)中使用&#x200B;**[!UICONTROL Skip Review]**：

* `No` — 購物者在完成PayPal付款模式後，返回商家稽核頁面，並在下單前確認訂單。
* `Yes` — 已略過商家評論頁面。

複查頁面設定不會取代商家滿足適用法規要求的責任。 現有的[Google付款檢閱頁面設定](configure-admin.md#google-pay)已另行設定。

#### [!DNL Venmo]按鈕

客戶可以使用[Venmo](https://venmo.com/)按鈕結帳，此按鈕可從產品頁面、迷你購物車、購物車和結帳檢視中看到。

#### PayPal借方或信用卡按鈕

客戶可以使用「PayPal扣款」或「信用卡」按鈕結帳。

「PayPal扣款」或「信用卡」按鈕可從結帳頁面顯示。

此選項可用來透過PayPal代管按鈕，向購物者顯示扣款或信用卡付款選項，作為信用卡整合的替代方案。

#### [!DNL Pay Later]按鈕

為客戶提供短期、免息的付款和其他融資選項，讓客戶可以立即購買產品，稍後再使用[!DNL Pay Later]按鈕付款。

產品頁面、迷你購物車、購物車和結帳檢視中會顯示[!DNL Pay Later]按鈕。

請參閱PayPal開發人員檔案中有關[稍後付款優惠](https://developer.paypal.com/pay-later/overview#us)的資訊。 使用&#x200B;**國家或地區**&#x200B;下拉式清單來選取感興趣的地區。

瞭解如何更新[設定](configure-admin.md#paypal-payment-buttons)設定，以停用或啟用[!DNL Pay Later]訊息。

##### 選填。 設定稍後付費訊息

**設定[稍後付款](configure-admin.md#paypal-payment-buttons)的訊息**&#x200B;可讓商家修改此付款選項的預設樣式。 如果您在[設定](configure-admin.md#paypal-payment-buttons)設定中將&#x200B;**[!UICONTROL Display Pay Later Message]**&#x200B;設為`Yes`，則會顯示&#x200B;**[!UICONTROL Configure Messaging]**&#x200B;強制回應按鈕，讓您能夠設定&#x200B;**[!UICONTROL PayPal Pay Later messaging]**&#x200B;的樣式。

![稍後付費訊息](assets/pay-later-messaging.png){width="500" zoomable="yes"}

### PayPal付款按鈕的伺服器端送貨回呼

PayPal、Pay Later和Venmo付款方法使用[伺服器端送貨回撥](https://developer.paypal.com/platforms/checkout/standard/customize/shipping-module)，讓PayPal能夠直接與您的Commerce執行個體通訊，擷取送貨選項並即時計算總計。

由於運費與稅金會透過回撥動態計算，因此購物者可以在PayPal或Venmo付款模式中直接看到更新的運費選項與總計。 對於PayPal Express結帳，選用的[商家稽核頁面](#paypal-express-review-page)是PayPal付款模式之後的獨立步驟，由&#x200B;**[!UICONTROL Skip Review]**&#x200B;控制。

>[!NOTE]
>
>回呼端點必須可公開使用，並在5秒內回應。 如果回應時間超過此限制，PayPal會在快顯視窗中顯示錯誤訊息。 如需在本機測試這些付款方法的相關資訊，請參閱[在本機開發環境中測試](test-validate.md#test-on-local-development-environments)。

### 僅使用PayPal付款按鈕

若要讓您的商店快速進入生產模式，您只能設定&#x200B;_僅_&#x200B;個PayPal付款按鈕（Venmo、PayPal等），而不使用PayPal信用卡付款選項。

這可讓您：

* 提供各種付款選項，包括Venmo和PayPal按鈕，以及停用PayPal代管卡欄位和使用現有信用卡提供者的選項。
* 使用您現有的信用卡提供者進行信用卡付款，同時使用PayPal的其他付款選項。
* 在PayPal不支援信用卡付款選項的地區，使用PayPal的付款按鈕。

若要&#x200B;**僅以&#x200B;_擷取付款_ PayPal付款按鈕（_不是_ PayPal信用卡付款選項）**：

1. 確定您的存放區在生產模式[&#128279;](configure-admin.md#general-configuration)中為。
1. [在[設定]中設定所需的PayPal付款按鈕](configure-admin.md#paypal-payment-buttons)。
1. 開啟&#x200B;_[!UICONTROL Payment buttons]_&#x200B;區段中的_&#x200B;關閉&#x200B;_&#x200B;**[[!UICONTROL Show PayPal Credit and Debit card button]](configure-admin.md#paypal-payment-buttons)**&#x200B;選項。

要&#x200B;**擷取您現有信用卡提供者的付款&#x200B;_和_ PayPal付款按鈕**：

1. 確定您的存放區在生產模式[&#128279;](configure-admin.md#general-configuration)中為。
1. [設定所需的PayPal付款按鈕](configure-admin.md#paypal-payment-buttons)。
1. 開啟&#x200B;_[!UICONTROL Payment buttons]_&#x200B;區段中的_&#x200B;關閉&#x200B;_&#x200B;**[[!UICONTROL PayPal Show Credit and Debit card button]](configure-admin.md#paypal-payment-buttons)**&#x200B;選項。
1. 開啟&#x200B;_[!UICONTROL Credit card fields]_&#x200B;區段中的_&#x200B;關閉&#x200B;_&#x200B;**[[!UICONTROL Show on checkout page]](configure-admin.md#credit-card-fields)**&#x200B;選項，並使用您的[現有信用卡提供者帳戶](https://experienceleague.adobe.com/zh-hant/docs/commerce-admin/stores-sales/payments/payments#payments)。

## 本地付款方法

「當地付款方式(LPM)」除了現有的卡片型選項外，也支援特定地區和當地付款方式，例如銀行轉帳與當地化付款解決方案。 商家可以直接在Commerce設定中啟用或停用可用的LPM。 LPM可擴充Adobe的支付能力、支援歐洲市場的需求、改善結帳本地化，以及協助提高轉換率、商家採用率以及買家滿意度。

可用的LPM包括：

| 付款方法 | 國家/地區 | 貨幣 |
|----------------|-----------|----------|
| Bancontact | 比利時 | 歐元 |
| 閃爍 | 波蘭 | 計畫 |
| eps | 奧地利 | 歐元 |
| iDEAL | 荷蘭 | 歐元 |
| MyBank | 義大利 | 歐元 |
| Przelewy24 | 波蘭 | 歐元，計畫 |

LPM會根據其帳單地址及其網站的基本貨幣向客戶顯示。 只有當兩個條件都符合付款方式的需求時，付款方式才會出現。

如需詳細資訊，請參閱[本機付款方法組態](configure-admin.md#local-payment-methods)。

## 快速簽出按鈕

為了提供更快速的結帳體驗，快速付款選項可在結帳流程開始時使用。 客戶可以使用PayPal、PayPal Pay Later、Venmo、Apple Pay或Google Pay完成購買。

啟用後，快速結帳按鈕會在結帳程式開始時顯示，為偏好數位錢包付款方式的客戶提供更快速的購買途徑。

若要啟用快速結帳按鈕，請個別設定每個付款方式：

* **PayPal及稍後付款**：啟用[PayPal付款按鈕](configure-admin.md#paypal-payment-buttons)設定中的&#x200B;**[!UICONTROL Show buttons at start of checkout]**。

* **Apple Pay**：啟用[Apple Pay](configure-admin.md#apple-pay)設定中的&#x200B;**[!UICONTROL Show Apple Pay at start of checkout]**。

* **Google Pay**：啟用[Google Pay](configure-admin.md#google-pay)設定中的&#x200B;**[!UICONTROL Show Google Pay at start of checkout]**。

>[!NOTE]
>
>付款方式的可用性取決於採購員的位置。 若要針對沙箱測試模擬不同區域，請使用[購買者的國家/地區](sandbox.md#buyers-country)設定。 例如，Venmo僅於美國提供。 「先買後付」在美國和英國有售。

## 簽出選項

若要符合購物者偏好的付款方式，請使用[!DNL Payment Services]設定Adobe Commerce結帳體驗。 信用卡[存放](vaulting.md)和訂單自動作廢等功能，確保客戶能順暢無阻地完成交易。

透過Adobe Commerce和Magento Open Source [!DNL Payment Services]，您有多個可用的結帳體驗。 根據您在結帳過程中的位置，每種付款方式都有不同的行為：

* 產品頁面 — 專案的產品頁面

* 迷你購物車 — 當產品加入購物車後，按一下購物車圖示即可使用

* 購物車 — 按一下迷你購物車中的「檢視」和「編輯購物車」即可使用

* 結帳檢視 — 按一下「從迷你購物車或購物車結帳」即可使用

### 訂單重新計算

當客戶從迷你購物車、購物車或產品頁面進入PayPal結帳流程時，他們可以在PayPal付款模式中檢閱所選的送貨地址。 客戶選取出貨方式之後，會重新計算訂單金額，而客戶可以看到出貨成本與稅捐。 針對PayPal Express結帳，選擇性的[商家稽核頁面](#paypal-express-review-page)可讓客戶在下訂單前稽核最終總計及適用的條款與條件。

當客戶從結帳頁面進入結帳流程時，系統已知道送貨地址和最終計算的金額，且總計已適當呈現。

免稅期、運費和銷售稅可能因地點而異。 在[!DNL Payment Services]收到送貨地址及費率後，它會快速重新計算所有適用的成本，並在結帳的最後階段適當地顯示這些成本。

在[PayPal的付款方法](https://developer.paypal.com/payment-methods){target=_blank}檔案中，瞭解依國家/地區提供的付款方法。
