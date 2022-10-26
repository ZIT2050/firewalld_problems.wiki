
The problem is with loading big/large amount of data into ipsets and/or reloading FirewallD. If numer of IPs is 10,50 or 150 thousands its generates OOM  
_Month 25 19:42:49 server kernel: tuned invoked oom-killer: gfp_mask=0x6200ca(GFP_HIGHUSER_MOVABLE), order=0, oom_score_adj=0_

`BigIpset`
  `type: hash:ip`
  `options: maxelem=200000`


### Centos 7.9.2009 / kernel=3.10.0-1160.76.1.el7.x86_64
`rpm -qa | egrep "nft|firewall|iptab"`
* firewalld-filesystem-0.6.3-13.el7_9.noarch
* iptables-1.4.21-35.el7.x86_64
* python-firewall-0.6.3-13.el7_9.noarch
* firewalld-0.6.3-13.el7_9.noarch

// Only iptables available in this OS version  
// Works fine and fast <1s

### Rocky Linux  8.6 / kernel=4.18.0-372.26.1.el8_6.x86_64
`rpm -qa | egrep "nft|firewall|iptab"`
* libnftnl-1.1.5-5.el8.x86_64
* nftables-0.9.3-25.el8.x86_64
* iptables-1.8.4-22.el8.x86_64
* iptables-libs-1.8.4-22.el8.x86_64
* iptables-ebtables-1.8.4-22.el8.x86_64
* python3-nftables-0.9.3-25.el8.x86_64
* python3-firewall-0.9.3-13.el8.noarch
* firewalld-filesystem-0.9.3-13.el8.noarch
* firewalld-0.9.3-13.el8.noarch

// With nftables generates OOM  
// Change backend to iptables HELPS, working good but sometimes problem with reload


### Rocky Linux 9.0 / kernel=5.14.0-70.26.1.el9_0.x86_64
`rpm -qa | egrep "nft|firewall|iptab"`
* libnftnl-1.1.9-4.el9.x86_64
* nftables-0.9.8-12.el9.x86_64
* iptables-libs-1.8.7-28.el9.x86_64
* iptables-nft-1.8.7-28.el9.x86_64
* python3-nftables-0.9.8-12.el9.x86_64
* python3-firewall-1.0.0-4.el9.noarch
* firewalld-filesystem-1.0.0-4.el9.noarch
* firewalld-1.0.0-4.el9.noarch

// With nftables generates OOM  
// Change backend to iptables DON'T HELP, loading into ipsets with hours/days and 100% cpu utilization

https://github.com/firewalld/firewalld/issues/738  
https://almalinux.discourse.group/t/firewalld-using-too-much-memory-alma-8-4/276  
https://bugzilla.redhat.com/show_bug.cgi?id=1908127  
https://access.redhat.com/errata/RHBA-2022:2004  



***

# New problem found in Rocky Linux 8.6 and 9.0
_Error: INVALID_ENTRY: Entry '2.16.0.0/13' overlaps entry '2.16.172.0/24'_  
current behavior = error and exit ==> ipset is EMPTY!  
old behavior = skip and load ==> ipset is not empty

This is when you genarating ipset using many sources ie. blacklist or whitelists from internet. With current behavior your firewall is useless. For example you are loading hackers IP into ipset for using in rules/zones and you have ipset empty, so none IP is blocked.
