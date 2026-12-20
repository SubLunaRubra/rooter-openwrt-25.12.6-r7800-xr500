# ROOter OpenWrt 25.12.6 — Netgear R7800 & XR500

## English<img width="1938" height="1239" alt="2" src="https://github.com/user-attachments/assets/ddd531e1-6572-4cd2-9a94-c9c846896062" />
<img width="1938" height="1239" alt="1" src="https://github.com/user-attachments/assets/e40776e1-f957-41d6-b6f3-c0b74d00a974" />


- **Overview**: Personal build compiled with AI assistance for `ipq806x/generic` (Netgear Nighthawk X4S R7800 & XR500), as official ROOter auto-builds ended at OpenWrt 21. Tested daily on an XR500 paired with a Sierra Wireless EM7511 USB modem.

- **Modem & carrier aggregation**: EM7511 runs in pure QMI mode (`AT!USBCOMP=1,1,10D`, `raw_ip=Y`) for lower latency than MBIM. With `AT!IMPREF="GENERIC"`, it aggregates B3 (20 MHz) and B7 (20 MHz) for 40 MHz 2CA bandwidth.

- **AT & SMS port**: Communication port is preset to `0` (`modem.customize.comm='tty0'`, `/dev/ttyUSB0`), so QMI data and SMS work out of the box without entering `1199:9091` or installing `ext-sms`. If you switch to another USB modem (such as one needing Port `2`), change it back to `Default` or `2` under `Modem -> Custom Modem Ports`.


- **Network stability**: Routing/NAT Offloading is disabled (`None`) because USB `qmi_wwan` (`raw-ip`) does not support hardware NAT offloading and enabling it results in obtaining an IP without internet access. Packet steering is set to `'2'` (`Enabled`, all CPUs) to balance network interrupts across both IPQ8065 cores.

- **Boot script fix**: Removed `/etc/uci-defaults/powerupsettingz.sh` and added `/etc/uci-defaults/zz-custom-network` to run last. The stock script reset `packet_steering='1'` and `flow_offloading_hw='1'`, triggered extra network and firewall restarts, and exited with an error when editing the removed `/etc/opkg/distfeeds.conf` (25.12.6 uses `apk`), causing OpenWrt to re-run it on every reboot.

- **Image selection**: Use `.img` (`factory`) for first-time flashing from stock Netgear firmware, and `.bin` (`sysupgrade`) when upgrading from an existing OpenWrt installation. Do not keep old settings when upgrading across major versions (for example, from OpenWrt 21).

- **Disclaimer**: Shared as a personal build by a non-developer. Verify all SHA256 hashes on the v25.12.6 release page before flashing, and flash at your own risk.

## 中文

- **版本簡介**：以 AI 協助編譯的個人自用韌體，適用於 `ipq806x/generic`（Netgear Nighthawk X4S R7800 與 XR500），填補官方 ROOter 自動編譯停在 OpenWrt 21 後的空缺。實測於 XR500 搭配 Sierra Wireless EM7511 USB 數據機，日常連線穩定。

- **數據機與載波聚合**：EM7511 設為純 QMI 模式（`AT!USBCOMP=1,1,10D`、`raw_ip=Y`），延遲低於 MBIM；在 `AT!IMPREF="GENERIC"` 配置下，可自動啟用 B3（20 MHz）與 B7（20 MHz）2CA 載波聚合，合共 40 MHz 頻寬。

- **通訊埠與短訊**：全域通訊埠已預設為 `0`（`modem.customize.comm='tty0'`，對應 `/dev/ttyUSB0`），無須填寫 `1199:9091` 或額外安裝 `ext-sms` 即可在 QMI 模式下正常上網與收發 SMS。日後若更換其他品牌數據機（例如需改用 Port `2`），可於網頁介面 `Modem -> Custom Modem Ports` 調回 `Default` 或 `2`。

- **網絡加速與穩定性**：Routing/NAT Offloading 設為停用（`None`），因 USB `qmi_wwan`（`raw-ip`）不支援硬件 NAT 加速，開啟會導致取得 IP 卻無法上網；Packet steering 設為 `'2'`（啟用並分配至所有 CPU），讓雙核 IPQ8065 平均分擔網絡軟中斷。

- **開機腳本修復**：已移除 `/etc/uci-defaults/powerupsettingz.sh`，改由排在最後執行的 `/etc/uci-defaults/zz-custom-network` 寫入設定。原版腳本會寫回 `packet_steering='1'` 與 `flow_offloading_hw='1'`，多執行兩次網絡與防火牆重啟，並在修改已不存在的 `/etc/opkg/distfeeds.conf` 時（25.12.6 已改用 `apk`）報錯退出，導致系統每次重新開機皆重複執行該腳本。

- **映像檔選擇**：由 Netgear 原廠韌體首次刷入請使用 `.img`（`factory`）；由既有 OpenWrt 系統升級請使用 `.bin`（`sysupgrade`）。跨大版本升級（例如由 OpenWrt 21 升上 25.12.6）時，請勿勾選保留舊設定。

- **校驗與聲明**：非開發者之個人編譯分享。刷機前請前往 v25.12.6 發佈頁面逐字核對四組 SHA256 雜湊值，刷機風險自負。
