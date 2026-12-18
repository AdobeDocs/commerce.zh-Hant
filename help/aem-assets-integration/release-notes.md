---
title: AEM Assets整合發行說明
description: 如需所有AEM Assets整合發行版本的相關資訊，請參閱發行說明。
feature: CMS, Media, Release Notes
exl-id: 0d639565-812f-481a-afd6-6e6fa54ed70e
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: ddbd0f6e-b569-5a04-8a70-55058777c373
    internal-label: CMS
  - id: 4ca54350-01cb-5b22-8966-5f2873dc6d90
    internal-label: Media
  - id: adedf70c-c1e1-5734-acdc-c5c43b114964
    internal-label: Release Notes
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: 9c8173bb695ca408e0a128ab7315b837cf026fa5
workflow-type: tm+mt
source-wordcount: '2059'
ht-degree: 0%
---
# AEM Assets整合發行說明

以下版本說明說明AEM Assets整合的所有版本，包括：

![新](../assets/new.svg)新功能
![已修正問題](../assets/fix.svg)修正和改良
![已知問題](../assets/bug.svg)已知問題

如需在功能發行版本之外發行的功能變更和修正，請檢閱&#x200B;_託管服務更新_&#x200B;區段。

深入瞭解即將發行的版本、產品支援，以及哪些Adobe Commerce版本支援AEM Assets整合擴充功能，請參閱Adobe Commerce [發行排程](https://experienceleague.adobe.com/zh-hant/docs/commerce-operations/release/planning/schedule)和[產品可用性](https://experienceleague.adobe.com/zh-hant/docs/commerce-operations/release/product-availability)主題。

## 託管服務更新

這些發行說明說明說明所發生的功能變更和修正，這些變更和修正是在託管服務的定期功能發行之外發行的。

+++託管服務更新

_2025年9月11日_

![新問題](../assets/new.svg)已更新具有新`asset_matches`屬性的[自訂自動比對](https://experienceleague.adobe.com/zh-hant/docs/commerce/aem-assets-integration/synchronize/custom-match){target=_blank}端點。

_2025年2月11日_

![新問題](../assets/new.svg)現在，商家可以同步產品與類別的影像。

+++

## v1.4.13

_2026年12月14日_

[!BADGE 支援]{type=Informative tooltip="支援"} Adobe Commerce 2.4.6版和更新版本。

![已修正問題](../assets/fix.svg)<!-- Issue ACAP-1368 -->修正從[!DNL AEM Assets]刪除影像時，如果該影像未指派影像角色，則不會從[!DNL Catalog Service]中移除該影像的問題。 這些刪除現在同步至[!DNL Catalog Service]，因此影像不再出現在店面上。

## v1.4.12

_2026年10月28日_

[!BADGE 支援]{type=Informative tooltip="支援"} Adobe Commerce 2.4.6版和更新版本。

![已修正問題](../assets/fix.svg)<!-- Issue ACAP-1335 -->在Adobe Commerce和AEM Assets之間切換視覺效果所有權時，已修正類別影像處理。 AEM資產選取範圍現在儲存在專用的`asset_role_image`屬性中，所有權變更時會保留這些選取範圍。 當AEM Assets擁有視覺效果時（包括匯出期間商店檢視特有的值），類別影像讀取和匯出會使用AEM資產角色值。 類別`image`屬性中的現有HTTP/HTTPS AEM資產傳遞URL會移轉至新屬性，而不會覆寫現有的資產角色值。

![已修正問題](../assets/fix.svg)<!-- Issue ACAP-2180 -->修正類別GraphQL `asset_role_image`欄位，在Adobe Commerce擁有視覺效果時傳回`null`，以及在AEM Assets擁有視覺效果時傳回類別資產 — 角色值。

![已修正問題](../assets/fix.svg)<!-- Issue ACAP-2180 -->已修正產品摘要中AEM資產角色未正確匯出的問題。 現在已正確匯出AEM資產角色。

![已修正問題](../assets/fix.svg)<!-- Issue ACAP-1338 -->已更新套件相依性，包括還原Adobe IMS、Commerce事件和服務ID套件的明確要求，以及移除明確的`magento/framework`要求。

## v1.4.9

_2026年10月7日_

[!BADGE 支援]{type=Informative tooltip="支援"} Adobe Commerce 2.4.5版和更新版本。

![已修正問題](../assets/fix.svg)<!-- Issue CCSAAS-5562 -->修正在Admin中建立類別時顯示`Deprecated Functionality`錯誤（因為`null`已用作陣列位移）的間歇性問題。 現在，**新類別**&#x200B;表單載入時不會出現棄用通知，且類別可成功建立。

## v1.4.8

_2026年10月5日_

[!BADGE 支援]{type=Informative tooltip="支援"} Adobe Commerce 2.4.5版和更新版本。

![修正問題](../assets/fix.svg)<!-- Issue ACAP-1339 -->修正當AEM Assets為視覺效果擁有者時，GraphQL的類別影像未匯出至目錄或傳回AEM Assets回應的問題。 若要匯出影像，請在套用修正後，將AEM資產重新指派給類別。

## v1.4.7

_2026年9月18日_

[!BADGE 支援]{type=Informative tooltip="支援"} Adobe Commerce 2.4.5版和更新版本。

![已修正問題](../assets/fix.svg)<!-- Issue ACAP-1317 -->修正以下問題：儲存&#x200B;**[!UICONTROL AEM Assets Integration]**&#x200B;設定（包括其`workspace.json`上傳）並啟用`Commerce Async Config Save` （在Adobe Commerce 2.4.7中引入）時，無法以ARES註冊或更新租使用者。 設定似乎已成功儲存，但App Builder OAuth值保持不變。 非同步取用者現在可以正確處理上傳的認證。

>[!IMPORTANT]
>
>如果您使用已啟用非同步設定儲存的自訂比對器，請在升級後重新上傳您的`workspace.json`檔案。 如需指示，請參閱[非同步設定儲存](synchronize/custom-match.md#async-config-save)。

## v1.4.6

_2026年9月8日_

[!BADGE 支援]{type=Informative tooltip="支援"} Adobe Commerce 2.4.5版和更新版本。

![新問題](../assets/new.svg)<!-- Issue ACAP-1272 -->自訂AEM影像角色現在在同步期間仍會保留。 除了四個標準角色（`image`、`small_image`、`thumbnail`和`swatch_image`）之外，AEM `commerce:roles`中繼資料欄位中的自訂值已擷取並對應至Commerce產品媒體收藏館資料。 如需詳細資訊，請參閱[自訂自動比對](synchronize/custom-match.md)。

![新問題](../assets/new.svg)<!-- Issue ACAP-1272 --> Adobe Commerce現在可以非同步檢查AEM Assets整合擴充功能更新，並在有新版本可用時通知管理員員。 管理員也可以使用`bin/magento aem:assets:check-update`執行手動檢查。 如需詳細資訊，請參閱[檢查擴充功能更新](get-started/check-for-updates.md)。

## v1.4.5

_2026年8月3日_

[!BADGE 支援]{type=Informative tooltip="支援"} Adobe Commerce 2.4.5版和更新版本。

![已修正問題](../assets/fix.svg)<!-- Issue ACAP-1321 -->已修正商店檢視資產可見性的回溯相容性問題。 未指定隱藏存放區檢視的現有資產同步要求仍可繼續運作，不會有任何變更。

## v1.4.4

_2026年7月30日_

[!BADGE 支援]{type=Informative tooltip="支援"} Adobe Commerce 2.4.5版和更新版本。

![新問題](../assets/new.svg)現在，商家可以隱藏AEM資產的特定商店檢視。 當AEM Assets將影像標示為一個或多個商店檢視的隱藏時，Commerce會從這些商店檢視上的店面中排除該影像。 Admin產品媒體集現在包含&#x200B;**[!UICONTROL Store View Visibility]**&#x200B;欄位，顯示哪些商店檢視會隱藏影像。<!-- Issue ACAP-1308 -->

![已修正問題](../assets/fix.svg)修正Page Builder整合封裝不正確需要`magento/module-page-builder`封裝，導致無法獨立安裝封裝的問題。

## v1.4.2

_2026年7月10日_

[!BADGE 支援]{type=Informative tooltip="支援"} Adobe Commerce 2.4.5版和更新版本。

![已修正問題](../assets/fix.svg)修正資產角色屬性（影像、小型影像、縮圖和色票影像）可能累積空白的存放區檢視層級值，導致影像在非預設存放區檢視中遺失的問題。 現在，這些屬性在範圍中是全域的，並移除現有的空白存放區檢視列，以便影像正確地從預設存放區檢視繼承。<!-- Issue ACCS-1401 -->

## v1.4.1

_2026年6月15日_

[!BADGE 支援]{type=Informative tooltip="支援"} Adobe Commerce 2.4.5版和更新版本。

![已修正問題](../assets/fix.svg)修正啟用AEM Assets整合時，Admin **[!UICONTROL System]**&#x200B;功能表中缺少&#x200B;**[!UICONTROL OBSERVABILITY]**&#x200B;區段標題的問題，並保留&#x200B;**[!UICONTROL Subscription List]**&#x200B;連結而沒有標題。<!-- Issue ACAP-1302 -->

![已修正問題](../assets/fix.svg)修正在未啟用Dynamic Media Open API的執行個體上，儲存AEM Assets整合設定會顯示原始PHP警告，而非清除訊息的問題。 現在會顯示清楚的一般錯誤訊息。<!-- ACAP-1298 -->

## v1.4.0

_2026年6月12日_

[!BADGE 支援]{type=Informative tooltip="支援"} Adobe Commerce 2.4.5版和更新版本。

![新問題](../assets/new.svg)<!-- Issue ACAP-1101 -->透過批次資產更新呼叫，改善整體穩定性和事件處理效能。

## v1.3.7

_2026年6月2日_

[!BADGE 支援]{type=Informative tooltip="支援"} Adobe Commerce 2.4.5版和更新版本。

![新問題](../assets/new.svg)<!-- Issue ACAP-1246 --> Commerce管理員包含以資產為中心的[!UICONTROL Sync Status]清單，可依資產屬性而非產品關聯來搜尋、篩選、排序和檢閱同步的AEM Assets。 檢視[檢視AEM Assets同步處理狀態](get-started/sync-status.md){target=_blank}。

## v1.3.6

_2026年5月14日_

[!BADGE 支援]{type=Informative tooltip="支援"} Adobe Commerce 2.4.5版和更新版本。

![新問題](../assets/new.svg)<!-- Issue ACAP-1268 -->從AEM匯入影像或資產至Commerce產品媒體集時，替代文字現在會作為同步處理的一部分移轉。 可在AEM Assets中為每個商店檢視設定替代文字。 請參閱AEM Assets中繼資料[&#128279;](metadata.md#localized-alt-text-in-aem-assets-metadata){target=_blank}中的本地化替代文字。

## v1.3.5

_2026年4月1日_

[!BADGE 支援]{type=Informative tooltip="支援"} Adobe Commerce 2.4.5版和更新版本。

![已修正問題](../assets/fix.svg)<!-- Issue ACAP-1223 -->已修正可設定產品的「管理員」中出現重複的產品影像角色集的問題。

![已修正問題](../assets/fix.svg)<!-- Issue CCSAAS-4769 -->已修正`UpdateAssetImageRolesDataPatch`中在升級或資料修補程式期間導致完整性條件約束違規的問題。

## v1.3.4

_2026年3月11日_

[!BADGE 支援]{type=Informative tooltip="支援"} Adobe Commerce 2.4.5版和更新版本。

![新問題](../assets/new.svg)<!-- Issue PAY-1041 -->已新增對Adobe Commerce 2.4.9-beta1和PHP 8.5的支援。

![新問題](../assets/new.svg)<!-- Issue ACCS-169 --> **[!UICONTROL Program ID]**、**[!UICONTROL Environment ID]**&#x200B;和&#x200B;[**[!UICONTROL Domain mapping]**](https://experienceleague.adobe.com/zh-hant/docs/experience-manager-cloud-service/content/implementing/using-cloud-manager/domain-mappings/add-domain-mapping){target=_blank}欄位現在會根據[使用者的IMS工作階段](https://experienceleague.adobe.com/zh-hant/docs/commerce/aem-assets-integration/get-started/permissions#user-permissions-and-ims){target=_blank}自動填入為下拉式清單。

## v1.2.14

_2026年2月13日_

[!BADGE 支援]{type=Informative tooltip="支援"} Adobe Commerce 2.4.5版和更新版本。

![已修正問題](../assets/fix.svg)<!-- Issue ACCS-171 -->已修正頁面重新載入後，執行階段動作下拉式清單顯示未儲存工作區資料的[自訂符合專案](https://experienceleague.adobe.com/zh-hant/docs/commerce/aem-assets-integration/synchronize/custom-match)問題。

## v1.2.13

_2026年2月10日_

[!BADGE 支援]{type=Informative tooltip="支援"} Adobe Commerce 2.4.5版和更新版本。

![新問題](../assets/new.svg)<!-- Issue ACCS-171 -->已新增簡化[自訂比對](https://experienceleague.adobe.com/zh-hant/docs/commerce/aem-assets-integration/synchronize/custom-match){target=_blank}設定的&#x200B;**[!UICONTROL Adobe I/O Workspace Configuration]**&#x200B;欄位。 商戶現在可以上傳其App Builder `workspace.json`檔案，以自動填入OAuth認證和執行階段動作端點。

## v1.2.12

_2026年1月29日_

[!BADGE 支援]{type=Informative tooltip="支援"} Adobe Commerce 2.4.5版和更新版本。

![已修正問題](../assets/fix.svg)<!-- Issue ACAP-1206 -->修正資產同步期間，未移除資產角色自訂屬性中過時`no_selection`值，導致部分影像無法在Edge Delivery Services正確顯示的問題。

## v1.2.11

_2026年1月15日_

[!BADGE 支援]{type=Informative tooltip="支援"} Adobe Commerce 2.4.5版和更新版本。

![已修正問題](../assets/fix.svg)<!-- Issue ACAP-1180 -->已透過隱藏AEM資產的檔案大小和維度改善產品編輯頁面，因為這些大小和維度已由CDN動態最佳化。 現在，啟用AEM Assets整合時，頁面可正確預先呈現。

## v1.2.10

_2026年1月12日_

[!BADGE 支援]{type=Informative tooltip="支援"} Adobe Commerce 2.4.5版和更新版本。

![已修正問題](../assets/fix.svg)<!-- Issue ACAP-1178 -->修正當產品具有影像且啟用AEM Assets整合時，無法透過REST API更新產品自訂屬性的問題。 現在，產品自訂屬性可透過REST API正確更新。

![已修正問題](../assets/fix.svg)<!-- Issue ACAP-1172 -->修正隱藏的產品影像未顯示在產品編輯頁面的管理UI中隱藏的問題。 現在，影像可見性狀態可正確顯示。

![已修正問題](../assets/fix.svg)<!-- Issue ACAP-1170 -->修正由於還原序列化錯誤，AEM Assets中的產品影像未同步處理至Adobe Commerce的問題。 現在，所有影像屬性（`image`、`small_image`和`swatch_image`）都已正確同步。

## v1.2.7

_2025年11月6日_

[!BADGE 支援]{type=Informative tooltip="支援"} Adobe Commerce 2.4.5版和更新版本。

![已修正問題](../assets/fix.svg)<!-- Issue ACAP-1169 -->修正在&#x200B;**迷你購物車**、**購物車**&#x200B;和&#x200B;**結帳**&#x200B;頁面上啟用AEM Assets整合後，產品縮圖影像顯示不一致的問題。 現在，即使重新整理頁面，產品影像仍可在所有頁面中一致呈現。

## v1.2.6

_2025年10月24日_

[!BADGE 支援]{type=Informative tooltip="支援"} Adobe Commerce 2.4.5版和更新版本。

![已修正問題](../assets/fix.svg)<!-- Issue ACAP-1163 -->已解決連續大量產品更新請求可能會卡住狀態追蹤標幟，導致後續更新無法正確處理的問題。 現在，即使發生錯誤，狀態也會重設。

## v1.2.5

_2025年10月22日_

[!BADGE 支援]{type=Informative tooltip="支援"} Adobe Commerce 2.4.5版和更新版本。

![已修正問題](../assets/fix.svg)<!-- Issue ACAP-1161 -->已修正Adobe Commerce管理員中更新現有影像對應位置會導致PHP型別錯誤的問題。

## v1.2.4

_2025年10月17日_

[!BADGE 支援]{type=Informative tooltip="支援"} Adobe Commerce 2.4.5版和更新版本。

![已修正問題](../assets/fix.svg)<!-- Issue ACAP-1155 -->已改善自訂屬性的整體穩定性。 使用非同步API時，自訂屬性現在可以正確更新。

![已修正問題](../assets/fix.svg)<!-- Issue ACAP-1074 -->現在，定義基底連結URL時，[product-asset同步化](https://experienceleague.adobe.com/zh-hant/docs/commerce-admin/stores-sales/site-store/store-urls#configure-the-base-url){target=_blank}不會失敗。

## v1.2.3

_2025年10月2日_

[!BADGE 支援]{type=Informative tooltip="支援"} Adobe Commerce 2.4.5版和更新版本。

![已修正問題](../assets/fix.svg)<!-- Issue ACAP-1135 -->已修正更新產品屬性的問題。 產品屬性現在會依預期更新，且會在更新失敗時傳回適當的錯誤，而非200回應。

## v1.2.2

_2025年9月18日_

[!BADGE 支援]{type=Informative tooltip="支援"} Adobe Commerce 2.4.5版和更新版本。

![已修正問題](../assets/fix.svg)<!-- Issue ACAP-1110 -->改善迷你購物車、購物車和結帳頁面上的整體影像穩定性。 這些頁面上的影像現在已正確載入。

## v1.2.0

_2025年8月7日_

[!BADGE 支援]{type=Informative tooltip="支援"} Adobe Commerce 2.4.5版和更新版本。

![新問題](../assets/new.svg)<!-- Issue ACAP-1018 -->現在，商家可以在從管理員設定Assets整合時，選取[視覺效果擁有者](https://experienceleague.adobe.com/zh-hant/docs/commerce/aem-assets-integration/get-started/setup-synchronization){target=_blank}來選擇影像和媒體資產的來源。

![新問題](../assets/new.svg)<!-- Issue ACAP-1078 -->已更新具有新`asset_matches`屬性的[自訂自動比對](https://experienceleague.adobe.com/zh-hant/docs/commerce/aem-assets-integration/synchronize/custom-match){target=_blank}端點。 此變更可讓您實作自己的比對邏輯，以傳回與特定`productSku`相關聯的所有資產。

## v1.1.2

_2025年6月11日_

[!BADGE 支援]{type=Informative tooltip="支援"} Adobe Commerce 2.4.5版和更新版本。

![新問題](../assets/new.svg)<!-- Issue ACAP-1041 -->已新增Adobe Commerce 2.4.8和PHP 8.4的支援。

## v1.1.0

_2025年4月23日_

[!BADGE 支援]{type=Informative tooltip="支援"} Adobe Commerce 2.4.5版和更新版本。

![新問題](../assets/new.svg)<!-- Issue ACAP-955 -->現在，可以使用[自訂網域URL](https://experienceleague.adobe.com/zh-hant/docs/commerce/aem-assets-integration/get-started/setup-synchronization#optional-configure-the-custom-domain-url)，而不是AEM傳遞URL。 如果商家在其AEM儀表板中設定&#x200B;**自訂網域名稱**，則需要在Commerce中新增此&#x200B;**自訂網域URL**。

![已修正問題](../assets/fix.svg)<!-- Issue ACAP-987 -->已改善AEM Assets同步程式的整體記錄。

## v1.0.22

_2025年3月12日_

[!BADGE 支援]{type=Informative tooltip="支援"} Adobe Commerce 2.4.5版和更新版本。

![新問題](../assets/new.svg)<!-- Issue ACAP-xx -->現在，Assets選擇器需要[Assets選擇器IMS使用者端ID](https://experienceleague.adobe.com/zh-hant/docs/commerce/aem-assets-integration/get-started/setup-synchronization)，才能將AEM Assets影像與產品類別和頁面產生器產生的內容對應。

## v1.0.20

_2025年2月11日_

[!BADGE 支援]{type=Informative tooltip="支援"} Adobe Commerce 2.4.5版和更新版本。

![新](../assets/new.svg)<!-- Issue ACAP-xx -->一般可用性版本。
