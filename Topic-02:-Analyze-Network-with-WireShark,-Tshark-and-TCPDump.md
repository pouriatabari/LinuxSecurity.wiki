- ### In this document we learn, how to capture live traffic of own organization. please be carful that, place of analyzing server. 
- ### if you want using the switch in your organization, please check that port must have monitoring access.
1. for install Wireshark on Redhat base system:
```
yum install -y wireshark
```
2. after install Wireshark packeges, you can see added wireshark group in your system. if you want to execute Wireshark from non-superuser, please adding specific user in Wireshark group.
```
usermod -a -G wireshark  USER_NAME
```
>if you want to add user in multiple group, you can use the following command:
>```
>usermod -a -G GROUP-1,GROUP-2,GROUP-3 USER_NAME
>```
>and if you want to remove user from a group, you can use the following commands:
>```
>gpasswd -d USERNAME GROUP_NAME
>```

3. you can use Wireshark with `wireshark` command in the cmdlet.
4. if you want to add NIC permission to user on Wireshark:
```
sudo setcap cap_net_raw,cap_net_admin+eip /usr/sbin/dumpcap
```
>if you got an error, please replace `/usr/sbin` with `/usr/bin`.
>for more information, please read this [link](https://wiki.wireshark.org/CaptureSetup/CapturePrivileges).
