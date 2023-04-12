- ### In this document we learn, how to capture live traffic of own organization. please be carful that, place of analyzing server. 
- ### if you want using the switch in your organization, please check that port must have monitoring access.

# 🦈WireShark ![wireshark-logo-FE3D32C8FD-seeklogo com](https://user-images.githubusercontent.com/95964285/231471688-3282b86b-fb15-4740-8038-472c8cdbc360.png)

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
5. for install tshark:
```
yum install tshark -y
```

# TCPDUMP ![Tcpdump libpcap svg](https://user-images.githubusercontent.com/95964285/231471586-d0d073da-3837-46da-acc0-33169c5828c8.png)

6. `tcpdump` is an opensource and commandline tools for capturing traffic. for watching list of NIC which want to capture it, please write the following command:
```
tcpdump -D
```
7. and then you see list of NIC with number. you can use number to capture it:
```
tcpdump -i 1
```
8. if you want to set numer of packet to capture that, you can use the `-c` flag:
```
tcpdump -i 1 -c 5
```
9. you can use `-A` flag to print each packet (minus its link level header) in ASCII. Handy for capturing web pages:
```
tcpdump -i 1 -c 5 -A
```
10. you can use `-XX` when parsing and printing, in addition to printing the headers of each packet, print the data of each packet, including its link level header, in hex and ASCII:
```
tcpdump -i 1 -c 5 -XX
```
11. if you want to write captured packet into the file, please use the `-w` flag:
```
tcpdump -i 1 -c 5 -xx -w file1
```
12. if you want to capture TCP packet, you can use `tcp` flag:
```
tcpdump -i 1 -c 5 -xx tcp
```
13. you cant filter packet by destination or source address:
```
tcpdump -i 1 -c 5 tcp dst google.com
```

### `tshark` also same as the wireshark but we can use this to command line. for more detaile, please read [this manual](https://www.wireshark.org/docs/man-pages/tshark.html) 

14. if you want to filter http request packet by `http.request` flag:
```
tshark -Y http.request
```
15. if you want to filter http request and host header, you can use the following command:
```
tshark -Y http.request -T fields -e http.host
```
16. or filter destination IP:
```
tshark -Y http.request -T fields -e http.host -e ip.dst
```
17. or filter user agent by `http.user_agent`:
```
tshark -Y http.request -T fields -e http.host -e http.user_agent
```




### Thanks to read this section :pray:
