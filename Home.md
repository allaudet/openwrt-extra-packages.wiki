# OpenWrt Extra Packages
## Kernel cfg80211
_compat-wireless_ drivers used on the openwrt main package doesn't implements all the _cfg80211_ calls needed by some wireless kernel modules, and if you try to compile and use one of those moduels u came out with somethng like this:
```{r, engine='bash', count_lines}
root@OpenWrt / # insmod 8188eu
[   39.096854] 8188eu: Unknown symbol cfg80211_inform_bss_width_frame (err 0)
[   39.105429] 8188eu: Unknown symbol wiphy_new (err 0)
[   39.112499] 8188eu: Unknown symbol cfg80211_del_sta (err 0)
failed to insert /lib/modules/3.18.27/8188eu.ko
root@OpenWrt / #
```
To overcome this problem, I've decide to compile the kernel ones using the code found in this repository.

And after compiling the the kernel cfg80211 module, the hostapd package have to be modified in order to enable the nl80211 support.
```diff
diff --git a/package/network/services/hostapd/Makefile b/package/network/services/hostapd/Makefile
index 8e706dc..120f2b5 100644
--- a/package/network/services/hostapd/Makefile
+++ b/package/network/services/hostapd/Makefile
@@ -26,7 +26,7 @@ PKG_BUILD_PARALLEL:=1
 PKG_CONFIG_DEPENDS:= \
        CONFIG_WPA_SUPPLICANT_NO_TIMESTAMP_CHECK \
        CONFIG_PACKAGE_kmod-ath9k \
-       CONFIG_PACKAGE_kmod-cfg80211 \
+       CONFIG_PACKAGE_kmod-kernel-wireless \
        CONFIG_PACKAGE_hostapd \
        CONFIG_PACKAGE_hostapd-mini \
        CONFIG_PACKAGE_kmod-hostap \
@@ -64,8 +64,8 @@ ifneq ($(CONFIG_DRIVER_11N_SUPPORT),)
 endif
 
 DRIVER_MAKEOPTS= \
-       CONFIG_ACS=$(CONFIG_PACKAGE_kmod-cfg80211) \
-       CONFIG_DRIVER_NL80211=$(CONFIG_PACKAGE_kmod-cfg80211) \
+       CONFIG_ACS=$(CONFIG_PACKAGE_kmod-kernel-wireless) \
+       CONFIG_DRIVER_NL80211=$(CONFIG_PACKAGE_kmod-kernel-wireless) \
        CONFIG_DRIVER_HOSTAP=$(CONFIG_PACKAGE_kmod-hostap) \
        CONFIG_IEEE80211N=$(HOSTAPD_IEEE80211N) \
        CONFIG_DRIVER_WEXT=$(CONFIG_DRIVER_WEXT_SUPPORT) \
@@ -100,7 +100,7 @@ ifdef CONFIG_USE_GLIBC
   TARGET_LDFLAGS_C += -lrt
 endif
 
-DRV_DEPENDS:=+PACKAGE_kmod-cfg80211:libnl-tiny
+DRV_DEPENDS:=+PACKAGE_kmod-kernel-wireless:libnl-tiny
 
 define Package/hostapd/Default
   SECTION:=net
@@ -304,7 +304,7 @@ ifeq ($(findstring supplicant,$(BUILD_VARIANT)),)
   TARGET_LDFLAGS += -lubox -lubus
 endif
 
-ifdef CONFIG_PACKAGE_kmod-cfg80211
+ifdef CONFIG_PACKAGE_kmod-kernel-wireless
   TARGET_LDFLAGS += -lm -lnl-tiny
 endif
```
Finally we can compile the wireless driver module.

### AP configuration
```bash
ifconfig wlan0 10.5.5.1 netmask 255.255.255.0 broadcast 10.5.5.255
```
```bash
vim /var/run/hostapd-wlan0.conf
```
```
driver=nl80211
logger_syslog=127
logger_syslog_level=2
logger_stdout=127
logger_stdout_level=2
hw_mode=g
channel=11

ieee80211n=1
ht_coex=0
ht_capab=[SHORT-GI-20][SHORT-GI-40]

interface=wlan0
ctrl_interface=/var/run/hostapd
disassoc_low_ack=1
preamble=1
wmm_enabled=1
ignore_broadcast_ssid=0
uapsd_advertisement_enabled=1
wpa_passphrase=1234567890
auth_algs=1
wpa=2
wpa_pairwise=CCMP
ssid=My_AP_Test
wpa_key_mgmt=WPA-PSK
okc=0
disable_pmksa_caching=1
bssid=00:0f:60:03:be:ee
```
```bash
hostapd -P /var/run/hostapd-wlan0.pid -B /var/run/hostapd-wlan0.conf
```
### Configuration Issues
The fist issue we find is that restarting the network disables the wlan0 interface created by the driver.

And the responsible of that is: `/lib/netifd/wireless/mac80211.sh`, which at some point makes some call that turn off the wlan0 interface and can't turn it on again.

## Disable Driver Debug

This fails:
```diff
diff --git a/kernel/net/rtl871x/src/include/autoconf.h b/kernel/net/rtl871x/src/include/autoconf.h
index 91f3eec..3ffd89a 100644
--- a/kernel/net/rtl871x/src/include/autoconf.h
+++ b/kernel/net/rtl871x/src/include/autoconf.h
@@ -382,14 +382,14 @@
  */
 #define DBG    1
 
-#define CONFIG_DEBUG /* DBG_871X, etc... */
+//#define CONFIG_DEBUG /* DBG_871X, etc... */
 //#define CONFIG_DEBUG_RTL871X /* RT_TRACE, RT_PRINT_DATA, _func_enter_, _func_exit_ */
 
-#define CONFIG_PROC_DEBUG
+//#define CONFIG_PROC_DEBUG
 
-#define DBG_CONFIG_ERROR_DETECT
+//#define DBG_CONFIG_ERROR_DETECT
 //#define DBG_CONFIG_ERROR_DETECT_INT
-#define DBG_CONFIG_ERROR_RESET
+//#define DBG_CONFIG_ERROR_RESET
 
 //#define DBG_IO
 //#define DBG_DELAY_OS
```