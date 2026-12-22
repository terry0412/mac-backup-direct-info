# Mac Backup Direct

Mac Backup Direct 是供個人使用的 macOS 備份工具。它透過 rclone 將使用者指定的本機資料夾直接備份到自己的 Google 雲端硬碟。

## 運作方式

使用者在 Mac 上登入 Google 並授權後，工具會核對帳戶、查詢可用容量，定期上傳新檔案及修改過的檔案。覆寫前的版本會保留在雲端歷史資料夾。本機刪除檔案時，工具會保留雲端副本。

工具使用 Google Drive 的 `drive.file` 權限，管理由此應用程式建立或使用者明確授權的檔案。這個網站僅提供說明，沒有登入或上傳功能。

[隱私權政策](privacy.html) · [聯絡維護者](https://github.com/terry0412/mac-backup-direct-info/issues)
