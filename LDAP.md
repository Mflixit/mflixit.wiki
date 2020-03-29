Install openldap on Ubuntu "slapd"

Create ldif.conf add some entries using command line ldapadd

Install JXplorer on windows (replaces phpldapadmin)

### Within a bitnami wordpress stack

Enable ldap in php.ini config

use LDAP/Activedirectory for Intranet Sites wp plugin to test connection to ldap server --OR--

use that plugi in cuse you need it to test to see if a user that you cvreate on the ldap acan log into  wordpress proving that the server is working and connectable and has a user in well formed schema
something like this


"<?php
	
	$ldap_dn = "cn=admin,dc=mflixit,dc=com";
	$ldap_password = "password";
	
	$ldap_con = ldap_connect("192.168.199.194");
	
	ldap_set_option($ldap_con, LDAP_OPT_PROTOCOL_VERSION, 3);
	
	if(ldap_bind($ldap_con, $ldap_dn, $ldap_password)) {

	  echo "Bind successful!";
	  
	} else {
		echo "Invalid user/pass or other errors!";
	}
	
	
?>"

CREATE THE FOLLOWING PHP FILES:

CONNECT TO LDAP SERVER

ADD USER


Once done configure ldap plugin for jellyfin and or emby

here is emby config for user search string
(uid={0})

i think the zero is a wildcard

