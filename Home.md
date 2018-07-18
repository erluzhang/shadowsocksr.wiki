## On Linux
### prerequisite packages 
`sudo apt-get install git python-m2crypto libsodium18`
### initial ShadowsocksR configuration file:
> {
>     "server": "35.229.225.112",
>     "server_ipv6": "::",
>     "server_port": 4399,
>     "local_address": "127.0.0.1",
>     "local_port": 1080,

>     "password": "szxt1111",
>     "method": "rc4-md5",
>     "protocol": "auth_sha1_v4",
>     "protocol_param": "",
>     "obfs": "tls1.2_ticket_auth",
>     "obfs_param": "",
>     "speed_limit_per_con": 0,
>     "speed_limit_per_user": 0,

>     "additional_ports" : {},
>     "additional_ports_only" : false,
>     "timeout": 120,
>     "udp_timeout": 60,
>     "dns_ipv6": false,
>     "connect_verbose_info": 0,
>     "redirect": "",
>     "fast_open": false
> }
### Start the ShadowsocksR client running as a daemon:
cd shadowsocksr/shadowsocks
sudo python local.py -c /etc/shadowsocks.json -d start
### Check that it is running okay:
sudo tail /var/log/shadowsocksr.log