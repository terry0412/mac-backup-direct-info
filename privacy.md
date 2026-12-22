# Mac Backup Direct 隱私權政策

Mac Backup Direct 是個人電腦上的備份工具。使用者自主選擇資料夾並授權 Google 帳戶。

## 資料存取與用途

工具使用 Google Drive API 核對帳戶電子郵件及儲存容量，讀取應用程式有權存取的檔案名稱、大小、修改時間與校驗資訊，並在驗證備份時讀取檔案內容。這些資料只用於確認備份目的地、傳輸、比對及管理版本。工具使用 drive.file 權限。

## 保存與保護

工具透過加密連線將檔案從使用者的 Mac 傳到使用者的 Google 雲端硬碟。OAuth 憑證與權杖以限使用者存取的檔案保存在 Mac。運作紀錄可能包含檔名、錯誤與容量資訊，會在本機輪替。雲端副本及歷史版本保留至使用者自行移除。

工具不將 Google 使用者資料出售、提供廣告商、用於模型訓練或傳至維護者的伺服器。工具對 Google API 資料的使用與傳輸遵守 [Google API 服務使用者資料政策](https://developers.google.com/terms/api-services-user-data-policy)，包括有限使用要求。

## 停止使用及刪除

使用者可停用 Mac 備份排程，在 [Google 帳戶連結管理](https://myaccount.google.com/connections) 撤銷授權，並自行移除本機設定和雲端備份。撤銷授權不會自動刪除既有備份。

[聯絡維護者](https://github.com/terry0412/mac-backup-direct-info/issues) 時請勿公開憑證、檔案或私人資訊。網站由 GitHub Pages 託管，瀏覽網站適用 [GitHub 隱私權聲明](https://docs.github.com/site-policy/privacy-policies/github-general-privacy-statement)。

[回首頁](./)
