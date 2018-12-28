# Skypool proxy tutorial

###  Step 1: ssh to your proxy server
you should record your public IP (e.g. 115.159.114.16 in this example)
![](Proxy-tutorial/1.jpg)

###  Step 2: download the proxy in your server
use command: `wget https://github.com/skypool-org/skypool-nimiq-miner/releases/download/v1.3.3/skypool-nimiq-proxy-v0.0.1-linux-x64.zip`
![](Proxy-tutorial/2.jpg)

###  Step 3: unzip the proxy & cd to the proxy directory
use command: `unzip skypool-nimiq-proxy-v0.0.1-linux-x64 && cd skypool-nimiq-proxy-v0.0.1-linux-x64`
![](Proxy-tutorial/3.jpg)

###  Step 4: make sure your port is open
use command: `sudo ufw allow 8080` in Ubuntu

also make sure the server provider config allow your port `8080` open to public

###  Step 5: config proxy
you can config the proxy with `proxy_config.txt`, for example, changing the target Skypool server

###  Step 6: start proxy
use command: `./skypool-node-proxy` to start in foreground or `nohup ./skypool-node-proxy &` to start in background. 

And you can also add parameters with command line: `./skypool-node-proxy --proxyServerPort=<proxyServerPort> --server=<server> [--miningAddress=<miningAddress>]`
![](Proxy-tutorial/4.jpg)

###  Step 7: change your miner config file server to your server ip, or use command line instead to start mining with proxy
use command:  `./skypool-node-client --address=<address> [--name=<name>] [--thread=<thread>] [--server=<server>] [--percent=<percent>] [--cpu=<cpu>]`
![](Proxy-tutorial/5.jpg)
![](Proxy-tutorial/6.jpg)

###  Step 8: now you can check the proxy works
![](Proxy-tutorial/7.jpg)