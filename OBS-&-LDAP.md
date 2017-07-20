# Installation
## LDAP server
- Install yast ldap module with ``zypper in yast2-ldap``
- Open Yast and enable ``Network Services`` -> ``Authentication Server`` (use ``dc=local``)
- Install phpldapserver with ``zypper in phpldapadmin``
- Enable php5 for apache with ``e2enable php`` and start apache with ``systemctl start apache2``
- Create a user in phpldapadmin ``localhost/phpldapadmin`` (you need to forward port 80 in Vagrant). Your login should be ``cn=Administrator,dc=local``
- Setting password for this user with ``ldappasswd -xD "cn=Administrator,dc=local" -w 123456789 -S "cn=Christian Bruckmayer,ou=people,dc=local"``
- Use ldapsearch for testing e.g. ``ldapsearch -D cn=Administrator,dc=local -w 123456789 -b "OU=people,DC=local" -s sub "uid=cbruckmayer"``

## OBS
- set in options.yml
  - ldap_search_user: "cn=Administrator,dc=local"
  - ldap_search_auth: "123456789"
  - ldap_search_base: OU=people,DC=local
  - ldap_search_attr: uid
  - ldap_ssl: :off (because we're in development)

Restart OBS and try to login

# Gem
We currently use the [ruby-ldap](https://github.com/bearded/ruby-ldap) gem in Version 0.9.19 from June 20, 2016.
The net-ldap is way more used and better supported, maybe switch in the future.

# Bugs and Problems
- The LDAP authentication in OBS in handled in the ``UserLdapStrategy`` module
- Main authentication functionality is in ``UserLdapStrategy.find_with_ldap``
  - Caching the result in memcache with the md5 password hash (without salt)
  - Update of the password gets not populated for 2 minutes (expiration of the cache)

- In ``User#find_with_credentials``, if LDAP mode is on the user is not found on the LDAP server, OBS looks in the local database. Needs clarification if this is expected behavior.
- Update of User attributes is possible in the WebUI, however, gets overwritten with the next login as it does not get announced to the LDAP server
- Update of password is not possible at all as we check with a random password in the local database (however, links are showed in WebUI)
- Managing of Users is not implemented (delete_entry_ldap, add_entry_ldap)

# Tests & Specs
##  New test suite (specs)
- One test for ``UserLdapStrategy.find_with_ldap`` (mocked)

## Old test suite (tests)
- ``test/unit/user_ldap_strategy_test.rb``
  - Only ``UserLdapStrategy.authenticate_with_local tested`` ("private" method and mocked)
  - ``UserLdapStrategy.find_with_ldap completely`` untested
  - Groups is completely untested

