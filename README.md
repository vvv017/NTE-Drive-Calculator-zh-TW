# NTE Drive Calc 2.4.0 繁體中文補丁

**[下載 zh-TW.json](https://raw.githubusercontent.com/vvv017/NTE-Drive-Calculator-zh-TW/main/zh-TW.json)**　·　[下載原版 Calc 2.4.0](https://github.com/NTE-tools/NTE-Drive-Calculator/releases/tag/2.4.0)

這份非官方補丁使用台灣繁體中文，涵蓋 [Calc 2.4.0 語言目錄](https://github.com/NTE-tools/NTE-Drive-Calculator/blob/2.4.0/assets/locales/zh-CN.json) 的全部 10,939 條介面文字。只需下載一個 JSON 檔即可匯入。

## 安裝

1. 下載上方的 **zh-TW.json**。如果瀏覽器直接顯示文字，按 `Ctrl + S` 另存為 `zh-TW.json`，確認檔名結尾是 `.json`。
2. 開啟 Calc，進入「**设置**」，找到「**界面语言（预备）**」。
3. 按「**导入文本补丁**」，選取剛才下載的 `zh-TW.json`。
4. 確認下拉選單顯示「**繁體中文（台灣）**」，再按「**确认语言**」。
5. 關閉視窗時選擇「**退出 Calc**」，然後重新開啟程式。若 Calc 仍在背景執行，請從 Windows 通知區域的 Calc 選單退出。

## 切回簡體中文

到「設定」→「介面語言（預覽）」，在下拉選單選擇「简体中文」，按「確認語言」。完全結束 Calc 後再開啟即可。

## 常見問題

**匯入時出現錯誤？** 請確認使用的是 2.4.0，並重新下載上方的 JSON 原始檔。其他版本的語言目錄可能不同，Calc 會拒絕含有未知項目的補丁。

**為什麼還會看到簡體字？** 角色、裝備、技能名稱及官方描述來自遊戲資料庫，會保留原文。部分診斷資訊及圖片中的文字也不會切換語言。詳見[原專案的翻譯說明](https://github.com/NTE-tools/NTE-Drive-Calculator/blob/2.4.0/I18N.md)。
