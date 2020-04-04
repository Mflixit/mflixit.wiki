PRE REQs 
LDAP see in wiki. test that php sccript can add user and then login to emby.


configure for email OR--------------disable email confirmation

disale email via php or plugin or pmp
# Configure wordpress for email

There is prolly a real way, but just use a plugin from zoho

ideas so far

create function to add user

create function to update user
insert user upon password creation

HASH must match for emby and wordpress. they used to, prolly not anymore. 

change wordpress default hash function to sha1?

Does ldap hash passwords automaticly?

Can emby auth aginst plain text passwords?

