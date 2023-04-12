# NDPMon ![logo](https://user-images.githubusercontent.com/95964285/231474043-96e4c191-34fc-469b-91c6-b35b52ecd3f9.png)

### In this page, you can learn about ndpmon as network monbitoring tools. for more information about NDPMon, follow this [link](https://www.onworks.net/software/app-ndpmon).
1. Install :
```
yum install ndpmon
```
2. for initializing from configuration file:
```
ndpmon
```
>configuration file, exists on the "/etc/ndpmon/config_ndpmon.xml" path. you can changes this for customize for yourself.
3. for learning changes in network:
```
ndpmon -vL
```
4. cat the `neighbor_list.xml` in the `/var/lib/ndpmon/` path to see all neighbor device which use the ndp protocol.
5. NDPMon by default, write the output into the `syslog` file in the `/var/log/` path by `NDPMon` tag:
```
tail -f /var/log/syslog | grep NDPMon
```


### Thanks for reading this section :pray:
 