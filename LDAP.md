Install openldap on Ubuntu "slapd"

Create ldif.conf add some entries using command line ldapadd

Install JXplorer on windows (replaces phpldapadmin)

### Within a bitnami wordpress stack

Enable ldap in php.ini config

use LDAP/Activedirectory for Intranet Sites wp plugin to test connection to ldap server --OR--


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