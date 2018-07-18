## On Linux
### prerequisite packages 
sudo apt-get install git python-m2crypto libsodium18
### initial ShadowsocksR configuration file:
`sudo vi /etc/shadowsocks.json`
`{`
`"server":"12.34.56.78",`
`"server_ipv6":"::",`
`"server_port":8388,`
`"local_address":"127.0.0.1",`
`"local_port":1080,`
`"password":"happy2017",`
`"timeout":300,`
`"udp_timeout":60,`
`"method":"aes-128-ctr",`
`"protocol":"auth_aes128_md5",`
`"protocol_param":"",`
`"obfs":"tls1.2_ticket_auth",`
`"obfs_param":"",`
`"fast_open":false,`
`"workers":1`
`}`
### Start the ShadowsocksR client running as a daemon:
cd shadowsocksr/shadowsocks
sudo python local.py -c /etc/shadowsocks.json -d start
### Check that it is running okay:
sudo tail /var/log/shadowsocksr.log