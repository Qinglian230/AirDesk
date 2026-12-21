# AirDesk

AirDesk 是 Windows 上的無線投影工具，可透過 AirPlay 接收 iPhone 和 iPad 的畫面與聲音。支援兩台裝置同時投影，也能透過藍牙用電腦鍵盤和滑鼠操作，包含繁體中文注音輸入。

## 使用的程式語言

| 語言 | 用途 |
| --- | --- |
| C# | Windows Forms 介面、接收器管理與藍牙鍵鼠控制 |
| C / C++ | 以 [UxPlay](https://github.com/FDH2/UxPlay) 為基礎的 AirPlay 接收器，搭配 GStreamer 處理影音 |
| PowerShell | Windows 建置腳本 |

## 下載與原始碼

到[最新發行頁](https://github.com/Qinglian230/AirDesk/releases/latest)下載 `AirDesk-Windows-x64.zip`，完整解壓後執行 `AirDesk.exe`。同一頁的 `AirDesk-source.zip` 包含完整原始碼與建置說明。
