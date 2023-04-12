# nmap ![sitelogo-nmap-1680x900](https://user-images.githubusercontent.com/95964285/231473653-e27a4152-8f94-4642-8435-5f8a48d54419.png)

### `nmap` is a tools which is used for scanning your computer network organization. This is an open source tools.

1. Install `nmap` on RedHat-base linux:
```
yum install nmap -y
```
2. Simplest scan website:
```
nmap www.google.com
```
3. Scan IP range:
>for example we want to scan range `192.168.27.0/24` : 
```
nmap 192.168.27.0/24
```
4. Scan website on specific port:
>for example we want to scan google on port 80/TCP. the flag of `T` is used for TCP transmission, and the flag of `-p` is used for specified port.
```
nmap -p T:80 www.google.com
```
>if you want to scan specify port-range, you must using the following command:
```
nmap -p T:80-85 www.google.com
```
5. you can using file for scanning multiple IP and website:
>for example we are using `for_scan.txt` file, which have many IP and web site address.
```
nmap -iL for_scan.txt
```
6. we can using `--osscan--guess` flag for guess nmap OS of target:
```
nmap -v --osscan--guess 192.168.27.10
```

### Thank you for read this section :pray:
