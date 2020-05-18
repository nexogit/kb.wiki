# Specific software functions


## nX3 parameters

Once a project for nX3 has been created, it is possible by editing the device node and selecting the sheet *nX3 CPU Parameters* **, view and modify some parameters that allow you to set some controller operations.


![parametri](nX3/img/ParametriNX3.jpg)


### BusSpeed

Sets the speed of the communication bus with the local I/O modules. It is set by default to the maximum value of 8Mhz. It should never be be changed.

### Enable Can1

Enables the operation of the second CAN line (CAN1 in CODESYS). In default conditions the upper two-pin connector identified with 1 and 2 (see [Connections](https://github.com/nexogit/kb/wiki/Hardware_ENG#connections)) is not used, putting this parameter TRUE the connector is connected to the second CAN line (CAN1 in CODESYS).

### Enable RS485 line

Enables the operation of the RS485 line. In default conditions the upper two-pin connector identified with 1 and 2 (see [Connections](https://github.com/nexogit/kb/wiki/Hardware_ENG#connections)) is not used, putting TRUE in this parameter the connector is connected to the RS485. This setting has no effect if the previous one is enabled.

## Watchdog

The nX3 module has a Watchdog connected to a static relay whose connections are available on the power connector and which allows you to check constantly the proper functioning of hardware and software.

By editing the device node and selecting the *nX3 CPU I / O Mapping* sheet, it is possible to verify that a ti type BOOL variable with the name Watchdog is automatically mapped. If desired in this sheet it is possible to change the name of the variable.


![watchdog](nX3/img/Watchdog.jpg)


To activate the watchdog, simply add the following line of code in the task that is considered relevant for the execution of your automation.

```python
WATCHDOG := TRUE;
```

If, following a failure or an error in the application software, the line containing the code is no longer executed, the watchdog relay opens.



## Ethernet connections

The nX3 has two Ethernet lines: *eth0* and *eth1*. WiFi connection is also supported by inserting an external USB adapter into the available USB Host port.

LM Tecnologies USB LM816 model is currently supported.

The line  _eth0_ is set by default with these values:

**IP = 192.168.2.100, mask = 255.255.255.0**

The _eth1_ line is set by default with these values:

**IP = 192.168.3.100, mask = 255.255.255.0**

The ethernet lines are both usable both with the CODESYS development environment for programming and debugging applications and as the etherCAT master.
The **eth0** line is the one with the least latency and allows a slightly lower jitter than the *eth1*, therefore it is recommended to use it for the etherCAT connection in particular when developing Motion Control, CNC and robotics applications.

The library *nX3CpuSetup* contains some functions that allow you to configure both Ethernet lines and WiFi.

![CPUsetup](nX3/img/Funzioni.jpg)


### SetEthIPAddress function

The *SetEthIPAddress* function allows you to set the IP address and Subnet Mask for both Ethernet lines.


![setIP](nX3/img/SetEthIPAddress.jpg)


Below is an example of code that allows you to set a fixed IP address and Subnet Mask to the line **eth0**

```python
VAR
Error: nX3.ERROR;
END_VAR
Error := nX3.SetEthIPaddress( 0, 192, 168, 10, 123, 255, 255, 255, 255);
```

Di seguito un esempio di codice che consente di impostare un indirizzo IP fisso e Subnet Mask alla linea *eth1*.

```python
VAR
Error: nX3.ERROR;
END_VAR
Error := nX3.SetEthIPaddress( 1, 192, 168, 20, 123, 255, 255, 255, 255);
```

If you want to set the line with the address assigned via DHCP, you can use this code example.

```python
VAR
Error: nX3.ERROR;
END_VAR
Error := nX3.SetEthIPaddress( 0, 0, 0, 0, 0, 0, 0, 0, 0 );
```

**Caution**
The function takes a few seconds to carry out the configuration, it is advisable to call it from a task with a lower priority than the one used for automation so as not to block the execution of the main program.

### SetWirelessNetwork function

The SetWirelessNetwork function allows you to select the WiFi network you want to connect to, the relative password, the IP address and the Subnet Mask.

![wireless](nX3/img/SetWirelessNetwork.jpg)


```python
VAR
Error: nX3.ERROR;
END_VAR
Error := nX3. SetWirelessNetwork ( 'WIFI_SSID', 'WiFIpassword',192, 168, 10, 123, 255, 255, 255, 255 );
```


If you want to set the line with the address assigned via DHCP, you can use this code example.

```python
VAR
Error: nX3.ERROR;
END_VAR
Error := nX3. SetWirelessNetwork ( 'WIFI_SSID', 'WiFIpassword' ,0, 0, 0, 0, 0, 0, 0, 0 );
```

**Caution**
The function takes a few seconds to carry out the configuration, it is advisable to call it from a task with a lower priority than the one used for automation so as not to block the execution of the main program.



### RemoveWirelessNetwork function

The *RemoveWirelessNetwork* function allows you to detach the device from the previously selected WiFi network.

![RemoveWireles](nX3/img/RemoveWirelessNwtwork.jpg)


```python
Error: nX3.ERROR;
END_VAR
Error := nX3.RemoveWirelessNetwork ( 'WIFI_SSID' );
```

**Caution**
The function takes a few seconds to carry out the configuration, it is advisable to call it from a task with a lower priority than the one used for automation so as not to block the execution of the main program.

## Error codes

The functions return any error codes belonging to the ERROR enumeration contained in the library itself.


![errori](nX3/img/Errori.jpg)


## Remote access

Thanks to the communication framewrok and connection services created by [nabto](https://www.nabto.com), it is possible to create a peer to peer connection with nX3 wherever it is installed. Thanks to the opening of a TCP tunnel it will be possible to connect to nX3 with CODESYS Engineering.

Once you have registered the device to the nabto server and obtained the **DeviceId** and **Key** it will be possible to use the function block below to make the connection. No other configuration is needed.


![nabto](nX3/img/nabto1.png)


The TCP tunnel remains active even if the CODESYS boot application is not present. This allows nX3 to be reached and programmed even in the absence of the CODESYS application.

If you want to disable the connection, you can use this functon block.

![nabto](nX3/img/nabto2.png)


## I/O modules

The nX3 controller has a local bus which allows it to be expanded with the ProCard I/O modules made by UFG. These can be inserted in the project by selecting the nX3 device, activating the context menu (right mouse button). The device insertion window appears where the supported modules are listed under Miscellaneous.


![local I/O](nX3/img/AddDevice.jpg)


Each module, once inserted in the project, has its own editor where the nX3CPU I / O mapping sheet allows you to assign the name to the I / O point managed by the module itself according to the CODESYS standard.

![local I/O](nX3/img/IOMapping.jpg)


## Removable storage devices.

nX3 allows you to insert a micro SD card and USB memory on the front.

Using the standard CODESYS functions for accessing files, it is possible to read and write files contained in these devices.

To access the root directory of the miscro SD card you need to use the path `/media/mmcblk1p1/`.

To access the root directory of the USB memory you need to use the path `/media/sda1/`.

<!--
# Storico revisioni


| data 		| versione 	| descrizione 		| autore 			|
|:-----		|:---------	|:------------		|:-------			|
| 2018/10/4 | 1.0		| Prima versione	| Davide Gallesi	|
-->
