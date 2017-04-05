
These instructions describe how the RADAR Platform can be used for streaming data collection on a local network with the Empatica E4 devices (which do need an outbound connection to data.empatica.com). The context here was the RADAR Epilepsy Patient in-hospital data collection study where data from the E4 devices are being benchmarked for seizure detection against the gold standard of Video-EEG. Synchronization between the Android Device and Video-EEGs uses a local timeserver for synchronization.



The goal of this wifi is to set up a **private network** for a pilot study and provide access to a restricted number of web sites on the public **Internet**.

The hardware components are described as follows:
* your Operating System is **Ubuntu Server 16.04**. You can check it running on the command-line:
```shell
$ lsb_release -a
No LSB modules are available.
Distributor ID: Ubuntu
Description:    Ubuntu 16.04.1 LTS
Release:    16.04
Codename:   xenial
```
* your machine has 3 network interfaces named **enp2s0**, **enp5s0** and **wlp5s1**, which are respectively two ethernet NICs and a wifi NIC. To check your interfaces name run on the command-line:
```shell
$ netstat -i
Iface   MTU Met   RX-OK RX-ERR RX-DRP RX-OVR    TX-OK TX-ERR TX-DRP TX-OVR Flg
enp2s0     1500 0      4622      0      0 0          2947      0      0      0 BMRU
enp5s0     1500 0      4622      0      0 0          2947      0      0      0 BMRU
wlp5s1     1500 0     85841      0      0 0         53685      0      0      0 BMRU
```
> **Note**: The entire wiki can be generalised just substituting your NIC names with ours.

The environment we are taking into account is composed by:
* our Ubuntu server with three NICs:
    * `enp2s0 192.168.1.200`
    * `enp5s0 192.168.1.100`
    * `wlp5s1 10.131.135.186` connected to the `public-wifi`
* four Windows machines connected via ethernet with IPs in range `192.168.1.2/31`
* four Android devices connected via wifi (i.e. `private-wifi`) with IPs in range `192.168.1.12/30`
* two networks:
    * `private-network` accessible via either ethernet or wifi (i.e. `private-wifi`)
    * `public-wifi` that provides access to Internet

![](https://raw.githubusercontent.com/wiki/RADAR-CNS/RADAR-Docker/images/env.png)

We want to allow Windows machines and Android devices to reach our Ubuntu server using the `private-network` and Android devices to contact another server available on the public Internet via `public-wifi`.

The idea is to expose our platform on the network `private-network` (i.e. `192.168.1.0/24`) and set as gateway the `public-wifi` for accessing Internet. To do that we need:
* the **RADAR-Platform** listening on `192.168.1.200`
* a **HTTP Proxy** listening on `192.168.1.100` to provide access to internet
* a **Firewall** to control the inbound and outbound traffic

As Proxy we have selected an open source project called [Tinyproxy](https://tinyproxy.github.io) and as Firewall another open source project named [UFW](https://github.com/jbq/ufw).

First, specify static IPs in `/etc/network/interfaces` and to add credential for the `public-wifi`:
```shell
auto wlp5s1
    iface wlp5s1 inet dhcp
    metric 100
    wpa-conf /etc/wpa_supplicant/wpa_supplicant.conf

auto enp2s0
    iface enp2s0 inet static
    metric 300
    address 192.168.1.200
    netmask 255.255.255.0
    network 192.168.1.0
    gateway 192.168.1.1

auto enp5s0
    iface enp5s0 inet static
    metric 200
    address 192.168.1.100
    netmask 255.255.255.0
    network 192.168.1.0
    gateway 192.168.1.1
```

Create the wpa specification in `/etc/wpa_supplicant/wpa_supplicant.conf`
```shell
ctrl_interface=/var/run/wpa_supplicant
network={
   scan_ssid=1
   ssid="eduroam"
   key_mgmt=WPA-EAP
   eap=PEAP
   identity="YOUR-USERNAME"
   password="YOUR-PASSWORD"
   ca_cert="/etc/ssl/certs/AddTrust_External_Root.pem"
   phase1="peaplabel=0"
   phase2="auth=MSCHAPV2"
}
```

Restart the network service
```shell
$ sudo service networking restar
```

Run by conmand-line `route -n` to check the new routing table listing all NICs with the new `Metric`s
```shell
Kernel IP routing table
Destination     Gateway         Genmask         Flags Metric Ref    Use Iface
0.0.0.0         10.41.128.1     0.0.0.0         UG    100    0        0 wlp5s1
0.0.0.0         192.168.1.1     0.0.0.0         UG    200    0        0 enp5s0
0.0.0.0         192.168.1.1     0.0.0.0         UG    300    0        0 enp2s0
10.41.128.0     0.0.0.0         255.255.128.0   U     0      0        0 wlp5s1
192.168.1.0     0.0.0.0         255.255.255.0   U     0      0        0 enp2s0
192.168.1.0     0.0.0.0         255.255.255.0   U     0      0        0 enp5s0
```

Then, update your system's package list from the command-line:
```shell
$ sudo apt-get update
```

To install **Tinyproxy** run on the command-line:
```shell
$ sudo apt-get install tinyproxy
```
Once the installation is complete, open the `Tinyproxy` configuration file with your editor of choice
```shell
$ sudo vim /etc/tinyproxy.conf
```
By default `Tinyproxy` will only accept connections from 127.0.0.1. To allow the Android device to access it, we need to modify the authorisation controls section adding the Android IP address to the allow list:
```shell
Allow 127.0.0.1
Allow 192.168.1.0/24
```
By default, `Tinyproxy` listens on port `8888`, but it can be changed to whatever you like.
> **Note**: If you want to run your `Tinyproxy` server on a port lower than 1024 you will need to start `Tinyproxy` using root.

Save the configuration and restart the service.
```shell
$ sudo /etc/init.d/tinyproxy restart
```
To start Tinyproxy on boot
```shell
$ sudo systemctl enable tinyproxy
```
Now, we can connect the Android devices on the `private-wifi` setting as proxy
```
host: 192.168.1.100
port: 8888
``` 
and specifying to bypass the proxy for `192.168.1.200`.
> **Note**: Bypassing `Tinyproxy` to access the RADAR Platform allows us to achieve better performance, data sources can reach the server with less network hopes.

We need to limit the number of address that can be reached via Tinyproxy.
The next step is configuring **ufw** since it is pre-installed in Ubuntu. We want to allow:
* all traffic in both direction on the `private-network`
* allow access to a specific public IP on HTTPS
* allow access to a specific range of public IPs on HTTPS
* allow traffic for the Network Time Protocol
* allow access to public DNSs
* allow traffic for git

By default, `ufw` denies all traffic in both directions.

1. enable `ufw`
    ```shell
    sudo ufw enable
    ```

2. allow all traffic on the `private-network`
    ```shell
    sudo ufw allow from 192.168.1.0/24
    sudo ufw allow to 192.168.1.0/24
    ```

3. set default behaviour
    ```shell
    sudo ufw default deny incoming
    sudo ufw default deny outgoing
    ```

4. allow all traffic on port `8888`, `8081` and `8082` within the `private-network`
    ```shell
    sudo ufw allow out on enp5s0 to any port 8888
    sudo ufw allow in on enp5s0 to any port 8888
    sudo ufw allow out on enp2s0 to any port 8082
    sudo ufw allow in on enp2s0 to any port 8082
    sudo ufw allow out on enp2s0 to any port 8081
    sudo ufw allow in on enp2s0 to any port 8081
    sudo ufw allow out on enp2s0 to any port 8888
    sudo ufw allow in on enp2s0 to any port 8888
    ```
5. provide HTTPS access to a specific public IP address on NIC `wlp5s1`
    ```shell
    sudo ufw allow out on wlp5s1 to 184.169.135.131 port 443
    ```
    > **Note**: If you want to allow access to a public IP but you know the URL you can use the command `dig` to find the public IP. For example
    ```shell
    $ dig data.empatica.com
        ; <<>> DiG 9.10.3-P4-Ubuntu <<>> data.empatica.com
        ;; global options: +cmd
        ;; Got answer:
        ;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 17860
        ;; flags: qr rd ra; QUERY: 1, ANSWER: 1, AUTHORITY: 0, ADDITIONAL: 1
        ;; OPT PSEUDOSECTION:
        ; EDNS: version: 0, flags:; udp: 4096
        ;; QUESTION SECTION:
        ;data.empatica.com.     IN  A  
        ;; ANSWER SECTION:
        data.empatica.com.  300 IN  A   184.169.135.131
        ;; Query time: 7 msec
        ;; SERVER: 127.0.1.1#53(127.0.1.1)
        ;; WHEN: Thu Feb 23 19:11:45 GMT 2017
        ;; MSG SIZE  rcvd: 62
    ```
    > **Note**: This configuration is valid as long as the public server that you want to access does not change IP address. In case it changes, run again `dig` and update the firewall rule.

    Repeat this step also for `www.empatica.com`

6. allow the Network Time Protocol
    ```shell
    sudo ufw allow in on wlp5s1 to any port 123
    sudo ufw allow out on wlp5s1 to any port 123
    ```

7. allow DHCP
    ```shell
    sudo ufw allow out on wlp5s1 to any port 67 proto udp
    sudo ufw allow out on wlp5s1 to any port 68 proto udp
    ```

8. provide access to the public DNS servers
    ```shell
    sudo ufw allow in on wlp5s1 to any port 53
    sudo ufw allow out on wlp5s1 to any port 53
    ```

9. allow SMTP traffic for RADAR-CNS monitors
    ```shell
    sudo ufw allow in on wlp5s1 to any port 25
    sudo ufw allow out on wlp5s1 to any port 25
    ```

10. provide access to `git` and Github.com on HTTPS via NIC `wlp5s1 `
    ```shell
    sudo ufw allow git
    sudo ufw allow out on wlp5s1 to 192.30.252.0/22 port 443
    sudo ufw allow in on wlp5s1 from 192.30.252.0/22 port 443
    ```
    > **Note**: The Github's IP address range has been extracted form [here](https://help.github.com/articles/github-s-ip-addresses/).
These IPs may change (or be added to) in the future, but in any case following the previous link you can find the up-to-date information.

By default, `ufw` is not automatically enabled. To start it upon boot, modify the configuration file `/etc/ufw/ufw.conf`
```shell
ENABLED=yes
```
Reboot the server.
To check that everything is working as expected, run on the command-line:
```shell
curl -H 'Cache-Control: no-cache' -x 192.168.1.100:8888 https://data.empatica.com  \ 
     --connect-timeout 8 --max-time 20
curl -H 'Cache-Control: no-cache' -x 192.168.1.100:8888 https://184.169.135.131  \ 
     --connect-timeout 8 --max-time 20
curl -H 'Cache-Control: no-cache' -x 192.168.1.100:8888 https://www.google.com \
     --connect-timeout 8 --max-time 20
```
While the first two commands should be allow, the third will return an error saying that the address cannot be reached.
Install the `RADAR-CNS Platform` following this [link](https://github.com/RADAR-CNS/RADAR-Docker/tree/backend-integration) and check that the `REST-PROXY` can be contacted:
```shell
curl -H 'Cache-Control: no-cache' -x 192.168.1.100:8888 http://192.168.1.100:8082/topics \
     --connect-timeout 8 --max-time 20
```
This should show you allow available Kafka topics.

***

### Useful commands
* to restart `Tinyproxy` run `sudo /etc/init.d/tinyproxy restart`
* to check the `Tinyproxy` status run `sudo service tinyproxy status`
* to check the `ufw` log run `grep UFW /var/log/syslog`
* to check the `Tinyproxy` log run `sudo tail -f /var/log/tinyproxy/tinyproxy.log`
* to check the `sudo ufw status`
* to remove a firewall rule, run `sudo ufw status numbered` and then `sudo ufw delete #`. Anytime, you remove a rule the list numbers may change. To remove multiple rules, run first the status command and the remove.

### Android Network
`Tinyproxy`'s log reports connections to `connectivitycheck.gstatic.com/generate_204`. This URL is used by `Android`,  since `Android Marshmallow 6.0.0_r1`, to check whether the device is connected to the public internet. Since `ufw` is denying all traffic by default, this Google service cannot be accessed and the device will notify that it is connected to a network without internet access.

### Improvements
If the router has the functionality to set a `whitelist` of `MAC` addresses allowed to join the network, we strongly recommend to enable it jointly with the usual password credentials. Add all UDOOS and server `MAC` addresses, and then add the `MAC` addresses of all staff members NICs that are allow to access the environment.