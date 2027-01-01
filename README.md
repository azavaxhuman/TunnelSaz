<div align="center">

<a href="https://azavaxhuman.github.io/TunnelSaz-Docs/"><img src="https://azavaxhuman.github.io/TunnelSaz-Docs/readme/banner.svg" width="100%" alt="TunnelSaz · تانل‌ساز"></a>

<h3>24 tunnel engines, one panel</h3>
<h3 dir="rtl" align="center">۲۴ موتور تانل، یک پنل</h3>

<a href="https://github.com/azavaxhuman/TunnelSaz/releases/latest"><img src="https://img.shields.io/github/v/release/azavaxhuman/TunnelSaz?style=for-the-badge&label=Release&labelColor=0a0f14&color=0edb7b" alt="Latest release"></a>
<a href="https://azavaxhuman.github.io/TunnelSaz-Docs/en/install-panel/"><img src="https://img.shields.io/badge/Ubuntu-22.04_to_26.04-e95420?style=for-the-badge&labelColor=0a0f14&logo=ubuntu&logoColor=white" alt="Ubuntu: 22.04 to 26.04"></a>
<a href="https://azavaxhuman.github.io/TunnelSaz-Docs/en/install-panel/"><img src="https://img.shields.io/badge/Debian-12_and_13-a81d33?style=for-the-badge&labelColor=0a0f14&logo=debian&logoColor=white" alt="Debian: 12 and 13"></a>
<a href="https://azavaxhuman.github.io/TunnelSaz-Docs/en/install-panel/"><img src="https://img.shields.io/badge/CPU-amd64_%7C_arm64-3b4a57?style=for-the-badge&labelColor=0a0f14" alt="CPU: amd64 | arm64"></a>

<a href="https://t.me/TunnelSaz"><img src="https://img.shields.io/badge/Channel-@TunnelSaz-26a5e4?style=for-the-badge&labelColor=0a0f14&logo=telegram&logoColor=white" alt="Channel: @TunnelSaz"></a>
<a href="https://t.me/tunnelsazTalk"><img src="https://img.shields.io/badge/Community-@tunnelsazTalk-26a5e4?style=for-the-badge&labelColor=0a0f14&logo=telegram&logoColor=white" alt="Community: @tunnelsazTalk"></a>
<a href="https://t.me/Tunnelsazbot"><img src="https://img.shields.io/badge/License_bot-@Tunnelsazbot-26a5e4?style=for-the-badge&labelColor=0a0f14&logo=telegram&logoColor=white" alt="License bot: @Tunnelsazbot"></a>
<a href="https://azavaxhuman.github.io/TunnelSaz-Docs/"><img src="https://img.shields.io/badge/Guide-7_languages-0edb7b?style=for-the-badge&labelColor=0a0f14&logo=readthedocs&logoColor=white" alt="Guide: 7 languages"></a>

**[English](#english)** &nbsp;|&nbsp; **[فارسی](#فارسی)**

</div>

## فارسی

تانل‌ساز ترافیک کاربران را از یک سرور به سرور دیگر می‌رساند. تانل‌ها را از مرورگر می‌سازید و وضعیتشان را همان‌جا می‌بینید. اگر پنل مدتی از دسترس خارج شود، تانل‌ها قطع نمی‌شوند.

- **تانل‌یاب** تانل‌های ممکن بین دو سرور را می‌سازد، یکی‌یکی تست می‌کند و بهترین را پیشنهاد می‌دهد.
- **مسیر پشتیبان خودکار** با قطع شدن یک تانل، کاربران را به تانل سالم بعدی می‌برد و **پخش بار** آن‌ها را بین چند تانل تقسیم می‌کند. ★
- **زنجیره‌ی تانل** ترافیک را پشت سر هم از حداکثر ۵ سرور رد می‌کند. ★
- **هشدارها و پشتیبان** به ربات تلگرام خودتان می‌آید. ★
- **فوروارد پورت** و نمودار زنده‌ی ترافیک در همه‌ی پلن‌ها هست.

### نصب

روی یک سرور خام، با کاربر `root`. برای به‌روزرسانی هم همین دستور را دوباره بزنید.

</div>

```bash
bash <(curl -fsSL https://github.com/azavaxhuman/TunnelSaz/releases/latest/download/get.sh)
```

<div dir="rtl">

1. آدرسی را که جلوی `Panel address` نشان می‌دهد باز کنید و وارد شوید.
2. لایسنس رایگان را از [&lrm;@Tunnelsazbot](https://t.me/Tunnelsazbot) بگیرید.
3. در «سرورها»، سرور دوم را اضافه کنید و دستوری را که پنل می‌دهد روی آن اجرا کنید.
4. «ساخت تانل» را بزنید، یا انتخاب را به تانل‌یاب بسپارید.

### موتورها

| راه عبور | موتورها |
| --- | --- |
| معکوس: سرور خارج به سرور ایران وصل می‌شود | [Rathole](https://azavaxhuman.github.io/TunnelSaz-Docs/engine-guides/rathole/)، [Rathole Plus](https://azavaxhuman.github.io/TunnelSaz-Docs/engine-guides/rathole-plus/)&nbsp;★&lrm;، [Backhaul](https://azavaxhuman.github.io/TunnelSaz-Docs/engine-guides/backhaul/)، [Frp](https://azavaxhuman.github.io/TunnelSaz-Docs/engine-guides/frp/) |
| مستقیم یا معکوس، با ظاهر ترافیک وب | [Shift Tunnel](https://azavaxhuman.github.io/TunnelSaz-Docs/engine-guides/shift-tunnel/)&nbsp;★&lrm;، [Xray](https://azavaxhuman.github.io/TunnelSaz-Docs/engine-guides/xray/)&nbsp;★&lrm;، [GOST](https://azavaxhuman.github.io/TunnelSaz-Docs/engine-guides/gost/) |
| مستقیم، با WebSocket، TLS یا یک اتصال TCP رمزشده | [Chisel](https://azavaxhuman.github.io/TunnelSaz-Docs/engine-guides/chisel/)&nbsp;★&lrm;، [Wstunnel](https://azavaxhuman.github.io/TunnelSaz-Docs/engine-guides/wstunnel/)، [WatTunnel](https://azavaxhuman.github.io/TunnelSaz-Docs/engine-guides/wattunnel/)&nbsp;★&lrm;، [WaterWall](https://azavaxhuman.github.io/TunnelSaz-Docs/engine-guides/waterwall/)&nbsp;★&lrm; |
| مستقیم، روی UDP | [Hysteria 2](https://azavaxhuman.github.io/TunnelSaz-Docs/engine-guides/hysteria/)&nbsp;★&lrm;، [WireGuard](https://azavaxhuman.github.io/TunnelSaz-Docs/engine-guides/wireguard/)&nbsp;★&lrm;، [AmneziaWG](https://azavaxhuman.github.io/TunnelSaz-Docs/engine-guides/amneziawg/)&nbsp;★&lrm; |
| داخل درخواست‌های DNS، وقتی راه دیگری باز نیست | [DNSTT](https://azavaxhuman.github.io/TunnelSaz-Docs/engine-guides/dnstt/)، [MasterDnsVPN](https://azavaxhuman.github.io/TunnelSaz-Docs/engine-guides/masterdnsvpn/)&nbsp;★&lrm;، [Slipstream](https://azavaxhuman.github.io/TunnelSaz-Docs/engine-guides/slipstream/)&nbsp;★&lrm; |
| با بسته‌های ping، IP خام و TCP ساختگی | [IPX](https://azavaxhuman.github.io/TunnelSaz-Docs/engine-guides/ipx/)&nbsp;★&lrm;، [PingTunnel](https://azavaxhuman.github.io/TunnelSaz-Docs/engine-guides/pingtunnel/)، [Phantun](https://azavaxhuman.github.io/TunnelSaz-Docs/engine-guides/phantun/)، [Paqet](https://azavaxhuman.github.io/TunnelSaz-Docs/engine-guides/paqet/)، [Paqet Plus](https://azavaxhuman.github.io/TunnelSaz-Docs/engine-guides/paqet/)&nbsp;★&lrm; |
| با خود کرنل لینوکس، سبک و بدون رمزنگاری | [Kernel Link](https://azavaxhuman.github.io/TunnelSaz-Docs/engine-guides/kernel-link/)، [Kernel Forward](https://azavaxhuman.github.io/TunnelSaz-Docs/engine-guides/kernel-forward/) |

★ یعنی در پلن‌های Pro و Plus. بقیه رایگان است. [مقایسه‌ی پلن‌ها](https://azavaxhuman.github.io/TunnelSaz-Docs/plans/)

</div>

<details>
<summary>Key fingerprints · اثر انگشت کلیدها</summary>

The installer and the panel show these. If yours differ, stop.<br>
نصب‌کننده و پنل همین‌ها را نشان می‌دهند. اگر فرق داشت، ادامه ندهید.

| Key · کلید | Fingerprint · اثر انگشت |
| --- | --- |
| Release · انتشار | `9380 2a72 141b a1b2 7ad3` |
| Node · نود | `72c0 e37a fb49 84fa ffa5` |

</details>


## English

TunnelSaz carries your users' traffic from one server to another. You build and watch the tunnels from your browser, and they stay up if the panel goes down for a while.

- **Tunnel Finder** builds the possible tunnels between two servers, tests them one by one and suggests the best.
- **Automatic backup route** moves users to the next healthy tunnel when one goes down, and **load balancing** spreads them over several. ★
- **Tunnel chain** sends traffic through up to 5 servers in a row. ★
- **Alerts and backups** arrive in your own Telegram bot. ★
- **Port forwarding** and live traffic charts are in every plan.

<div align="center"><img src="https://azavaxhuman.github.io/TunnelSaz-Docs/readme/panel.webp" width="760" alt="Tunnel Finder in the TunnelSaz panel"></div>

### Install

On a fresh server, as `root`. Run it again later to update.

```bash
bash <(curl -fsSL https://github.com/azavaxhuman/TunnelSaz/releases/latest/download/get.sh)
```

1. Open the `Panel address` it prints and sign in.
2. Get your free license from [@Tunnelsazbot](https://t.me/Tunnelsazbot).
3. In "Servers", add your second server and run the command the panel gives you on it.
4. Press "Create tunnel", or let Tunnel Finder choose.

### Engines

| How it gets through | Engines |
| --- | --- |
| Reverse: the foreign server connects to the Iran server | [Rathole](https://azavaxhuman.github.io/TunnelSaz-Docs/en/engine-guides/rathole/), [Rathole Plus](https://azavaxhuman.github.io/TunnelSaz-Docs/en/engine-guides/rathole-plus/)&nbsp;★&lrm;, [Backhaul](https://azavaxhuman.github.io/TunnelSaz-Docs/en/engine-guides/backhaul/), [Frp](https://azavaxhuman.github.io/TunnelSaz-Docs/en/engine-guides/frp/) |
| Direct or reverse, can look like web traffic | [Shift Tunnel](https://azavaxhuman.github.io/TunnelSaz-Docs/en/engine-guides/shift-tunnel/)&nbsp;★&lrm;, [Xray](https://azavaxhuman.github.io/TunnelSaz-Docs/en/engine-guides/xray/)&nbsp;★&lrm;, [GOST](https://azavaxhuman.github.io/TunnelSaz-Docs/en/engine-guides/gost/) |
| Direct, over WebSocket, TLS or one encrypted TCP connection | [Chisel](https://azavaxhuman.github.io/TunnelSaz-Docs/en/engine-guides/chisel/)&nbsp;★&lrm;, [Wstunnel](https://azavaxhuman.github.io/TunnelSaz-Docs/en/engine-guides/wstunnel/), [WatTunnel](https://azavaxhuman.github.io/TunnelSaz-Docs/en/engine-guides/wattunnel/)&nbsp;★&lrm;, [WaterWall](https://azavaxhuman.github.io/TunnelSaz-Docs/en/engine-guides/waterwall/)&nbsp;★&lrm; |
| Direct, over UDP | [Hysteria 2](https://azavaxhuman.github.io/TunnelSaz-Docs/en/engine-guides/hysteria/)&nbsp;★&lrm;, [WireGuard](https://azavaxhuman.github.io/TunnelSaz-Docs/en/engine-guides/wireguard/)&nbsp;★&lrm;, [AmneziaWG](https://azavaxhuman.github.io/TunnelSaz-Docs/en/engine-guides/amneziawg/)&nbsp;★&lrm; |
| Inside DNS queries, for when little else gets through | [DNSTT](https://azavaxhuman.github.io/TunnelSaz-Docs/en/engine-guides/dnstt/), [MasterDnsVPN](https://azavaxhuman.github.io/TunnelSaz-Docs/en/engine-guides/masterdnsvpn/)&nbsp;★&lrm;, [Slipstream](https://azavaxhuman.github.io/TunnelSaz-Docs/en/engine-guides/slipstream/)&nbsp;★&lrm; |
| Ping, raw IP and fake TCP packets | [IPX](https://azavaxhuman.github.io/TunnelSaz-Docs/en/engine-guides/ipx/)&nbsp;★&lrm;, [PingTunnel](https://azavaxhuman.github.io/TunnelSaz-Docs/en/engine-guides/pingtunnel/), [Phantun](https://azavaxhuman.github.io/TunnelSaz-Docs/en/engine-guides/phantun/), [Paqet](https://azavaxhuman.github.io/TunnelSaz-Docs/en/engine-guides/paqet/), [Paqet Plus](https://azavaxhuman.github.io/TunnelSaz-Docs/en/engine-guides/paqet/)&nbsp;★&lrm; |
| Linux's own kernel, light and without encryption | [Kernel Link](https://azavaxhuman.github.io/TunnelSaz-Docs/en/engine-guides/kernel-link/), [Kernel Forward](https://azavaxhuman.github.io/TunnelSaz-Docs/en/engine-guides/kernel-forward/) |

★ is in the Pro and Plus plans, the rest is free. [Compare the plans](https://azavaxhuman.github.io/TunnelSaz-Docs/en/plans/)

<div dir="rtl">

