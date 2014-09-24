As of Sep 2014, tethering app doesn't support http proxy. Thus, iPad can't hook up.

Personally, I don't travel that much. I use tethering less than ten time a year while waiting in airport. I don't trust public wifi especially in airport. Recently I found an alternative way to provide http proxy for istuff. 

Here is how-to:

Requirement:
* portable router (Hootoo router)
* iPhone
* Mac

Configuration:
* Compile delegate in your PC/Mac from my repo https://github.com/rickyzhang82/delegate . I can confirm that it works in Mavericks.
* Run ./delegated  -P8080 SERVER=http SOCKS=192.168.1.3:3128 . This command run a http proxy in port 8080 and delegate the connection to socks5 server.
* In iPad, connect to portable router. Setup http proxy with your Mac IP and port 8080. It works flawless with safari and zite.