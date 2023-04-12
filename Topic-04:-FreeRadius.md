# FreeRadius ![logo (1)](https://user-images.githubusercontent.com/95964285/231487164-267bd9a2-d357-4d99-bb2a-fe5f6a36db04.png)

## in this page, you can learn about FreeRadius. if you want to learn more about FreeRadius please following this [link](https://freeradius.org/documentation/).

1. Install FreeRadius:
```
yum install freeradius
```
2. Validation:
```
freeradius -v
```
3. path to configuration file is : `/etc/freeradius`
4. `logdir` parameter and `raddbdir` is important for configuration.
5. debug configuration file with the following command:
```
freeradius -X
```
6. run default test for validation:
```
radtest USERNAME PASSWORD IP:PORT NASPORT SECRET
```

## Thank you for reading this section :pray:

