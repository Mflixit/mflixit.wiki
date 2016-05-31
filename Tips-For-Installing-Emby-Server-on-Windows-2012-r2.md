Tips For Installing Emby Server on Windows 2012 r2
Emby on Windows in Virtualbox on Windows

windows server 2012 is locked down by default, more so than windows 7.

IE add excpetions as they popup

Enable and Autostart the following 4 services (by searching for "services")

DNS Client
Fucntion smthg smthg
spss and discovery
upnp device host


In advanced file and printer sharing, under current network, "radio button turn on file and printer sharing", 
AFTER editing the local security policy?
Check firewall for filesharing?
Change setting to allow user to change network location? or was that necessary?


Allow rule through firewall?
Change NIC prioity?
Change preferred network order with the ALT key

Disable file sharing on external nic and disable WHAT? on internal

disable-reenable to access a network share you can see but not access

cmd as admin slmgr.vbs /rearm

they windows iso dont activate in a vm if u use it on the host

oh yea you gotta run services as a user, not as the local system cuse thye aint got acess to protected file shares


problem with netowkr order ios that emby requires it cuse it takes the ip from first lan everytime. the real problem is that windows fileshare is looking at network one, and FOR SOME REASON ISNT FAILING OVER TO network 2

disable mukltichannel smb?
tried on the client no work


hmm maybe network location is important, as its public on the vm and private on the host