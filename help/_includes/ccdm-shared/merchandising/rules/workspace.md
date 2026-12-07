---
source-git-commit: ff83b664230fa36678279aca122f82b2dbbc7f2d
workflow-type: tm+mt
source-wordcount: '1388'
ht-degree: 0%
---
<!--
SOURCE OF TRUTH: Edit this file in the commerce.en repo:
https://github.com/Adobe-Enterprise-Docs/commerce.zh-Hant/blob/main/help/_includes/ccdm-shared/merchandising/rules/workspace.md

This content is shared by the Adobe Commerce Optimizer Guide (commerce.en) and the
Merchandising Services with CCDM Guide (commerce-admin.en). Changes made in commerce.en
are synced automatically to commerce-admin.en, so do not edit the copy in that repo.
This includes related images in help/assets/ccdm-shared/.
-->

# 銷售規則Workspace

*銷售規則*&#x200B;工作區會列出目前選擇的規則及其狀態，並提供您建立和管理規則所需工具的存取權。 您可以將規則範圍設定為所有[目錄檢視](https://experienceleague.adobe.com/zh-hant/docs/commerce/optimizer/setup/catalog-view) （全域）或單一目錄檢視。 請參閱[Select目錄檢視](#select-catalog-view)，瞭解如何依目錄檢視進行篩選，以及依每個目錄檢視建立規則。 您可以從工作區中執行下列作業：

- 搜尋規則
- 檢視規則詳細資料
- 啟用/停用規則
- 刪除規則
- 存取規則編輯器

工作區也包含&#x200B;**[搜尋隱藏規則](https://experienceleague.adobe.com/zh-hant/docs/commerce/optimizer/merchandising/rules/overview#search-suppression-rules)**。 使用相同的規則管理控制項來編輯、排程、啟用或停用這些規則。 若要設定查詢條件和發佈變更，請參閱[建立和管理搜尋隱藏規則](https://experienceleague.adobe.com/zh-hant/docs/commerce/optimizer/merchandising/rules/add#search-suppression-rules)。 搜尋隱藏規則不會顯示預覽。

![銷售規則Workspace](/help/assets/ccdm-shared/rules/rules-workspace.png)

## 管理預設類別規則 {#default-category-rule}

**預設類別規則**&#x200B;是獨立於&#x200B;**類別規則**&#x200B;和&#x200B;**預設搜尋規則**&#x200B;的規則型別。 它提供沒有特定類別規則之所有類別的排名和銷售邏輯。 您可以定義單一預設類別規則；您不需要選取類別或Adobe Commerce根類別。

在工作區中，尋找&#x200B;**條件**&#x200B;欄中的&#x200B;**預設類別**&#x200B;以識別預設類別規則。 類別特定規則顯示&#x200B;**類別**，而預設搜尋規則顯示&#x200B;**預設**。

1. 若要建立規則，請按一下&#x200B;**[!UICONTROL Create rule]**&#x200B;並選取&#x200B;**[!UICONTROL Rule type & conditions]**&#x200B;下的&#x200B;**預設類別規則**。 遵循[建立和管理預設類別規則](https://experienceleague.adobe.com/zh-hant/docs/commerce/optimizer/merchandising/rules/add#default-category-rule)。
1. 若要更新現有的預設值，請尋找標示為&#x200B;**預設類別**&#x200B;的列，然後選取&#x200B;**更多** (...) > **編輯**。 檢閱其排名、銷售動作和詳細資訊，然後按一下[儲存並發佈]。**&#x200B;**
1. 發佈後，檢查沒有特定規則的類別頁面，以驗證預設行為。 同時檢查具有自身規則的類別，確認其現有銷售保持不變。

類別特定規則的優先順序高於預設類別規則。 每個類別只套用一個規則；規則不會棧疊。 如需遞補行為，請參閱[預設類別規則](https://experienceleague.adobe.com/zh-hant/docs/commerce/optimizer/merchandising/rules/overview#default-category-rule)。

## 顯示/隱藏欄

1. 在右上角，按一下&#x200B;**顯示/隱藏** ![欄選擇器](/help/assets/ccdm-shared/rules/btn-show-hide-columns.png)欄。

1. 在功能表中，執行下列任一項作業：

   - 若要顯示隱藏的欄，請按一下任何沒有核取記號的欄名稱。
   - 若要隱藏可見欄，請按一下帶有核取記號的欄名稱。

## 依狀態篩選規則

1. 如果您的存放區有許多規則，您可以依狀態篩選規則以縮短清單。 依預設，「規則」清單會顯示所有規則。

1. 若要只列出具有特定狀態設定的規則，請將&#x200B;**狀態**&#x200B;設定為下列其中一項：

   - 全部
   - 作用中
   - 非使用中
   - 已排程
   - 草稿

   您也可以依&#x200B;**條件**、**開始日期**、**結束日期**&#x200B;和&#x200B;**上次更新日期**&#x200B;篩選。

## 檢視詳細資料

詳細資訊面板會顯示規則名稱、狀態、條件和事件、開始和結束日期、說明以及上次編輯日期。 您可以從詳細資料面板啟用、編輯和刪除規則。

1. 在&#x200B;*銷售規則*&#x200B;工作區上，在格線中找到您要檢視的規則，然後按一下（![更多選取器](/help/assets/ccdm-shared/recommendations/btn-more.png)）圖示。

   您可以從功能表執行下列任一項作業：

   - 編輯規則
   - 刪除規則
   - 啟用/停用規則

## 啟用或停用規則 {#enable-disable-rule}

1. 在&#x200B;*銷售規則*&#x200B;工作區中尋找規則。
1. 開啟&#x200B;**更多** (...) 功能表並選取&#x200B;**啟用規則**&#x200B;或&#x200B;**停用規則**。 您也可以在詳細資料面板中使用&#x200B;**已啟用**&#x200B;控制項。
1. 確認已更新的狀態。 具有未來開始日期的已啟用規則會一直排程到該日期。

對於&#x200B;**搜尋隱藏規則**，停用規則會停止該規則封鎖符合的查詢，而不會刪除其條件。 其他作用中隱藏規則仍可封鎖這些查詢。 若要變更規則的條件或日期，請選取&#x200B;**編輯**，檢閱變更，然後按一下&#x200B;**儲存並發佈**。

## 欄說明

| 欄 | 說明 |
|--- |--- |
| 名稱 | 規則的名稱。 |
| 條件 | 識別規則型別： **預設類別**、**類別**、**搜尋**、**預設** （預設搜尋規則）或&#x200B;**隱藏** （搜尋隱藏規則）。 |
| 上次更新時間 | 上次更新規則的日期。 |
| 開始日期 | 排程規則的開始日期。 |
| 結束日期 | 排程規則的結束日期。 |
| 狀態 | 以色彩標示的狀態表示規則的目前狀態。 使用格線上方的「狀態」控制項，依狀態篩選規則。 值：<br />所有狀態 — 顯示所有規則，無論狀態為何。<br />作用中（藍色） — 僅顯示作用中的規則。<br />已排程（橘色） — 僅顯示已排程的規則。<br />非使用中（灰色） — 僅顯示非使用中的規則。 |

## 控制項

| 控制 | 說明 |
|--- |--- |
| 新增規則 | 開啟[規則編輯器](add.md)。 |
| 目錄檢視 | 將表格篩選為適用於所選目錄檢視的規則。 也可在您[建立規則](add.md)時設定範圍。 選項： *所有檢視*&#x200B;或特定的[目錄檢視](https://experienceleague.adobe.com/zh-hant/docs/commerce/optimizer/setup/catalog-view)。 檢視[Select目錄檢視](#select-catalog-view)。 |
| 狀態 | 依狀態篩選規則清單。 選項：全部、作用中、非作用中、已排程 |
| ![資料行選擇器](/help/assets/ccdm-shared/rules/btn-show-hide-columns.png) | 指定網格中可見的欄。 選項：上次更新、開始日期、結束日期、狀態 |
| 搜尋 | 依完整名稱或部份相符專案搜尋規則。 |
| ![更多選擇器](/help/assets/ccdm-shared/recommendations/btn-more.png) | 顯示可套用至所選規則的更多動作功能表。 選項：編輯、檢視詳細資訊、刪除 |

## 規則詳細資料

| 欄位 | 說明 |
|--- |--- |
| 狀態 | 規則的目前狀態。 |
| 條件 | 描述與規則關聯條件的搜尋查詢。 |
| 開始日期 | 規則生效的日期（如果已排程）。 |
| 結束日期 | 規則到期的日期（如果已排程）。 |
| 說明 | 規則的簡短說明。 |
| 上次更新時間 | 上次更新規則的日期和時間。 |
| 已啟用 | 變更規則狀態的控制項。 選項：啟用/停用 |

## Select目錄檢視

「銷售規則」頁面上的&#x200B;**[!UICONTROL Catalog view]**&#x200B;選取器會做兩件事：

1. **篩選資料表** — 僅顯示套用至所選目錄檢視的規則（及其詳細資料）。
1. **設定新規則的範圍** — 當您[建立規則](add.md)時，選取的目錄檢視會用作規則的範圍。 選項是&#x200B;*所有檢視*&#x200B;或特定的[目錄檢視](https://experienceleague.adobe.com/zh-hant/docs/commerce/optimizer/setup/catalog-view)。

   - **所有檢視** — 規則會套用至所有目錄檢視。 使用目錄的每個店面中，搜尋和排名行為都相同。
   - **目錄檢視** — 此規則僅適用於選取的目錄檢視（例如，一個店面、地區、經銷商或品牌）。 當不同的目錄檢視需要不同的銷售邏輯時，請使用此選項。

如需建立規則及設定其範圍的詳細資訊，請參閱[建立及管理規則](add.md)。

### 為何為每個目錄檢視建立規則？

當不同的店面、區域或品牌需要不同的搜尋和排名行為時，為每個目錄檢視建立規則。 範例：

- **經銷商或分銷商網路** — 每個經銷商都有自己的目錄檢視；您想要每個經銷商有不同的固定、提升或隱藏的產品。
- **多區域** — 針對歐盟、美國或具有區域特定銷售規則的其他區域，提供個別的目錄檢視。
- **多品牌** — 每個品牌都有自己的目錄檢視，而您想要的是品牌特定規則（例如，每個品牌的不同預設排名或促銷產品）。

支援[智慧型排名](add.md#intelligent-ranking)的行為資料（例如檢視次數最多、購買次數最多、趨勢分析）依預設會依目錄檢視進行計算。 因此，使用智慧型排名的規則會反映該目錄檢視的購物者行為。 當您的帳戶有大量目錄檢視時，系統可能會彙總全域的行為資料以維持效能；在這種情況下，排名可能會受到高流量目錄檢視的影響，而較低流量檢視的相關性可能會降低。 如需目前限制，請參閱[限制和邊界](https://experienceleague.adobe.com/zh-hant/docs/commerce/optimizer/boundaries-limits)。

### 如何為每個目錄檢視設定規則

1. 在&#x200B;*銷售規則*&#x200B;工作區上，使用&#x200B;**[!UICONTROL Catalog view]**&#x200B;下拉式清單來選取應套用規則的目錄檢視。
1. 按一下&#x200B;**[!UICONTROL Create rule]**。

   您建立的規則會限定所選目錄檢視的範圍。
1. 在[規則編輯器](add.md)中建置您的規則。

   在編輯器中，定義套用至規則型別的條件、事件和詳細資訊。 搜尋隱藏規則使用查詢條件，僅封鎖所選目錄檢視中的結果。 它們不會透過類別導覽、銷售頁面、建議或直接產品URL變更產品可見性。

規則建立後，您無法變更其目錄檢視（範圍）。 若要將類似的邏輯套用至其他目錄檢視，請先建立新規則並選取該目錄檢視，然後再建立。
