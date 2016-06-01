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

The Emby server has an internal network and an external network. The internal network is to GET files, and then SEND them over the external network.

Emby MUST have the external network set as the FIRST perfered network, so that it REPORTS its ip correctly to clients

but when i do this, file shareing no work. i suspect becuase windows is paying attention to the network perfered order, and failing to fail over, which is frustrating because filesharing is not even installed on the first network.

i moved networks to private still no work

removed discovery mapper from frist nic, not related to fielshinrg

uninstalling and reinstalling client had no effect, oddly shwoing other workgroupd pc

we know emby carea about perfered order, but does it care about priority nuimbers? no. does fuile sharing?

Here is my obersations

workgroup is problem? mublepe domains? switch to domain?

it randomly works after not working after ten minutes, then after a period of time and poor performence it goes back to not working

it doesnt not survive a restart

disable/look for netowrk/ renebale works SOMETIMES

poor performence after opening server manager

alloq network discovery in firewall?

it was alreadty allow

i got it working after chaning nothing. now i will restart.

servermanager makes computer hang and boot rdp

reset and didnt work when came back onoline

almost any activy\ty boots rdp

i reset the vm and disabled/re enabled the network1 and it works (even after log out and log in). lets test a reboot.

when te file sharing works, it get booted from rdp due to system hanging from almost any aacticy, ths time chrome

double check the power plan serttings

this time it worked on first boot, waiting 20 mints before first login

but again, opening almost anything, this time chrome and start, booted me from rdp

changed the power palnon the host now everyting works. leaving for work, shold work wheni get home. nope, it was set as networks2 as perfered order, so mb it never worked, nope yes it does work even afte a reboot with networks in corect order, or any order really,.

when i got home from work, it was working, one hour later it didnt work, with no change.

imina try windows update

and after that doesnt work im gonna try setting protiry conflicting with perferbimnding oprder

why is there 1.7 gb of udates ona 2 day old iso from technet

learn the differen ce be3twwen filesharing and advanced filesharing

windows update hangs at 0.0, is because of license reset? prolly not
ot went and updated took 2 hours or something
after update no work
then 1 more update did work
lets see how it fails this time

ampther option is to have faith in networlk locations and set them differently

oh shit 2016 works out of the box

did not survivie the reboot (i added some cores too)

i should mention i see other workgroup computers even when the windows network comnnection is disabled, as in netowrk2

i never ran sysprep cuse i didnt have tools installed?

still nto working so i am gonna leave it be and focus on win2016 its pretty bare minimum now, im installing tools and making a snapshot

seems like i do need to run sysprep first then clone, and vbox tools donest help here.


with windows server 2016 emby needs to run as admin, not as local service.

also the problem of reporting the wrong adress is ffixed if it keeps the one adress it sees at first login?