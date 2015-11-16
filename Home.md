# **Welcome to the SyMPHOnY wiki!**

![github_2](https://cloud.githubusercontent.com/assets/7251912/9358425/45b7b8ae-468c-11e5-9e7f-5939ff43197e.png)

SyMPHOnY (Smart Multi-Purpose Home Gateway) stands for the project realized by [Brno University of Technology](http://www.vutbr.cz/en/), Brno, Czech Republic and [Telekom Austria Group](http://www.telekomaustria.com/en/home), Vienna, Austria. 

***

### Wiki Structure:

* [**Home**](https://github.com/SyMPHOnY-/Smart-Home-Gateway/wiki)
* [Installation Guide](https://github.com/SyMPHOnY-/Smart-Home-Gateway/wiki/01-Installation-Guide)
* [Gateway Gallery](https://github.com/SyMPHOnY-/Smart-Home-Gateway/wiki/02-Gateway-Gallery)
* [Our Achievements](https://github.com/SyMPHOnY-/Smart-Home-Gateway/wiki/Our-achievements)

***

## Motivation
The main goal of SyMPHOnY (Smart Multi-Purpose Home Gateway) project is to create a demonstrator of smart home gateway which should merge the detection and forwarding of alarm systems’ events, local smart metering with other smart home services, sensors and actuators.

![github_6](https://cloud.githubusercontent.com/assets/7251912/9362203/8b656280-469f-11e5-8710-f82a1f541777.png)

Proposed solution is able to run on any OpenWRT router based on ARM architecture or on any Linux based device. As the primary communication platform wireless and wired technologies like Wireless M-Bus, IEEE 802.11, Zigbee, Bluetooth, Ethernet, IMS, 3G/4G broadband, etc. are utilized.

![github_3](https://cloud.githubusercontent.com/assets/7251912/9360499/d1e36e18-4696-11e5-99fd-db261ab0d958.png)

## General Structure
You can image SyMPHOnY as a set of [OSGi](http://www.osgi.org/Main/HomePage) (Open Services Gateway initiative) bundles. Each bundle adds specific functionality/feature into the system. Individual bundles (functional packages) can be added/removed without restarting the **Core bundle** (root process) which enables possibility for changing configuration remotely. 

![github_4](https://cloud.githubusercontent.com/assets/7251912/9360845/e84e184a-4698-11e5-842e-d16af5dd9cc5.png)

## Technical Description
As a development platform for SyMPHOnY, Open Source OSGi SDK and run-time container [Knopflerfish](http://www.knopflerfish.org/) is used. The first version of the SyMPHOnY consists from:

* **CORE bundle:** The heart of the SyMPHOnY project. Core bundle allows running external applications (MiniDLNA Server, the Virtual OS (chroot environmnet), VPN server and NTP Client) and other bundles created within the project on the gateway (IP router). Core bundle contains logic that ensures the operation of the entire project with the use of the methods and events of other bundles.

`Bundle Manifest`
``` haxe
Manifest-Version: 1.0
Bundle-Version: 0.9.5
Bundle-Name: Core
Bundle-Activator: Core.Activator
Bundle-ManifestVersion: 2
Bundle-SymbolicName: Core
Import-Package: org.osgi.framework, org.osgi.service.event, org.knopflerfish.service.log, cz.vutbr.wislab.symphony.sqlite, cz.vutbr.wislab.symphony.sip.util, cz.vutbr.wislab.symphony.upnp.util, org.json.simple,  cz.vutbr.wislab.symphony.TVScreenGenerator.util, cz.vutbr.wislab.symphony.dlna.util
```

* **SQLite bundle:** Allows store obtained data to database which is located at local storage. As a database system is used SQLite (designed for embedded devices with low performance and small storage capacity). SQLite use only one file to store all data and do not need any special services to working. For proper functionality SQLite bundle requires SQLite JDBC Driver. 

`Bundle Manifest`
``` haxe
Manifest-Version: 1.0
Bundle-Version: 0.9.0
Bundle-Name: SQLite
Bundle-ManifestVersion: 2
Bundle-Description: SQLite Database for Symphony
Bundle-SymbolicName: SQLite
Import-Package: org.osgi.framework, org.sqlite
Bundle-Activator: cz.vutbr.wislab.symphony.sqlite.util.Activator
Export-Package: cz.vutbr.wislab.symphony.sqlite
```

* **WM-BUS bundle:** Communication with sensors/actuators via [Wireless M-BUS](http://www.st.com/st-web-ui/static/active/cn/resource/technical/document/user_manual/DM00115100.pdf) communication protocol. WM-BUS represents emerging M2M (Machine-To-Machine) communication standard which has been recently proposed by the OMS (Open Metering System) for metering scenarios. In comparison with ZigBee, the wireless M-BUS transceivers require low energy due to a low overhead protocol, optimized communication modes and long range sub-GHz transmission bands Bundle consists from two parts receiving data from sensors/storing data.

`Bundle Manifest`
``` haxe
Manifest-Version: 1.0
Bundle-Version: 1.0.0
Bundle-Name: WMBusBundle
Bundle-ManifestVersion: 2
Bundle-Activator: WMBusBundle.Activator
Import-Package: org.osgi.framework, javax.crypto.spec, javax.crypto, org.osgi.service.event
Bundle-SymbolicName: WMBusBundle
```

* **SIP bundle:** Via the SIP (Session Initiation Protocol) bundle, the data is sent to the remote server. We use the JAIN SIP and based on this stack, the bundle is capable to send SIP Register and SIP Message request. On the receiving side, the SIP response 200OK, 401 Unauthorized and 407 Proxy Authentication are implemented. Because of possibility to use the SIP Bundle behind NAT, the registration process is repeated every 20 seconds.

`Bundle Manifest`
``` haxe
Manifest-Version: 1.0
Export-Package: cz.vutbr.wislab.symphony.sip.util
Bundle-ClassPath: ., lib/log4j-1.2.8.jar, lib/jain-sip-sdp-1.2.2356.jar, lib/event_all-4.0.1.jar, lib/event_api-4.0.1.jar
Bundle-Version: 0.9.6
Bundle-Name: SipClient
Bundle-ManifestVersion: 2
Bundle-Activator: cz.vutbr.wislab.symphony.sip.util.Activator
Import-Package: org.osgi.framework, javax.net.ssl, org.osgi.service.event
Bundle-SymbolicName: SipClientv1

```

Transmitted data in the SIP message body is sent in JSON (JavaScript Object Notation) format. Example of JSON structure for measured electricity data:

``` haxe

{
    "system": {
        "type": "SH-GW",
        "location": {
            "info": "Main building, 5th floor",
            "format": "DD",
            "latitude": "47.29716073357847",
            "longitude": "16.217365264892578"
        },
        "data": [
            {
                "name": "Current Time",
                "value": "2015-10-15T15:32:56+01:00"
            },
            {
                "name": "Status",
                "value": "ZigBee interface not working"
            }
        ]
    },
    "device": {
        "type": "Smart Meter",
        "objectCodeVersion": "ObisV2.9",
        "id": [
            {
                "name": "Serial Number",
                "value": "013146520004-1",
                "objectCode": "0-0:96.1.0"
            },
            {
                "name": "Device address",
                "value": "24400107",
                "objectCode": "0-0:96.1.1"
            },
            {
                "name": "Metering Point ID",
                "value": "TAG000000000000000000000000000001",
                "objectCode": "0-0:96.1.10"
            }
        ],
        "timestamp": "2015-10-15T15:32:56+01:00",
        "data": [
            {
                "name": "Meter reading total (A+)",
                "value": "1246.5",
                "units": "kWh",
                "info": "Below 24h average",
                "objectCode": "1-0: 1.8.0"
            },
            {
                "name": "Load profile 15' total (A+)",
                "value": "1.2",
                "units": "kWh",
                "objectCode": "1-0: 1.29.0"
            },
            {
                "name": "Positive active instantaneous power (P+)",
                "value": "2.8",
                "units": "kW",
                "objectCode": "1-0: 1.7.0"
            },
            {
                "name": "Meter reading total (A-)",
                "value": "246.5",
                "units": "kWh",
                "objectCode": "1-0: 2.8.0"
            },
            {
                "name": "Load profile 15' total (A-)",
                "value": "0.8",
                "units": "kWh",
                "objectCode": "1-0: 2.29.0"
            },
            {
                "name": "Negative active instantaneous power (P-)",
                "value": "1.6",
                "units": "kW",
                "objectCode": "1-0: 2.7.0"
            }
        ]
    }
}
```

We have also implemented the secondary data structure using the [Protocol Buffers](http://bit.ly/1mISy49):

```
syntax = "proto2";
package vutbr;
option java_package = "cz.feec.vutbr";
option java_outer_classname = "DataStructure";

message FullJSONPacket 
	{
		optional System system = 1;
		required Device device = 2;
	}

message System 
	{
		optional string type = 1;
		optional Location location = 2;
		optional SystemData data = 3;
	}

message Device 
	{
		required string type = 1;
		optional string objectCodeVersion = 2;
		repeated Id id = 3;
		required string timestamp = 4;
		repeated DeviceData data = 5;
	}

message Location 
	{
		required string info = 1;
		required string format = 2;
		required string latitude = 3;
		required string longitude = 4;
	}

message SystemData 
	{
		required string name = 1;
		required string value = 2;
		optional string info = 3;
		enum Method 
			{
				null = 0;
				ok = 1;
				notAllowed = 2;
				error = 3;
				unknown = 4;
	}
		optional Method method = 4;
	}

message Id 
	{
		required string name = 1;
		required string value = 2;
		optional string objectCode = 3;
	}

message DeviceData
	{
		required string name = 1;
		required string value = 2;
		required string units = 3;
		optional string objectCode = 4;
		optional string info = 5;
		enum Method 
			{
				null = 0;
				get = 1;
				set = 2;
				response = 3;
			}
		optional Method method = 6;
		enum ResponseResult 
			{
				null = 0;
				ok = 1;
				notAllowed = 2;
				error = 3;
				unknown = 4;
			}
		optional ResponseResult responseResult = 7;
	}
```
 
* **UPnP bundle:** The UPnP Discovery Bundle allows to discover and search for UPnP compatible devices within the network. The core of the bundle consists of the Cling UPnP Java library (v2.0.1), an UPnP compatible Java stack. The bundle offers methods for searching the network, reporting device events and browsing the bundle registry.

`Bundle Manifest`
``` haxe
Manifest-Version: 1.0
Export-Package: cz.vutbr.wislab.symphony.upnp.util
Bundle-ClassPath: ., refLib/cling-core-2.0.1.jar, refLib/event_all-4.0.1.jar, refLib/event_api-4.0.1.jar, refLib/http-2.2.1.jar, refLib/javax.servlet-api-3.1.0.jar, refLib/javax.xml-1.3.4.jar, refLib/org-apache-commons-logging.jar, refLib/org.apache.httpcomponents.httpclient_4.4.jar, refLib/org.apache.httpcomponents.httpcore_4.4.1.jar, 
refLib/seamless-http-1.1.0.jar, refLib/seamless-util-1.1.0.jar, refLib/seamless-xml-1.1.0.jar, refLib/xercesImpl-2.8.0.jar
Bundle-Version: 0.9.0
Bundle-Name: UpnpDiscoveryBundle
Bundle-ManifestVersion: 2
Bundle-Activator: cz.vutbr.wislab.symphony.upnp.util.Activator
Bundle-SymbolicName: UpnpDiscoveryBundle
Import-Package: org.osgi.framework, org.xml.sax, org.w3c.dom, javax.net.ssl, org.osgi.service.event

```
* **ImageGeneration bundle:** In case that the UPnP SmartTV is detected in the network, the ImageGeneration bundle creates the slideshow for user. Bundle enables generating of five full-HD images that carry information about temperature, humidity, water consumption, etc. These images have aspect ratio 16:9 and are suitable for sending to SmartTV with full-HD resolution or less. The bundle implements method for reading, modifying and saving images.

`Bundle Manifest`
``` haxe
Manifest-Version: 1.0
Bundle-Version: 0.9.4
Bundle-Name: TVScreenGenerator
Bundle-ManifestVersion: 2
Bundle-Activator: cz.vutbr.wislab.symphony.TVScreenGenerator.util.Activator
Import-Package: org.osgi.framework, javax.imageio, javax.imageio.stream
Bundle-SymbolicName: TVScreenGenerator
Export-Package: cz.vutbr.wislab.symphony.TVScreenGenerator.util

```
* **DLNA bundle:** The DLNA Push Bundle allows to push a multimedia content such as picture or video to a MediaRenderer type device. Similarly to the UPnP Discovery Bundle, the core of the bundle is the Cling UPnP Java library (v2.0.1). The bundle offers methods for pushing a single picture or for playing a defined slideshow of pictures.

`Bundle Manifest`
``` haxe
Manifest-Version: 1.0
Bundle-ClassPath: ., refLib/cling-core-2.0.1.jar, refLib/http-2.2.1.jar, refLib/javax.servlet-api-3.1.0.jar, refLib/javax.xml-1.3.4.jar, refLib/org-apache-commons-logging.jar, refLib/org.apache.httpcomponents.httpclient_4.4.jar, refLib/org.apache.httpcomponents.httpcore_4.4.1.
 jar, refLib/seamless-http-1.1.0.jar, refLib/seamless-util-1.1.0.jar, refLib/seamless-xml-1.1.0.jar, refLib/xercesImpl-2.8.0.jar
Bundle-Version: 0.9.0
Bundle-Name: DLNAPushBundle
Bundle-ManifestVersion: 2
Import-Package: org.osgi.framework, org.xml.sax, org.w3c.dom, javax.net.ssl
Bundle-SymbolicName: DLNAPushBundle
Bundle-Activator: cz.vutbr.wislab.symphony.dlna.util.Activator
Export-Package: cz.vutbr.wislab.symphony.dlna.util

```
All mentioned bundles are available for [download](https://github.com/SyMPHOnY-/Smart-Home-Gateway) on GitHub together with included documentation. You can download source codes and modify them or you can use (download) prepared bundles in *.jar format.

## Visualization
Received data from sensors can be visualized via the smartphone or desktop / SmartTV. Data transmitted outside the home network is sent using the VPN connection; therefore end-user can get **secure** access to his Gateway from anywhere.

### Smartphone / Web
![github_5](https://cloud.githubusercontent.com/assets/7251912/9362051/b9c24a5e-469e-11e5-83f3-e698589f9db3.png)

### SmartTV (DLNA / UPnP Devices)
![screen_shot_2015-11-15_at_14 55_ 44_](https://cloud.githubusercontent.com/assets/5064969/11187888/8f064f1a-8c88-11e5-8454-8a4d12dac61a.png)