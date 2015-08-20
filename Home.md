# **Welcome to the SyMPHOnY wiki!**

![github_2](https://cloud.githubusercontent.com/assets/7251912/9358425/45b7b8ae-468c-11e5-9e7f-5939ff43197e.png)

SyMPHOnY (Smart Multi-Purpose Home Gateway) stands for the project realized by [Brno University of Technology](http://www.vutbr.cz/en/), Brno, Czech Republic and [Telekom Austria Group](http://www.telekomaustria.com/en/home), Vienna, Austria. 

***

### Wiki structure:

* [**Home**](https://github.com/SyMPHOnY-/Smart-Home-Gateway/wiki)
* [Installation Guide](https://github.com/SyMPHOnY-/Smart-Home-Gateway/wiki/01-Installation-Guide)
* [Gateway Gallery](https://github.com/SyMPHOnY-/Smart-Home-Gateway/wiki/02-Gateway-Gallery)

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
* **WM-BUS bundle:** Communication with sensors/actuators via [Wireless M-BUS](http://www.st.com/st-web-ui/static/active/cn/resource/technical/document/user_manual/DM00115100.pdf) communication protocol. WM-BUS represents emerging M2M (Machine-To-Machine) communication standard which has been recently proposed by the OMS (Open Metering System) for metering scenarios. In comparison with ZigBee, the wireless M-BUS transceivers require low energy due to a low overhead protocol, optimized communication modes and long range sub-GHz transmission bands Bundle consists from two parts receiving data from sensors/storing data.
* **SIP bundle:** Via the SIP (Session Initiation Protocol) bundle, the data is send to the remote server. We use the JAIN SIP and based on this stack, the bundle is capable to send SIP Register and SIP Message request. On the receiving side, the SIP response 200OK, 401 Unauthorized and 407 Proxy Authentication are implemented. Because of possibility to use the SIP Bundle behind NAT, the registration process is repeated every 20 seconds.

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
  "System_Current_Time": "2015-07-22T07:02:00+01:00",
  "Device_Type": "Electricity_Consumption",
  "Device_Serial_Number": 12679344,
  "Device_Location": {
    "Latitude": 49.48,
    "Longitude": 17.19,
    "Level": 5
  },
  "Values": [
    {
      "Description": "Tariff1",
      "Units": "kWh",
      "Value": "46.5"
    },
    {
      "Description": "Tariff2",
      "Units": "kWh",
      "Value": "6.5"
    }
  ]
}
```
 
* **UPnP bundle:** UPnP devices in the network connected to the SmartHome Gateway are checked periodically and the list of device capabilities is stored in database.

`Bundle Manifest`
``` haxe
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
* **DLNA bundle:** Once the slideshow is ready, the DLNA bundle sends it to the SmartTV using the DLNA. 
`Bundle Manifest`
``` haxe
```
All mentioned bundles are available for [download](https://github.com/SyMPHOnY-/Smart-Home-Gateway) on GitHub together with included documentation. You can download source codes and modify them or you can use (download) prepared bundles in *.jar format.

## Visualization
Received data from sensors can be visualized via the smartphone or desktop / SmartTV. Data transmitted outside the home network is sent using the VPN connection; therefore end-user can get **secure** access to his Gateway from anywhere.

![github_5](https://cloud.githubusercontent.com/assets/7251912/9362051/b9c24a5e-469e-11e5-83f3-e698589f9db3.png)