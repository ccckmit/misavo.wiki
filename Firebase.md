# Firebase

## Google Map Price

* [Google Maps API 定價與方案](https://developers.google.com/maps/pricing-and-plans/?hl=zh-tw#sup_1)

每日免費地圖載入上限為 25,000 次。
如果啟用計費功能，則每 1,000 次額外地圖載入收費 $0.50 美元，每日載入上限為 100,000 次。

Google Maps Embed API	無限制的免費使用量。

## Price

* https://firebase.google.com/pricing/#blaze-calculator

* https://cloud.google.com/functions/quotas

達到配額限制後會出現什麼情況
如果某項函式耗盡了某種配給的資源，那麼在配額獲得補充或增加前，該函式都無法再使用該項資源。在這個情況下，在配額獲得補充或增加之前，您的函式可能無法正常運作。根據預設，當函式所需的資源超過配額，導致該函式無法運作時，系統會傳回 HTTP 500 錯誤代碼。

如果所需配額超過本頁面所列預設值，您可以選擇提高上限，方法是前往 Cloud Functions 配額頁面，選取要修改的配額項目，接著點選 [編輯配額]。必要時，請根據畫面上的提示訊息提供您的使用者資訊，然後針對您選取的各項配額輸入新的上限。

* https://firebase.google.com/docs/firestore/pricing

Reads, writes, and deletes
You are charged for each document read, write, and delete that you perform with Cloud Firestore:

Multi-region	Pricing beyond the free quota
Document reads	$0.06 per 100,000 documents
Document writes	$0.18 per 100,000 documents
Document deletes	$0.02 per 100,000 documents

Stored data
Free quota: 1 GiB
Additional data: $0.18 * 99 GiB = $17.82
Document read operations
Free quota: 50,000 daily operations * 30 days = 1,500,000 operations
Additional operations: $0.06 * (98,500,000 / 100,000) = $59.10
Document write operations
Free quota: 20,000 daily operations * 30 days = 600,000 operations
Additional operations: $0.18 * (49,400,000 / 100,000) = $88.92
Document delete operations
Free quota: 20,000 daily operations * 30 days = 600,000 operations
Additional operations: $0.02 * (4,400,000 / 100,000) = $0.88
Monthly total
In this example, the total bill for Cloud Firestore is $166.72.

# Full Text Search