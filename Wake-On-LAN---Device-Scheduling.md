# Wake On Lan (WOL)

WOL is a standard invented by AMD in 1995 to start computers over network via LAN. 
Today almost every computer supports it, mostly it is required to enable it in the `BIOS/UEFI` and
preapring the operation system for it.

## Usage in Home
1. If you have prepared your device(s) for WOL, you can easily start them via home (right click on a device in `Home.WPF` and click `Wake up device`)
2. It can also be used for scheduling uptime for devices.

><picture>
><source media="(prefers-color-scheme: light)" srcset="https://github.com/Mqxx/GitHub-Markdown/blob/main/blockquotes/badge/light theme/warning.svg">
><img alt="Warning" src="https://github.com/Mqxx/GitHub-Markdown/blob/main/blockquotes/badge/dark-theme/warning.svg"></picture><br>
> WOL works only if the device is properly configured and if the mac address for the device is known!

## Device Scheduling
To mange device scheduling click `Manage rules` in the menu:

![Scheduling](https://user-images.githubusercontent.com/10423894/216772718-dd9404f4-f2dd-4456-9ddf-208524396269.png)

- In this dialog you can manage (add/edit/remove) all your defined rules.
- You can define more than one rule per device.
- It is possible to define a custom mac address (e.g. if the system has detected the wrong mac)
- Each rule has a boot and shutdown-action:
    - You can set a time for each time (24h format)
    - If you want to deactive a rule temporary you can disable the `IsActive`-flag
    - You can specify the actions for each rule:
    - **Boot**:
         - Wake On Lan
         - External API Call (e.g. your API)
         - None (e.g. if you only want to restart a device)
    - **Shutdown**:
         - Shutdown/Restart
         - External API Call (e.g. your API)
         - Exeuce a command for this device (shell/batch)
         - None


## How to setup WOL
- Its important that the netowrk adapter still has power if the device is off, otherwise it cannot recieve the magic package!

### BIOS/UEFI Settings
- Ensure that `Power On Device via PCI(e)` is enabled
- Ensure that `S4/S5 Wake On LAN` Setting is enabled (only on some computers)

- Example screenshots:
- ![PCI Devices Power ON](https://user-images.githubusercontent.com/10423894/216772807-22ed1be0-4518-4947-b60a-363d08c43494.png)
- ![S4S5 Wake ON LAN](https://user-images.githubusercontent.com/10423894/216772813-62901b32-0883-4c73-b56e-a8e77bae3b35.png)

### Windows Network Adapter Settings
- Make sure that `Only allow a magic packet to wake the computer` is enabled:
- ![Windows](https://user-images.githubusercontent.com/10423894/216772939-6ac3590b-486f-4f10-bb8a-14eaf3994bd2.png)

### Ubuntu Configuration
- `sudo apt-get install ethtool`

With the following command you can enable WOL to recieve the magic package:
- `sudo ethtool -s eth0 wol g` (`eth0` is your network adapter)

To enable it on every start you have to create a `systemd`-service (`/etc/systemd/system/wol.service`):
```
[Unit]
Description=Configure Wake-up on LAN
After=network-online.target

[Service]
Type=oneshot
ExecStart=/sbin/ethtool -s eth0 wol g

[Install]
WantedBy=basic.target
```
(Also here replace `eth0` with your network adapter)

Finally enable the service:
1. `sudo systemctl enable wol.service`
2. `sudo systemctl daemon-reload`




