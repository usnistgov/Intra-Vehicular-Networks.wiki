BEST PRACTICE: MAKE A BACKUP FOR ALL THE FILES THAT WE WILL EDIT BELOW
======================================================================

Download hostap + dsnmasq packages
      sudo apt-get install dnsmasq hostapd 
 
Add the following line to the bottom of the file:  
      sudo nano /etc/dhcpcd.conf 
 
                denyinterfaces wlan0 
 
 edit the wlan0 section so that it looks like this: 
     sudo nano /etc/network/interfaces 
 
              allow-hotplug wlan0   
              iface wlan0 inet static   
              address 172.24.1.1 
              netmask 255.255.255.0 
              network 172.24.1.0 
              broadcast 172.24.1.255 

 
Restart dhcpcd with : 
        sudo service dhcpcd restart 

reload the configuration for wlan0 with 
        sudo ifdown wlan0 
        sudo ifup wlan0 
 
*********************
CONFIGURE HOSTAPD 
*********************

Create a new configuration file with 
  sudo nano /etc/hostapd/hostapd.conf

Edit this file with the parameters below  : 

# This is the name of the WiFi interface we configured above 
interface=wlan0 
# Use the nl80211 driver with the brcmfmac driver 
driver=nl80211 
# This is the name of the network 
ssid=Pi3-AP 
# Use the 2.4GHz  
band 
hw_mode=g 
# Use channel 6 
channel=6 
# Enable 802.11n 
ieee80211n=1 
# Enable WMM 
wmm_enabled=1 
# Enable 40MHz channels with 20ns guard interval 
 ht_capab=[HT40][SHORT-GI-20][DSSS_CCK-40] 
 # Accept all MAC addresses 
 macaddr_acl=0 
 # Use WPA authentication 
 auth_algs=1 
 # Require clients to know the network name 
 ignore_broadcast_ssid=0 
 # Use WPA2 
 wpa=2 
 # Use a pre-shared key 
 wpa_key_mgmt=WPA-PSK 
 # The network passphrase 
 wpa_passphrase=antdPie3
 # Use AES, instead of TKIP 
 rsn_pairwise=CCMP 
 
 We can check if it's working at this stage by running 
 
sudo /usr/sbin/hostapd /etc/hostapd/hostapd.conf.  
 
If it's all gone well thus far, you should be able to see to the network Pi3-AP If you try connecting to it, you will see some output from the Pi, but you won't receive an IP address until we set up dnsmasq in the next step. 

Use Ctrl+C to stop it. 
 
We also need to tell hostapd where to look for the config file when it starts up on boot.  

Open up the default configuration file with  
      sudo nano /etc/default/hostapd  
 
and find the line  
 
#DAEMON_CONF=""  
 
and replace it with  
 
DAEMON_CONF="/etc/hostapd/hostapd.conf" 

*****************************
CONFIGURE DNSMASQ 
*****************************
 
Keep a backup file of the dnsmasq.conf. 
       sudo mv /etc/dnsmasq.conf /etc/dnsmasq.conf.orig   
       sudo nano /etc/dnsmasq.conf   
 
Paste the following into the new file (replace old content because it contains a lot of information that we won’t use):  

interface=wlan0       
# Use interface wlan0    
listen-address=172.24.1.1  
# Explicitly specify the address to listen on   
bind-interfaces  
# Bind to the interface to make sure we aren't sending things elsewhere   
server=8.8.8.8        
# Forward DNS requests to Google DNS   
domain-needed     
# Don't forward short names   
bogus-priv   
# Never forward addresses in the non-routed address spaces.   
dhcp-range=172.24.1.50,172.24.1.150,12h  
# Assign IP addresses between 172.24.1.50 and 172.24.1.150 with a 12 hour lease time   
 
SET UP IPV4 FORWARDING 

One of the last things that we need to do before we send traffic anywhere is to enable packet forwarding. To do this, open up the sysctl.conf file with  
sudo nano /etc/sysctl.conf,  

and remove the # from the beginning of the line containing  
net.ipv4.ip_forward=1.  
 
activate it immediately with instead of waiting for the next reboot done earlier:  
sudo sh -c "echo 1 > /proc/sys/net/ipv4/ip_forward" 
 
To share our Pi's internet connection to our devices connected over WiFi by configuring a NAT between our wlan0 (built in) interface and our wlan1(dongle) interface. 

We can do this using the following commands: 
        sudo iptables -t nat -A POSTROUTING -o wlan1 -j MASQUERADE  

        sudo iptables -A FORWARD -i wlan1 -o wlan0 -m state –state RELATED,ESTABLISHED -j ACCEPT   

        sudo iptables -A FORWARD -i wlan0 -o wlan1 -j ACCEPT 
 
to applied these rules every time, we reboot the Pi, we run  
        sudo sh -c "iptables-save > /etc/iptables.ipv4.nat"  
 
 
to save the rules to the file /etc/iptables.ipv4.nat.  Now we need to run this after each reboot, so open the rc.local file with  
 
        sudo nano /etc/rc.local  
 
and just above the line exit 0, add the following line:  
       iptables-restore < /etc/iptables.ipv4.nat  

Now we just need to start our services: 
       sudo service hostapd start   
       sudo service dnsmasq start   
       sudo /usr/sbin/hostapd /etc/hostapd/hostapd.conf. 
 
 
That’s it. you can now connect your wifi-client to the WI-FI access point within the raspberry Pi.And thanks to the Wi-Fi dongle client plugged in the raspberry Pi, which allows it to connect to the internet + enbaling NAT and IP forwarding features, our Raspberry Pi will behave as a router for the Wi-Fi clients.


 
