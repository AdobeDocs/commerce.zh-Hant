---
title: 使用進階安全性停止不想要的流量
description: 瞭解雲端基礎結構上Adobe Commerce的進階安全性、其可保護的專案、其無法保護的專案，以及為什麼需要設定才能有效果。
role: Leader, Admin
feature: Cloud, Security
recommendations: noCatalog
badgePaas: label="僅限PaaS" type="Informative" url="https://experienceleague.adobe.com/zh-hant/docs/commerce/user-guides/product-solutions" tooltip="僅適用於雲端專案上的Adobe Commerce （Adobe管理的PaaS基礎結構）。"
product_v2:
  - id: cdf0c6dd-1717-4e20-9530-a24eee57088b
    internal-label: Commerce on Cloud
feature_v2:
  - id: ba9e5be9-7de1-4f71-a5d2-baead0e425ee
    internal-label: Security
  - id: 5a951749-fac9-5bc7-9a98-ebe4ff066437
    internal-label: Cloud
role_v2:
  - id: f8a45b24-4be7-4f1b-909b-60d06b483a20
    internal-label: Leader
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
source-git-commit: 2b4f6ca02cb62c9df8a8764765dff6779d98e3bf
workflow-type: tm+mt
source-wordcount: '2193'
ht-degree: 0%
---

# 進階安全性：在不需要的流量到達您的商店之前停止該流量

Adobe Commerce Advanced Security是選用的附加元件，可協助保護雲端基礎結構店面上的Adobe Commerce不受自動化高流量的影響。 此流量可能會干擾銷售、拖慢網站速度，並讓客戶及其資料處於風險中。 進階安全性在流量到達商店之前，在網路邊緣新增三種保護功能：機器人管理、進階速率限制，以及第7層（應用程式層） DDoS保護。 進階安全性由Fastly提供技術支援，該內容傳遞網路(CDN)已在雲端店面為您的Commerce提供服務。

本頁說明在業務層級中，進階安全性有何作用、其功用何在，以及您需要做哪些事來充分運用此安全性。 如需技術詳細資訊，請參閱[Adobe Commerce進階安全性](https://experienceleague.adobe.com/zh-hant/docs/commerce-on-cloud/user-guide/cdn/advanced-security)指南。

>[!BEGINSHADEBOX]

**開始前須知道的三件事**

1. **進階安全性僅適用於Adobe Commerce on Cloud Infrastructure (PaaS)。** 它需要在雲端基礎結構訂閱上使用中的Commerce，而且需要額外付費。

1. **啟用它是第一個步驟，不是最後一個步驟。** 進階安全性從保護基準線開始。 若要讓您的店面生效，需要為您的流量和使用案例設定機器人管理和速率限制規則。

1. **它是一個安全性層，不是所有安全性層。** 進階安全性可保護您的店面，避免因流量模式而導致機器人流量（如果已設定速率限制、動態或瀏覽器挑戰）。 它可搭配其他安全保護和實務使用，且不會取代它們。

>[!ENDSHADEBOX]

## 進階安全性功能

進階安全性著重於到達您店面的流量，以及在到達您店面之前決定要如何處理該流量。

- **機器人管理** — 將有用的自動化訪客（例如搜尋引擎爬蟲）與有害的訪客區分開來，並決定如何處理每一個：允許、封鎖、挑戰或限制。 它有助於自動登入嘗試、帳戶接管和虛假帳戶建立、卡片測試、內容清除、庫存囤積和不想要的AI爬蟲。

- **進階速率限制** — 限制訪客對特定頁面、API和資源重複請求的頻率。 當不需要的流量散佈在多個位址且無法透過封鎖個別IP來停止時，此功能最有用。

- **第7層DDoS保護** — 吸收大量要求，讓您的店面不堪重負，在邊緣自動運作。 這是以雲端基礎結構上Commerce所包含的第3層和第4層DDoS保護為基礎。

## 啟用進階安全性是第一個步驟 {#enabling-advanced-security-is-the-first-step}

當Adobe在您的專案上啟用進階安全性時，就會啟用服務並套用基準原則。 這包括封鎖在`sigsci_tags`中分類為疑似不良機器人的流量，您可以在New Relic中檢視該流量。 如果需要根據`sigsci_tags`封鎖任何其他流量，則需要新增其他規則。

機器人管理和速率限制不同，需要自訂。 每個店面都有自己的流量、頁面和風險。 例如，若要獲得您期望的保護，這些規則必須根據您的需求量身打造：

- 哪些頁面和API會吸引最不需要的流量，例如登入、帳戶建立、結帳、搜尋或產品頁面。

- 您看到哪種活動，例如重複登入嘗試、內容刮取或假帳戶註冊。

- 您希望如何處理各種流量：封鎖、受挑戰、限制或允許。

- 您希望如何處理存取您內容的AI爬蟲和擷取器。

在此設定完成之前，您的存放區僅具有基準線保護，而且您仍可能會看到不想要的流量。 進階安全性不是您開啟後忘記使用的交換器。 請定期檢閱，因為攻擊模式會隨著時間而改變。

第7層DDoS保護會自動運作，不需要設定。

>[!NOTE]
>
>**目前的設定運作方式以及規劃專案。** 目前，您透過[Adobe Commerce支援票證](https://experienceleague.adobe.com/zh-hant/docs/support-resources/adobe-support-tools-guide/adobe-commerce-support/adobe-commerce-help-center-user-guide#submit-ticket)要求設定變更，而支援團隊會實作這些變更。 在2027年初，Adobe計畫為Adobe Commerce發行Fastly模組中的自助服務介面，以便您管理自己的機器人規則。

## 使用進階安全性

1. **評估您的需求。** 在New Relic中使用[Adobe Commerce流量深入分析](https://experienceleague.adobe.com/zh-hant/docs/commerce-on-cloud/user-guide/monitor/new-relic/traffic-insights/overview)應用程式來檢閱您的流量和機器人模式，並與您的Adobe帳戶團隊討論進階安全性是否適用。

1. **購買。** 請聯絡您的Adobe客戶團隊或Adobe銷售代表。

1. **要求啟用。** 提交支援票證，其中包含您的Commerce on Cloud Infrastructure專案ID和要啟用的環境，例如生產和中繼。 啟用通常會在幾個工作天內完成，而Adobe會確認哪些保護作用中。

1. **要求您使用案例的組態。** 提交支援票證，說明您看到的內容以及要保護的內容：受影響的頁面或API、活動型別，以及您想要如何處理。 支援會與您一起設定規則。

1. **監視和調整。** 安全性事件會出現在轉送至您[New Relic帳戶](https://experienceleague.adobe.com/zh-hant/docs/commerce-on-cloud/user-guide/monitor/new-relic/log-management)的CDN記錄檔中。 請定期檢閱這些規則，並在需要調整規則時提交票證。 自助服務介面可用後，您就可以自行進行這些變更。

>[!TIP]
>
>請求設定時，請包含來自New Relic記錄檔的範例，以及受影響的日期和頁面。 特定詳細資訊可協助支援設定適合您店面的規則。

## 包含和不包含的內容

進階安全性是更廣泛安全性方法的單一階層。 下表將功能分組為進階安全性新增的功能、雲端基礎結構上的Commerce已包含的功能，以及仍超出供應專案的功能。 這些是摘要，並非詳盡無遺。

### 進階安全性新增（需額外付費，僅限PaaS）

| 功能 | 對您的商店有何影響 | 需要您執行的動作 |
|---|---|---|
| **機器人管理** | 識別自動化流量，將有用的機器人與有害的機器人分開，並可允許、封鎖、挑戰或限制每個機器人。 | **是。** 根據預設，封鎖可疑不良機器人的基準線規則為「開啟」。 您店面的Adobe支援可設定其他規則。<br><br>預設規則只會封鎖繫結至`suspected-bad-bot`的流量。 |
| **AI機器人管理** | 會偵測AI爬蟲和擷取器，並讓您設定處理每個規則的原則。 | 驗證New Relic記錄檔中的`sigsci_tags`是否有AI爬蟲對應要求，並將其新增為封鎖或速率限制的規則。 |
| **進階速率限制** | 限制特定頁面、API和資源的重複請求，包括來自多個位址的流量。 | 是。 為您想要保護的頁面和API設定Adobe支援。<br><br>您必須提供需要限制速率的URL或路徑。 如果需要總括速率限制，可以基於使用者代理、網域、路徑規則運算式、IP等。 |
| **動態挑戰** | 自動為可疑的訪客選擇合適的挑戰，對真正的購物者影響甚微。 | **是，視需要而定。** 設定為Adobe支援。<br><br>選擇瀏覽器挑戰或動態挑戰的使用案例，是當有分散式攻擊橫跨具有各種查詢引數的URL （例如`?query=1&size=5`）時。 |
| **第7層DDoS保護** | 在邊緣吸收應用程式層溢位的要求，再到達您的商店。 | 不適用。 啟用後會自動運作。 |

### 已包含在雲端基礎結構上的Adobe Commerce

| 功能 | 對您的商店有何影響 | 需要您執行的動作 |
|---|---|---|
| **第3層和第4層DDoS保護** | 保護不受網路層級的攻擊。 已使用Fastly CDN自動啟用。 | 不適用。 |
| **Web應用程式防火牆(WAF)** | 針對常見的Web應用程式攻擊（包括OWASP十大熱門專案）提供受管理的保護。 可在生產環境中使用。 | 不適用。 由Adobe管理。 |
| **現有的Fastly VCL控制項** | 自訂規則，例如IP、地理和使用者代理程式封鎖。 進階安全性不會變更這些設定，且會持續與其搭配使用。 | 選填。 您可以管理自己的規則。 |

### 不是進階安全性的一部分

| 功能 | 對您的商店有何影響 | 需要您執行的動作 |
|---|---|---|
| **防止詐騙** | 進階安全性可保護邊緣的流量。 它不會評估付款或交易是否詐騙。 | 使用專門的防欺詐解決方案。 |
| **客戶識別與存取管理** | 管理客戶與管理員的登入方式以及他們可存取的專案，仍然是您商店專屬設定的一部分。 | 使用您的身分識別與存取權管理實務與工具。 |
| **應用程式安全性實務及法規遵循** | 安全開發、弱點測試和法規遵循計畫不在進階安全性的範圍之內。 | 使用專屬的工具和流程。 |

>[!NOTE]
>
>沒有單一的安全產品能阻止所有威脅。 進階安全性可降低自動化與高流量流量對店面的影響。 它無法取代完整的安全性程式。 如需Adobe和客戶各自負責的完整概觀，請參閱[共同責任模式](https://experienceleague.adobe.com/zh-hant/docs/commerce-operations/security-and-compliance/shared-responsibility)。

## 機器人流量和調整選項的範例

以下是如何根據觀察到的流量模式使用微調選項的幾個範例。

| 流量模式 | 檢查內容 | 可使用的功能 | 參考 |
|---|---|---|---|
| 單一IP或一組可識別的IP，會傳送大量請求 | 如果是單一IP，請檢查是否有任何掃描。 如果不合法，請使用具有一般VCL的國家代碼區塊或IP區塊。 | VCL更新<br>國碼區塊<br>特定訊號區塊規則 | [定義規則條件](https://www.fastly.com/documentation/guides/next-gen-waf/rules/defining-rule-conditions/)<br>[使用系統訊號](https://www.fastly.com/documentation/guides/next-gen-waf/signals/using-system-signals/) |
| 在未正確驗證的情況下對REST API端點進行自動攻擊 | 驗證API端點和特定路徑端點。 | 速率限制依據：<br>IP<br>使用者代理程式<br>區域<br>路徑 | [使用進階速率限制規則](https://www.fastly.com/documentation/guides/next-gen-waf/rules/working-with-advanced-rate-limiting-rules/) |
| 使用操縱的查詢引數防快取攻擊 | 驗證快取無效是由篩選的導覽或查詢引數變更所造成，例如`?size=9&color=red`。 | 瀏覽器挑戰或動態挑戰 | [挑戰型別](https://www.fastly.com/documentation/guides/security/client-challenges/how-client-challenges-work/#challenge-types) |
| 存取您內容的不想要的AI爬蟲或擷取器 | 檢查流量是否標籤為AI爬蟲、已驗證的機器人等。 | 根據以`sigsci_tags`標籤的訊號封鎖 | [使用系統訊號](https://www.fastly.com/documentation/guides/next-gen-waf/signals/using-system-signals/) |

>[!NOTE]
>
>**Headless店面。** 如果您的店面由單獨的店面供應商託管或交付，請與該供應商合作，評估可用於店面頁面的機器人管理和安全功能。 進階安全性適用於透過雲端基礎結構專案Commerce提供的流量。

## 常見問題集

**進階安全性是否適用於所有Adobe Commerce方案？**

不適用。 它僅適用於雲端基礎結構(PaaS)專案的Adobe Commerce。

**進階安全性一經啟用，我的存放區會立即受到完整保護嗎？**

您可以獲得基線保護和自動的第7層DDoS保護。 為了讓機器人管理和速率限制對您的使用案例有效，需要為您的店面設定它們。 請參閱[啟用進階安全性是第一個步驟](#enabling-advanced-security-is-the-first-step)。

**我可以自行變更設定嗎？**

還不可以。 現在，Adobe Commerce支援透過支援票證進行設定變更。 Adobe計畫在2027年初在Adobe Commerce的Fastly模組中發佈自助服務介面。

**進階安全性是否會取代Web應用程式防火牆？**

不適用。 它可與WAF搭配使用，且雲端基礎結構上的Commerce中已包含第3層和第4層DDoS保護。

**進階安全性是否防止詐騙？**

不適用。 進階安全性可保護您的店面免受不需要的自動流量影響。 其中不包含防止付款或交易詐騙，因此請使用專門的防欺詐解決方案。

**我可以看到哪些進階安全性封鎖嗎？**

來自機器人管理和速率限制規則的活動會顯示在轉送至您New Relic帳戶的CDN記錄檔中。 如需第7層DDoS保護所封鎖流量的詳細資訊，請參閱Adobe Commerce支援。

## 其他資源

請參閱下列資源，以取得進階安全性及相關安全性指引的詳細資訊。

### 進階安全性

- [Adobe Commerce進階安全性](https://experienceleague.adobe.com/zh-hant/docs/commerce-on-cloud/user-guide/cdn/advanced-security)
- [要求進階安全性](https://experienceleague.adobe.com/zh-hant/docs/commerce-on-cloud/user-guide/cdn/advanced-security#request-advanced-security)
- [Adobe Commerce流量深入分析](https://experienceleague.adobe.com/zh-hant/docs/commerce-on-cloud/user-guide/monitor/new-relic/traffic-insights/overview)

### 相關安全性指引

- [網頁應用程式防火牆(WAF)服務](https://experienceleague.adobe.com/zh-hant/docs/commerce-on-cloud/user-guide/cdn/fastly-waf-service)
- [第3層和第4層DDoS保護](https://experienceleague.adobe.com/zh-hant/docs/commerce-on-cloud/user-guide/cdn/fastly#ddos-protection)
- [共用職責模型](https://experienceleague.adobe.com/zh-hant/docs/commerce-operations/security-and-compliance/shared-responsibility)

### 支援

- [提交Adobe Commerce支援票證](https://experienceleague.adobe.com/zh-hant/docs/support-resources/adobe-support-tools-guide/adobe-commerce-support/adobe-commerce-help-center-user-guide#submit-ticket)
