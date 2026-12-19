FormosArt Desktop — 下載 / Downloads
FormosArt Desktop 是本機優先的 AI 提示詞（Prompt）、Skill、範本管理工具。資料存在你自己的電腦，不需要註冊或登入。

FormosArt Desktop is a local-first manager for AI prompts, skills and templates. Your data stays on your computer and no sign-in is required.

介紹與常見問題 / Details and FAQ: https://formosart.io/desktop

這個 repository 只放安裝檔（見 Releases），不含原始碼。 This repository only hosts installers (see Releases). It does not contain source code.

下載 / Download
請到 Releases 下載最新版的 FormosArt-Desktop-Setup-<版本>.exe。

Get the latest FormosArt-Desktop-Setup-<version>.exe from Releases.

平台 / Platform：Windows 10 / 11，64 位元 / 64-bit
目前只有 Windows 版，其他平台尚未提供。 Windows only for now.
目前的狀況 / Current status
這是早期版本。 This is an early release.
市集功能尚未開放，桌面版目前是獨立的本機工具，不能買賣。 The marketplace connection is not available yet; the app is a standalone local tool.
安裝檔尚未取得程式碼簽章，Windows SmartScreen 可能顯示「未知的發行者」。 The installer is not code-signed; Windows SmartScreen may show "Unknown publisher".
目前沒有自動更新，新版需要手動下載安裝。 There is no auto-update; download new versions manually.
驗證檔案 / Verify the download
每個 Release 的說明都附有該檔案的 SHA-256。下載後在 PowerShell 執行：

Each release lists the file's SHA-256. After downloading, run in PowerShell:

Get-FileHash .\FormosArt-Desktop-Setup-<版本>.exe -Algorithm SHA256
輸出的 Hash 必須和 Release 說明中的值完全相同。若不同，請不要執行，並來信告訴我們。

The Hash must exactly match the value in the release notes. If it does not, do not run the file and contact us.

安裝 / Install
下載 .exe 安裝檔。 Download the .exe installer.
雙擊執行。 Double-click to run it.
若出現藍色「Windows 已保護您的電腦」：點「其他資訊」，再點「仍要執行」。 If you see "Windows protected your PC", click More info, then Run anyway.
安裝完成後直接開啟，不需要登入。 Open the app after installation; no sign-in is needed.
資料與解除安裝 / Your data and uninstalling
資料位置 / Data location：%APPDATA%\FormosArt Desktop
解除安裝只移除程式，不會刪除資料資料夾。建議升級或解除安裝前，先用 App 內的「備份」功能另存一份。 Uninstalling removes the program but keeps the data folder. Before upgrading or uninstalling, we recommend creating a backup from inside the app.
聯絡 / Contact
營運者 / Operator：BlockTec（新加坡 / Singapore） 信箱 / Email：service@formosart.io
