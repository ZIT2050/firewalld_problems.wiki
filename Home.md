**Centos 7.9.2009** kernel=3.10.0-1160.76.1.el7.x86_64
rpm -qa | egrep "nft|firewall|iptab"
* firewalld-filesystem-0.6.3-13.el7_9.noarch
* iptables-1.4.21-35.el7.x86_64
* python-firewall-0.6.3-13.el7_9.noarch
* firewalld-0.6.3-13.el7_9.noarch
// Works fine and fast

``
**Rocky Linux  8.6** / kernel=4.18.0-372.26.1.el8_6.x86_64
# rpm -qa | egrep "nft|firewall|iptab"
libnftnl-1.1.5-5.el8.x86_64
nftables-0.9.3-25.el8.x86_64
iptables-1.8.4-22.el8.x86_64
iptables-libs-1.8.4-22.el8.x86_64
iptables-ebtables-1.8.4-22.el8.x86_64
python3-nftables-0.9.3-25.el8.x86_64
python3-firewall-0.9.3-13.el8.noarch
firewalld-filesystem-0.9.3-13.el8.noarch
firewalld-0.9.3-13.el8.noarch
// nftables generates OOM
// Change backend to iptables HELPS, working good
   (but with new Error: INVALID_ENTRY: Entry '2.16.0.0/13' overlaps entry '2.16.172.0/24')

**Rocky Linux 9.0** / kernel=5.14.0-70.26.1.el9_0.x86_64
# rpm -qa | egrep "nft|firewall|iptab"
libnftnl-1.1.9-4.el9.x86_64
nftables-0.9.8-12.el9.x86_64
iptables-libs-1.8.7-28.el9.x86_64
iptables-nft-1.8.7-28.el9.x86_64
python3-nftables-0.9.8-12.el9.x86_64
python3-firewall-1.0.0-4.el9.noarch
firewalld-filesystem-1.0.0-4.el9.noarch
firewalld-1.0.0-4.el9.noarch
// nftables generates OOM
// Change backend to iptables DON'T HELP, loading into ipsets with hours/days
