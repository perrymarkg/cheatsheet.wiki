## Disable Selinux

Edit config `vi /etc/selinux/config`

<pre>
# This file controls the state of SELinux on the system.
# SELINUX= can take one of these three values:
#     enforcing - SELinux security policy is enforced.
#     permissive - SELinux prints warnings instead of enforcing.
#     disabled - No SELinux policy is loaded.
<b>SELINUX=enforcing</b>
# SELINUXTYPE= can take one of these two values:
#     targeted - Targeted processes are protected,
#     mls - Multi Level Security protection.
SELINUXTYPE=targeted
</pre>

Change to 
<pre>
<b>SELINUX=disabled</b>
</pre>
and restart

## Enable Network

Open `/etc/sysconfig/network-scripts/ifcfg-eth0` and change `ONBOOT` to yes

<pre>
ONBOOT=yes
</pre>

# INSTALL APACHE

1. `sudo yum install httpd mod_ssl` 
2.  After installing apache we need to make it start automatically. To do this run `sudo /usr/sbin/apachectl start`
