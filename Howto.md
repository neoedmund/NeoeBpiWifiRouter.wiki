# Steps of turning Banana Pi/Pro into a wireless router.


![](https://raw.githubusercontent.com/neoedmund/NeoeBpiWifiRouter/master/DSC_0099_s.jpg)


### Linux

  You can install any linux distro avaliable on BPi, see http://www.lemaker.org/resources/9-38/image_files.html
  Here we use Raspbian as example.

### Hostapd

  We need a usb wifi usb adapter. Usually we use it as a receiver(station mode), here we use it as a transmitter(AP mode).
  Recent hardware mostly support AP mode, even can activate AP and station mode at the same time.
  Here we only use AP mode.

  ```
                    +------------BPI--------+                           +---> clients (Windows, Mac)
                    |                       |                           |
  ADSL Modem(internet) ---> ethernet port --------> wifi usb adapter ---+---> clients (Linux)
                    |                       |                           |
                    +-----------------------+                           +---> clients (Android, iOS)
  ```
  Another topology of  Gbps Ethernet home network
  ```
+----------------------+
|1Gbps Ethernet  Switch|
+---------+------------+
          |
          |-------- EPON/GPON Modem   [192.168.1.1]  ------ internet
          |
          |-------- BPI (pppoe to Modem)  [192.168.1.2(as default gateway of other devices)]
          |
          |-------- PC 1
          |
          |-------- PC 2
          |
          |-------- PC 3
          |
          |-------- Wifi AP Station
          |

  ```



    Install hostapd:    `apt-get install hostapd`

  ```
  # cat /etc/hostapd/hostapd.conf
  interface=wlan0
  ssid=YOUR_WIFI_SSID
  hw_mode=g
  channel=1

  auth_algs=1
  wpa=2
  wpa_passphrase=YOUR_WIFI_PASSWORD
  wpa_key_mgmt=WPA-PSK
  wpa_pairwise=TKIP
  rsn_pairwise=CCMP

  macaddr_acl=0
  ```
  Here we enabled 11g, you can also enable 11n on your needs, like add
  ```
  ieee80211n=1          # 802.11n support
  wmm_enabled=1         # QoS support
  ```
  to the config file, just be sure that your hardware supports the features.

  We also need to set the ip address for wlan0(the wifi adapter)
  ```
  # cat /etc/network/interfaces
  auto lo
  iface lo inet loopback

  auto eth0
  iface eth0 inet static
        address 192.168.1.2  # suppose your adsl modem is 192.168.1.1
        network 192.168.1.0

  # WIFI AP
  auto wlan0
  iface wlan0 inet static
    address 192.168.10.1
    netmask 255.255.255.0

  # ADSL -- this will also be automatically added after your following the next step
  auto dsl-provider
  iface dsl-provider inet ppp
  pre-up /sbin/ifconfig eth0 up # line maintained by pppoeconf
  provider dsl-provider
  ```

  run `ifdown wlan0` and `ifup wlan0` then the AP is already set up. You can connect your clients to it, thougth internet access is not yet configured.

### PPPoE

  Let's connect the BPi to internet via PPPoE(in case).
  
  There is a convience command `pppoeconf` to detect and auto config PPPoE for you.
  
  If you cannot find the command, you can install it: `apt-get install pppoe pppoeconf`
  
  `pppoeconf` will prompt you to input user and password for ADSL.
  
  If you want to change it later, the username is in `/etc/ppp/peers/dsl-provider` and password in `/etc/ppp/chap-secrets`.
  
  You can use `pon` and `poff` to turn on/off manually. Make sure it is auto turned on when you reboot BPi(by default), if not you may add `pon` in your `/etc/rc.local` script.

  Then you can access internet on your BPi, just ssh into your BPi and try something like `wget yahoo.com`.

### IP_forward and security

  Now, the BPi can access internet but the clients cannot yet, we need to do the magic of "IP forwarding".
  
  
  `echo 1 > /proc/sys/net/ipv4/ip_forward`
  and  add a line to `/etc/sysctl.conf`
  ```
  net.ipv4.ip_forward = 1
  ```

  We also need iptables commands , we can make a file like `nat.sh` and add it to `/etc/rc.local` to make it run every time BPi boot.
  ```
  iptables -P INPUT DROP
  iptables -P OUTPUT ACCEPT
  iptables -P FORWARD DROP

  iptables -t nat -A POSTROUTING -o ppp0 -j MASQUERADE
  iptables -A FORWARD -i ppp0 -o wlan0 -m state --state RELATED,ESTABLISHED -j ACCEPT
  iptables -A FORWARD -i wlan0 -o ppp0 -j ACCEPT

  iptables -A INPUT -i lo -j ACCEPT
  iptables -A INPUT -i wlan0 -j ACCEPT
  iptables -A INPUT -m state --state ESTABLISHED,RELATED -j ACCEPT
  ```
  This script did the ip forwarding, and drop every access initial from outter(internet) side.
  
  With this script the outter side even cannot ping the BPi, they also don't need to, because our BPi is not a service provider, but a cloaked visiter to the internet,
  so we are quit safe.
  
  If you need access from outside, like ssh to your BPi from office. you can open some port. like add `iptables -A INPUT -p tcp --dport 22 -j ACCEPT`,
  
  Note iptables is very flexible, you can dig deep into it, make it fit your needs. Here we just introduce the basic usage.

  Now If you are lucky, you can already visit internet from your clients.


### DNS

  Sometime the default DNS server set by PPPoE, is not so good, we prefer trusted hosts like `8.8.8.8` or `208.67.222.222`.
  
  Here we install `neoednsproxy`, it can redirect the DNS request to trusted hosts.
  
  Now we set DNS as `127.0.0.1` on BPi and clients can use '192.168.10.1'(the BPi) as DNS.


### DHCP

  DHCP on wifi likely slows things down. Here we don't use DHCP, we set static IP on every client. So we can tell which client the traffic belongs to.
  
  But if you insist, you can install dhcp service like `udhcp` or something else, though they are slow in my case.

### Squid

  Squid(http://www.squid-cache.org/) is a web caching proxy, it could speed up internet browsing, especially there are serveral people using the internet.
  
  It's optional. The default configure should be okay, and just make sure the cache size will not fill up all your disk.
  
  It can also be used on Android devices, by long press on the wifi connection and select `modify network`, but Android does not support user/password on proxy currently though.


### Monitoring

  - real time monitoring
  
    `iftop` is a good tool, `iftop -i wlan0 -B` shows what happend currently on wlan0.
    
  - long term  monitoring
  
    `vnstat` shows statistics of network.
    
  - linux has so many tools you can try and use.

### Troubleshooting

  After everything is configured, BPi may occasionally not work, the easy and safe way to solve it is to unplug and replug the usb power supply of BPi,
  it will work again, you can check log file or others to find more detail if you have time.


