###1. Unable to use tsocks to socksify ssh in Mavericks, when using ad hoc network to connect to iPhone

ssh complaint that ssh server host name can't be resolved. In one word, the problem should blame on Mavericks DNS configuration. 

Although socks5 allows connecting to remote host without resolving to IP address, ssh client in Mac use getaddrinfo to resolve host name to IP address before connecting. tsocks did override getaddrinfo and gethostbyname functions. But the handling depends on configuration parameter tordns_enable in tsocks.conf. If tordns_enable is false, tsocks resolve it by local DNS configuration. If tordns_enable is true, tsocks send DNS resolve command over socks4A protocol.

Since current proxy only supports socks5, tordns_enable should set as false. In Mavericks, DNS configuration under ad hoc network will be treated as scoped DNS (You can confirm it by running scutil --dns in terminal). 

----
Current workaround is to add a file with domain name to /etc/resolver directory.

eg, you want to ssh://foo.com

Add a file named "com" to /etc/resolver:

_**nameserver**  iPhone IP_

When you ping foo.com, it should resolve host name by DNS server on iPhone. Now you can run tsocks ssh foo.com

----
Update on Nov 08,2013
The problem is fixed by patching tsocks. Please use patched version from https://github.com/rickyzhang82/tsocks_dnsdirect.


### 2. Firefox dones't resolve host name

For firefox, you need to go to URL type "about:config", set flag network.proxy.socks_remote_dns is true. It should resolve your DNS problem in firefox. Socks5 protocol allow connects with host name.

----
### 3. Chrome isn't working via tsocks

Chrome may not use POSIX socket C API. Thus, tsocks Chrome in command line did not work. 

However, I confirm that tethering works in Mavericks command line, if you provide proxy settings:
/Applications/Google\ Chrome.app/Contents/MacOS/Google\ Chrome --proxy-server="socks5://192.168.1.3:1080" 

It will uses your socks5 setting, instead of using system wide proxy setting.

----
### 4. http proxy for iPad
~~As of Sep 2014, tethering app doesn't support http proxy. Thus, iPad can't hook up.

Personally, I don't travel that much. I use tethering less than ten time a year while waiting in airport. I don't trust public wifi especially in airport. Recently I found an alternative way to provide http proxy for istuff.

Here is how-to:

Requirement:

* portable router (Hootoo router)
* iPhone
* Mac

Configuration:

* Compile delegate in your PC/Mac from my repo https://github.com/rickyzhang82/delegate . I can confirm that it works in Mavericks.
* Run ./delegated -P8080 SERVER=http SOCKS=192.168.1.3:3128 . This command run a http proxy in port 8080 and delegate the connection to socks5 server.
* In iPad, connect to portable router. Setup http proxy with your Mac IP and port 8080. It works flawless with safari and zite.~~