BMW N53 RACING DASH V1.0（iPhone 零額外硬體原型）

內容：
- index.html：賽車風格橫向儀表
- manifest.webmanifest：可安裝 Web App 設定
- sw.js：基本離線快取

目前可讀：
- iPhone GPS 速度、海拔、定位精度、行駛距離、時間
- DeviceMotionEvent acceleration（若 iPhone/Safari 提供無重力加速度資料）
- 匯出 GPS CSV

目前不會讀取：
- RPM、檔位、機油溫度、水溫、燃油壓力、Lambda、失火、DSC
這些需車輛 ECU/OBD 資料，畫面會明確顯示 N/A。

在 iPhone 使用：
1. 將整個資料夾部署到 HTTPS 網站（例如 GitHub Pages；可免費）。
2. 用 iPhone Safari 開啟網站，允許位置與動態感測器權限。
3. 分享 -> 加入主畫面；從主畫面開啟可使用 standalone 顯示。
4. 將手機固定在車內，橫向使用；出發前按「啟動感測」。
5. 行駛中不要操作。停車後可按「匯出 CSV」。

重要限制：
- iOS Safari 要求 HTTPS 才能可靠使用 GPS/感測器。
- 手機橫向鎖定支援依 iOS/Safari 而異；請手動旋轉手機。
- G 值為手機安裝方向的原始 X/Y 加速度，需固定手機且方向校正；不是車身 IMU 專業量測。
- GPS 車速在低速、隧道、山區可能延遲或不準。
- 不可將此原型作為安全設備或駕駛決策依據。
