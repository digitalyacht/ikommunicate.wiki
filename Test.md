<div class="WordSection1">

<span lang="EN-US">[1.<span lang="EN-GB" style="font-family:&quot;Calibri&quot;,&quot;sans-serif&quot;;
color:windowtext;font-weight:normal;text-decoration:none">     </span> Introduction<span style="color:windowtext;display:none;text-decoration:none"> </span> <span style="color:windowtext;display:none;text-decoration:none">4</span>](#_Toc444505918)</span>

<span lang="EN-US">[1.1.<span lang="EN-GB" style="font-size:11.0pt;font-family:&quot;Calibri&quot;,&quot;sans-serif&quot;;
color:windowtext;text-decoration:none">   </span> Purpose<span style="color:windowtext;display:none;text-decoration:none">.</span> <span style="color:windowtext;display:none;text-decoration:none">4</span>](#_Toc444505919)</span>

<span lang="EN-US">[1.2.<span lang="EN-GB" style="font-size:11.0pt;font-family:&quot;Calibri&quot;,&quot;sans-serif&quot;;
color:windowtext;text-decoration:none">   </span> Background<span style="color:windowtext;display:none;text-decoration:none">.</span> <span style="color:windowtext;display:none;text-decoration:none">4</span>](#_Toc444505920)</span>

<span lang="EN-US">[1.3.<span lang="EN-GB" style="font-size:11.0pt;font-family:&quot;Calibri&quot;,&quot;sans-serif&quot;;
color:windowtext;text-decoration:none">   </span> Overview of iKommunicate<span style="color:windowtext;display:none;text-decoration:none">.</span> <span style="color:windowtext;display:none;text-decoration:none">4</span>](#_Toc444505921)</span>

<span lang="EN-US">[2.<span lang="EN-GB" style="font-family:&quot;Calibri&quot;,&quot;sans-serif&quot;;color:windowtext;font-weight:normal;
text-decoration:none">     </span> iKommunicate Specification<span style="color:windowtext;display:none;text-decoration:none"> </span> <span style="color:windowtext;display:none;text-decoration:none">5</span>](#_Toc444505922)</span>

<span lang="EN-US">[2.1.<span lang="EN-GB" style="font-size:11.0pt;font-family:&quot;Calibri&quot;,&quot;sans-serif&quot;;
color:windowtext;text-decoration:none">   </span> General Specification<span style="color:windowtext;display:none;text-decoration:none">.</span> <span style="color:windowtext;display:none;text-decoration:none">5</span>](#_Toc444505923)</span>

<span lang="EN-US">[2.2.<span lang="EN-GB" style="font-size:11.0pt;font-family:&quot;Calibri&quot;,&quot;sans-serif&quot;;
color:windowtext;text-decoration:none">   </span> Device Discovery Services (Bonjour/mDNS/SDDP) <span style="color:windowtext;display:none;text-decoration:
none"></span> <span style="color:windowtext;display:none;text-decoration:none">6</span>](#_Toc444505924)</span>

<span lang="EN-US">[2.3.<span lang="EN-GB" style="font-size:11.0pt;font-family:&quot;Calibri&quot;,&quot;sans-serif&quot;;
color:windowtext;text-decoration:none">   </span> Data Connections<span style="color:windowtext;display:none;text-decoration:none">.</span> <span style="color:windowtext;display:none;text-decoration:none">7</span>](#_Toc444505925)</span>

<span lang="EN-US">[3.<span lang="EN-GB" style="font-family:&quot;Calibri&quot;,&quot;sans-serif&quot;;color:windowtext;font-weight:normal;
text-decoration:none">     </span> iKommunicate Operation<span style="color:windowtext;display:none;text-decoration:none"> </span> <span style="color:windowtext;display:none;text-decoration:none">7</span>](#_Toc444505926)</span>

<span lang="EN-US">[3.1.<span lang="EN-GB" style="font-size:11.0pt;font-family:&quot;Calibri&quot;,&quot;sans-serif&quot;;
color:windowtext;text-decoration:none">   </span> iKommunicate Internal Web App “iKompass” <span style="color:windowtext;display:none;text-decoration:none"></span> <span style="color:windowtext;display:none;text-decoration:none">10</span>](#_Toc444505927)</span>

<span lang="EN-US">[3.2.<span lang="EN-GB" style="font-size:11.0pt;font-family:&quot;Calibri&quot;,&quot;sans-serif&quot;;
color:windowtext;text-decoration:none">   </span> Hosted Apps<span style="color:windowtext;display:none;text-decoration:none">.</span> <span style="color:windowtext;display:none;text-decoration:none">11</span>](#_Toc444505928)</span>

<span lang="EN-US">[4.<span lang="EN-GB" style="font-family:&quot;Calibri&quot;,&quot;sans-serif&quot;;color:windowtext;font-weight:normal;
text-decoration:none">     </span> Accessing Signal K on iKommunicate<span style="color:windowtext;display:none;text-decoration:none"> </span> <span style="color:windowtext;display:none;text-decoration:none">12</span>](#_Toc444505929)</span>

<span lang="EN-US">[<span style="layout-grid-mode:line">4.1.</span><span lang="EN-GB" style="font-size:
11.0pt;font-family:&quot;Calibri&quot;,&quot;sans-serif&quot;;color:windowtext;text-decoration:
none">   </span> <span style="layout-grid-mode:line">Signal K restAPIs</span><span style="color:windowtext;display:none;text-decoration:none">.</span> <span style="color:windowtext;display:none;text-decoration:none">12</span>](#_Toc444505930)</span>

<span lang="EN-US">[<span style="layout-grid-mode:line">4.2.</span><span lang="EN-GB" style="font-size:
11.0pt;font-family:&quot;Calibri&quot;,&quot;sans-serif&quot;;color:windowtext;text-decoration:
none">   </span> <span style="layout-grid-mode:line">Signal K Delta Messages (Web Socket)</span> <span style="color:windowtext;display:none;text-decoration:
none"></span> <span style="color:windowtext;display:none;text-decoration:none">13</span>](#_Toc444505931)</span>

**<span lang="EN-US" style="font-size:11.0pt;layout-grid-mode:both"> </span>**

**<span lang="EN-US" style="font-size:11.0pt;font-family:&quot;Times New Roman&quot;,&quot;serif&quot;">
</span>**

**<span lang="EN-US" style="font-size:11.0pt;font-family:
&quot;Arial&quot;,&quot;sans-serif&quot;"> </span>**

**<span lang="EN-US" style="font-size:11.0pt;layout-grid-mode:both"> </span>**

<div style="border:solid windowtext 1.0pt;padding:1.0pt 4.0pt 1.0pt 4.0pt">

# <a name="OLE_LINK2"></a><a name="OLE_LINK1"></a><a name="_Toc444505918"><span lang="EN-US">1.<span style="font:7.0pt &quot;Times New Roman&quot;">          </span> </span><span lang="EN-US">Introduction</span></a>

</div>

## <a name="_Toc444505919"><span lang="EN-US">1.1.<span style="font:7.0pt &quot;Times New Roman&quot;">               </span> </span><span lang="EN-US">Purpose</span></a>

<span lang="EN-US">This document should provide a developer with all of the information they need to read marine data from our new iKommunicate NMEA to Signal K Gateway. Most of the focus is on the new Signal K open data format, but it also covers reading NMEA0183 data over TCP or UDP sockets.  </span>

<span lang="EN-US"> </span>

## <a name="_Toc444505920"><span lang="EN-US">1.2.<span style="font:7.0pt &quot;Times New Roman&quot;">               </span> </span><span lang="EN-US">Background</span></a>

<span lang="EN-US">Traditionally marine electronic systems, onboard pleasure boats and commercial ships, have used NMEA0183 and more recently NMEA2000 data standards to share data. These standards were created and maintained by the National Marine Electronics Association (NMEA) and full details can be found at…</span>

<span lang="EN-US">
[**<span style="font-size:12.0pt">http://nmea.org</span>**](http://nmea.org)</span>

<span lang="EN-US"> </span>

<span lang="EN-US">For developers the costs in becoming an NMEA member, purchasing the specifications and getting products certified can be quite high and this has created a barrier to entry that has stifled and restricted wide spread use of marine data in navigation software, apps and cloud solutions.  Also these standards, which are “fit for purpose”, well proven and extensively used throughout the marine industry, are not suited to the modern “connected” world of web apps, cloud services and smart phones and tablets.</span>

<span lang="EN-US">As a result of these factors, a small group of software developers with a passion for boating decided to create a modern “web ready” open source data format for boats. Called Signal K, from the maritime signal flag (K=Kilo) which means “I wish to Communicate with you”, this open standard has been slowly growing and building momentum as developers realise that for the first time these is an alternative to the closed world of NMEA, that gives them free access to boat data in a simple and easy to implement format.</span>

<span lang="EN-US">The Signal K data specification along with details of the APIs and conventions used, can be found on the Signal K website and it is recommended that you study this information in conjunction with the information in this SDK document. For more information on Signal K visit…</span>

<span lang="EN-US"> </span>

**<span lang="EN-US" style="font-size:12.0pt">           </span> **<span lang="EN-US">[**<span style="font-size:12.0pt">http://signalk.org</span>**](http://signalk.org)</span>

<span lang="EN-US"> </span>

<span lang="EN-US">Towards the end of 2015, Digital Yacht decided to develop the first Signal K gateway product that would sit between the closed NMEA world and the open Signal K world converting data in an efficient and effective manner. Called iKommunicate and successfully funded by a Kickstarter campaign, over 500 developers and boat owners, ordered a unit. This proved that there was a real interest in an open data format that could become the catalyst for a new generation of creative and interesting marine apps, that now had access to all of the boat’s data.</span>

<span lang="EN-US"> </span>

## <a name="_Toc444505921"><span lang="EN-US">1.3.<span style="font:7.0pt &quot;Times New Roman&quot;">               </span> </span><span lang="EN-US">Overview of iKommunicate</span></a>

<span lang="EN-US">iKommunicate is a small black box, that connects to an NMEA2000 network and/or a series of NMEA0183 devices and reads all of the data being received. Then in real time, it converts this data in to Signal K and also in to NMEA0183 Ethernet packets (either UDP or TCP). Any device on the same LAN network as iKommunicate can open a network socket to iKommunicate and stream data across the network.</span>

<span lang="EN-US">Initially for Version 1 release, iKommunicate just converts data from NMEA to Signal K, but it will be NMEA2000 certified as a full bi-directional gateway and the intention is to define and support Signal K to NMEA data flow in a future release of the Signal K format and iKommunicate firmware.</span>

<span lang="EN-US">iKommunicate passes through all data received, including duplicate data from multiple sources. Any consumer (App) or server must be able to cope with duplicate data sources.</span>

<span style="font-family:&quot;Arial&quot;,&quot;sans-serif&quot;">![](iKommunicate_SDK_V1-0wiki_files/image001.jpg)</span>

<div style="border:solid windowtext 1.0pt;padding:1.0pt 4.0pt 1.0pt 4.0pt">

# <a name="_Toc444505922"><span lang="EN-US">2.<span style="font:7.0pt &quot;Times New Roman&quot;">          </span> </span><span lang="EN-US">iKommunicate Specification</span></a>

</div>

## <a name="_Toc444505923"><span lang="EN-US">2.1.<span style="font:7.0pt &quot;Times New Roman&quot;">               </span> </span><span lang="EN-US">General Specification</span></a>

| 

**<span style="font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;
  color:black">Feature</span>**

 | 

**<span style="font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;
  color:black">Details</span>**

 |
| 

<span style="font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;color:black">Processor</span>

 | 

<span style="font-family:&quot;Arial&quot;,&quot;sans-serif&quot;">ARM Cortex M4</span>

 |
| 

<span style="font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;color:black">Clock Speed</span>

 | 

<span lang="FR" style="font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;
  color:black">120MHz</span>

 |
| 

<span style="font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;color:black">SRAM</span>

 | 

<span lang="FR" style="font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;
  color:black">128Kb Internal + 1Mb External</span>

 |
| 

<span style="font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;color:black">SD Card</span>

 | 

<span style="font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;color:black">8Gb Micro SD Card (internal)</span>

 |
| 

<span style="font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;color:black">Flash ROM</span>

 | 

<span style="font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;color:black">1Mb Internal</span>

 |
| 

<span style="font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;color:black">NMEA0183 Ports</span>

 | 

<span style="font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;color:black">3 Isolated Inputs + 2 Differential Outputs</span>

 |
| 

<span style="font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;color:black">NMEA2000 Interface</span>

 | 

<span style="font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;color:black">1</span>

 |
| 

<span style="font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;color:black">NMEA2000 LEN</span>

 | 

<span style="font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;color:black">1</span>

 |
| 

<span style="font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;color:black">Networking</span>

 | 

<span style="font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;color:black">1 Ethernet (10/100Mb)</span>

 |
| 

<span style="font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;color:black">Protocols</span>

 | 

<span style="font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;color:black">HTTP, WS, TCP, UDP and Telnet</span>

 |
| 

<span style="font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;color:black">Integral Cables</span>

 | 

<span style="font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;color:black">1 x 0.75m Power/Data Cable and 1 x 0.75mm NMEA2000 Cable (Micro Male) </span>

 |
| 

<span style="font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;color:black">Unit Dimensions (WxHxD)</span>

 | 

<span style="font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;color:black">135 x 120 x 48mm     </span>

 |
| 

<span style="font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;color:black">Weight</span>

 | 

<span style="font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;color:black">0.5 Kg</span>

 |
| 

<span style="font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;color:black">Voltage</span>

 | 

<span style="font-family:&quot;Arial&quot;,&quot;sans-serif&quot;">10V to 30V DC</span>

 |
| 

<span style="font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;color:black">Power Consumption</span>

 | 

<span style="font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;color:black">80mA @ 12V DC</span>

 |
| 

<span style="font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;color:black">Declaration of Conformity</span>

 | 

<span style="font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;color:black">CE Marked</span>

 |
| 

<span style="font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;color:black">Packaging</span>

 | 

<span style="font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;color:black">Digital Yacht Cardboard box</span>

 |
| 

<span style="font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;color:black">Packing List</span>

 | 

<span style="font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;color:black">iKommunicate Unit with integral cables, User Manual and 1m Network Cable</span>

 |

<span lang="EN-US"> </span>

## <a name="_Toc444505924"><span lang="EN-US">2.2.<span style="font:7.0pt &quot;Times New Roman&quot;">               </span> </span><span lang="EN-US">Device Discovery Services (Bonjour/mDNS/SDDP)</span></a>

<span lang="EN-US">iKommunicate is designed to be connected to a normal wired Ethernet network (10 or 100Mbits) via its RJ45 connector and the supplied network cable. By default it will try to automatically obtain a network address via DHCP and self assign itself an IP address if its DHCP request fails. It can also be configured via its web interface to use manual (static IP) network settings.</span>

<span lang="EN-US">It supports two network Discovery services; Windows SDDP and mDNS (commonly known as Bonjour). To test this, connect the iKommunicate to the same network your PC is on and if running Windows, simply open Windows Explorer, go to your Network and you will see “iKommunicate” listed as a network device.</span>

<span lang="EN-US"> </span>

<span style="layout-grid-mode:
both">![](iKommunicate_SDK_V1-0wiki_files/image002.jpg)</span><span lang="EN-US">     </span> <span style="layout-grid-mode:both">![](iKommunicate_SDK_V1-0wiki_files/image003.jpg)</span>

<span lang="EN-US"> </span>

<span lang="EN-US">If you double click the “iKommunicate” Device it will open your browser and take you straight to the iKommunicate “Landing” Web Page or if you right click on iKommunicate and select “Properties” it will display the right hand image shown above with all of the iKommunicate information.</span>

<span lang="EN-US">If you are using LINUX, open a terminal and use the Avahi tool to browse for network devices. The command is **_avahi-browse –a_** or if you want to see all of the information **_avahi-browse –a –r_** to resolve all of the discovered data.</span>

<span lang="EN-US"> </span>

<span style="layout-grid-mode:both">![](iKommunicate_SDK_V1-0wiki_files/image004.jpg)</span>

<span lang="EN-US"> </span>

<span lang="EN-US">For iOS, we recommend a free App called “[Discover](https://itunes.apple.com/gb/app/discovery-bonjour-browser/id305441017?mt=8)” and for Android the best one is “[Bonjour Browser](https://play.google.com/store/apps/details?id=com.grokkt.android.bonjour&hl=en_GB)” which is also available for [Windows](http://hobbyistsoftware.com/Downloads/BonjourBrowser/BonjourBrowserSetup.exe) and [Mac](http://www.tildesoft.com/files/BonjourBrowser.dmg).</span>

<span lang="EN-US">Using Bonjour/mDNS to discover and automatically connect to iKommunicate provides an excellent customer user experience, which we definitely recommend implementing. For developers, Apple have produced some really good reference material on Bonjour device discovery at…</span>

<span lang="EN-US"> </span>

<span lang="EN-US">[**<span style="font-size:12.0pt">https://developer.apple.com/bonjour/</span>**](https://developer.apple.com/bonjour/)</span><span class="MsoHyperlink">**<span lang="EN-US" style="font-size:12.0pt"></span>**</span>

<span lang="EN-US"> </span>

## <a name="_Toc444505925"><span lang="EN-US">2.3.<span style="font:7.0pt &quot;Times New Roman&quot;">               </span> </span><span lang="EN-US">Data Connections</span></a>

<span lang="EN-US">Once you know the IP address of iKommunicate, you have the option of creating the following data connections;</span>

<span lang="EN-US"> </span>

<span lang="EN-US">1)<span style="font:7.0pt &quot;Times New Roman&quot;">            </span> </span><span lang="EN-US">Making HTTP restAPI calls to the Signal K schema</span>

<span lang="EN-US">2)<span style="font:7.0pt &quot;Times New Roman&quot;">            </span> </span><span lang="EN-US">Establish a Web Socket to receive Signal K Delta Messages</span>

<span lang="EN-US">3)<span style="font:7.0pt &quot;Times New Roman&quot;">            </span> </span><span lang="EN-US">Http connection on [http://ikommunicate.local](http://ikommunicate.local) (Port 80) for accessing the iKommunicate “landing” web page where you can get links to hosted web apps or login to the Admin Web Interface to configure the various iKommunicate settings.</span>

<span lang="EN-US">4)<span style="font:7.0pt &quot;Times New Roman&quot;">            </span> </span><span lang="EN-US">Telnet connection to **_ikommunicate.local_ **on (Port 23) for diagnostic purposes</span>

<span lang="EN-US">5)<span style="font:7.0pt &quot;Times New Roman&quot;">            </span> </span><span lang="EN-US">NMEA0183 data connection via TCP at **_ikommunicate.local_ **on (Port 2000)</span>

<span lang="EN-US">6)<span style="font:7.0pt &quot;Times New Roman&quot;">            </span> </span><span lang="EN-US">NMEA0183 data connection via UDP on (Port 2000)</span>

<span lang="EN-US"> </span>

<span lang="EN-US">The NMEA0183 connections 5) and 6) need to be turned ON first in the Admin Web Pages.</span>

<span lang="EN-US"> </span>

<div style="border:solid windowtext 1.0pt;padding:1.0pt 4.0pt 1.0pt 4.0pt">

# <a name="_Toc444505926"><span lang="EN-US">3.<span style="font:7.0pt &quot;Times New Roman&quot;">          </span> </span><span lang="EN-US">iKommunicate Operation</span></a>

</div>

<span lang="EN-US"> </span>

<span lang="EN-US">Assuming that your iKommunicate unit is installed and powered up (refer to Quick Start Guide for installation information) let us start by checking the iKommunicate administrative web interface. Open a browser on any device that is on the same network as iKommunicate and type [http://ikommunicate.local](http://ikommunicate.local) in to the address bar.</span>

<span lang="EN-US">This should work on must networks and browsers, but if you have a problem type in the IP address of the iKommunicate or use one of the Discovery tools.You should now see the iKommunicate home page….</span>

<span lang="EN-US"> </span>

<span style="layout-grid-mode:
both">![](iKommunicate_SDK_V1-0wiki_files/image005.jpg)</span>

<span lang="EN-US"> </span>

<span lang="EN-US">There are three buttons on the landing page;</span>

<span lang="EN-US">1.<span style="font:7.0pt &quot;Times New Roman&quot;">    </span> </span><span lang="EN-US">iKompass App that takes you to the internal iKommunicate web app</span>

<span lang="EN-US">2.<span style="font:7.0pt &quot;Times New Roman&quot;">    </span> </span><span lang="EN-US">Hosted App that takes you to the index.html page in the “hosted” folder on the SD Card</span>

<span lang="EN-US">3.<span style="font:7.0pt &quot;Times New Roman&quot;">    </span> </span><span lang="EN-US">Admin Page that takes you to the iKommunicate administrative web interface</span>

<span lang="EN-US">Click on the Admin Page button and you will be asked to log in – the default password is “admin”.</span>

<span lang="EN-US"> </span>

<span style="layout-grid-mode:
both">![](iKommunicate_SDK_V1-0wiki_files/image006.jpg)</span>

<span lang="EN-US"> </span>

<span lang="EN-US">Once you are logged in you will see the **_Information_** tab, which provides some key info about your iKommunicate unit.</span>

<span lang="EN-US"> </span>

<span style="layout-grid-mode:
both">![](iKommunicate_SDK_V1-0wiki_files/image007.jpg)</span>

<span lang="EN-US"> </span>

<span lang="EN-US">The first tab to look at is the **_Configuration_** tab where the iKommunicate settings can be found. Start by entering the Name and MMSI number of your vessel which will be used to identify your boat in the Signal K Schema.</span>

<span lang="EN-US">If you have multiple iKommunicate units or you wish to give it a different network device name change the “Network Name” from the default of iKommunicate.</span>

<span lang="EN-US">By default iKommunicate will automatically try and get an IP address from the DHCP server on the network. If you would prefer iKommunicate to have a static IP address, you can untick the “Use DHCP” box and enter the network IP address, subnet mask and gateway manually.</span>

<span lang="EN-US">Finally on this tab, you can turn on/off the transmission of NMEA0183 data over TCP or UDP protocol. If you want to send data to a navigation program or app that needs to receive NMEA0183 over the network, select the relevant protocol (TCP or UDP) by ticking the box. It is possible to have both modes operating at the same time.</span>

<span lang="EN-US">Once you have made all of the changes you need, click the “Apply Changes” button at the bottom of the page and you will see a message saying that iKommunicate will reboot after 5 seconds.</span>

<span style="layout-grid-mode:
both">![](iKommunicate_SDK_V1-0wiki_files/image008.jpg)</span>

<span lang="EN-US"> </span>

**<span lang="EN-US">NOTE</span>** <span lang="EN-US">– _Network operation is critical as this is the only way to communicate with iKommunicate and to provide additional information to the normal two RJ45 status LEDs, the Green Status LED also illuminates and flashes to show the network status._</span>

_<span lang="EN-US">When iKommunicate powers up, after a few seconds it tries to join the Ethernet network and during this time the Green Status LED flashes. It usually takes <10 seconds for it to power up and get a network address via DHCP.</span>_

_<span lang="EN-US"> </span>_

_<span style="layout-grid-mode:
both">![](iKommunicate_SDK_V1-0wiki_files/image009.jpg)</span>_

_<span lang="EN-US">If it does not find a DHCP server on the network, it will Self Assign itself an IP address in the 169.254.xxx.xxx range and this takes approx. 20 seconds, during which time the Status LED will flash.</span>_

_<span lang="EN-US">If you have set iKommunicate to use a fixed IP address, then it immediately has an IP address and no flashing of the Green Status LED occurs.</span>_

<span lang="EN-US"> </span>

<span lang="EN-US">In the **_Administrative_** tab, you can change the Admin password if you want to stop anyone else that might have access to the network from changing iKommunicate’s settings. Also from this tab, if the network is connected to the internet, you can check for an iKommunicate firmware update and if available download and install it.</span>

<span lang="EN-US" style="font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;
layout-grid-mode:line"> </span>

<span style="font-family:&quot;Arial&quot;,&quot;sans-serif&quot;">![](iKommunicate_SDK_V1-0wiki_files/image010.jpg)</span><span lang="EN-US" style="font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;layout-grid-mode:line"> </span>

<span lang="EN-US" style="font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;
layout-grid-mode:line"> </span>

## <a name="_Toc444505927"><span lang="EN-US">3.1.<span style="font:7.0pt &quot;Times New Roman&quot;">               </span> </span><span lang="EN-US">iKommunicate Internal Web App “iKompass”</span></a>

<span lang="EN-US">iKommunicate includes a simple web app called iKompass that opens a web socket, streams the Signal K data that iKommunicate is creating and displays the results in your browser.</span>

<span lang="EN-US">This app is provided so that users have something to use straight away and also so that you can always quickly check that data is available.</span>

<span lang="EN-US">To run the App, click the “iKompass App” button on the iKommunicate landing (page 7) and you will see a single web page with a large compass display as shown on the next page.</span>

<span lang="EN-US">The App uses scalable vector graphics (SVG) to draw the displays and if you resize the browser window, you will see the graphics get smaller and larger.</span>

<span lang="EN-US"> </span>

<span style="layout-grid-mode:
both">![](iKommunicate_SDK_V1-0wiki_files/image011.jpg)</span>

<span lang="EN-US"> </span>

## <a name="_Toc444505928"><span lang="EN-US">3.2.<span style="font:7.0pt &quot;Times New Roman&quot;">               </span> </span><span lang="EN-US">Hosted Apps</span></a>

<span lang="EN-US">Once you have got up to speed with reading Signal K data via a web app, you will probably want to start using your app on the boat. iKommunicate is designed to be a simple web server and can host web apps on its internal Micro SD Card.</span>

<span lang="EN-US">By default we include the open source Signal K Instrument Panel app and this can be run by clicking on the “Hosted App” button of the iKommunicate landing page.</span>

<span lang="EN-US"> </span>

<span style="layout-grid-mode:
both">![](iKommunicate_SDK_V1-0wiki_files/image012.jpg)</span>

<span lang="EN-US">For more information on Instrument Panel, click on the link below…</span>

<span lang="EN-US"> </span>

<span lang="EN-US">[https://github.com/SignalK/instrumentpanel](https://github.com/SignalK/instrumentpanel)</span>

<span lang="EN-US"> </span>

<span lang="EN-US">When writing a web app to be hosted on iKommunicate, it is important that all libraries, graphics and other required files are included within the “hosted” folder on the SD Card. All links in your code should be relative, with no hard coded links outside of the “hosted” folder.</span>

<span lang="EN-US">Once you have developed your app, rename the main landing page as index.html and copy all files and folders across to the “hosted” folder on the SD card, making sure to first remove any existing content. Insertion and removal of the iKommunicate micro SD Card, should be done whilst iKommunicate is powered off.</span>

<span lang="EN-US">Now when you go to the main iKommunicate landing page and click the “Hosted App” button your web app should be displayed and not the default Instrument Panel app.</span>

<span lang="EN-US"> </span>

<div style="border:solid windowtext 1.0pt;padding:1.0pt 4.0pt 1.0pt 4.0pt">

# <a name="_Toc444505929"><span lang="EN-US">4.<span style="font:7.0pt &quot;Times New Roman&quot;">          </span> </span><span lang="EN-US">Accessing Signal K on iKommunicate</span></a>

</div>

<span lang="EN-US"> </span>

<span lang="EN-US" style="font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;layout-grid-mode:line"> </span>

<span lang="EN-US" style="font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;layout-grid-mode:line">iKommunicate provides two methods of accessing Signal K data; HTTP restAPI and websocket Delta Messages. Both services are on Port 80 the default for http traffic.</span>

<span lang="EN-US" style="font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;layout-grid-mode:line"> </span>

## <a name="_Toc444505930"><span lang="EN-US" style="layout-grid-mode:line">4.1.<span style="font:7.0pt &quot;Times New Roman&quot;">               </span> </span><span lang="EN-US" style="layout-grid-mode:line">Signal K restAPIs</span></a>

<span lang="EN-US" style="font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;layout-grid-mode:line">RestAPIs are simply HTTP commands to retrieve data from web servers. URLs are used to access specific Signal K data within the schema. Imagine the Signal K schema as a tree with branches containing different groups of data. Once you know the IP address of iKommunicate via the discovery services, you can find out what versions of Signal K iKommunicate supports and the URL “endpoints” for accessing the Signal K data by making an http request to</span> <span lang="EN-US">[<span style="font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;
layout-grid-mode:line">http://ikommunicate.local/signalk</span>](http://ikommunicate.local/signalk)</span> <span lang="EN-US" style="font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;layout-grid-mode:line">to which iKommunicate will respond with…</span>

<span lang="EN-US" style="font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;layout-grid-mode:line"> </span>

**<span lang="EN-US" style="font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;layout-grid-mode:line">/ 20160223133234</span>**

**<span lang="EN-US" style="font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;layout-grid-mode:line">// http://192.168.0.33/signalk</span>**

**<span lang="EN-US" style="font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;layout-grid-mode:line">{</span>**

**<span lang="EN-US" style="font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;layout-grid-mode:line">  "endpoints":</span>**

**<span lang="EN-US" style="font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;layout-grid-mode:line">  {</span>**

**<span lang="EN-US" style="font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;layout-grid-mode:line">    "v1":</span>**

**<span lang="EN-US" style="font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;layout-grid-mode:line">    {</span>**

**<span lang="EN-US" style="font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;layout-grid-mode:line">      "version": "1.0.0",</span>**

**<span lang="EN-US" style="font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;layout-grid-mode:line">      "signalk-http": "http://192.168.0.33/signalk/v1/api/",</span>**

**<span lang="EN-US" style="font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;layout-grid-mode:line">      "signalk-ws": "ws://192.168.0.33/signalk/v1/stream"</span>**

**<span lang="EN-US" style="font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;layout-grid-mode:line">    }</span>**

**<span lang="EN-US" style="font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;layout-grid-mode:line">  }</span>**

**<span lang="EN-US" style="font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;layout-grid-mode:line">}</span>**

<span lang="EN-US" style="font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;layout-grid-mode:line"> </span>

<span lang="EN-US" style="font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;layout-grid-mode:line">As you can see from the returned results, iKommunicate supports Version 1.0.0 of the Signal K specification and the root of the Signal K schema can be found at</span> <span lang="EN-US">[**<span style="font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;layout-grid-mode:line">http://192.168.0.33/signalk/v1/api/</span>**](http://192.168.0.33/signalk/v1/api/)</span>**<span lang="EN-US" style="font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;layout-grid-mode:line"></span>**

<span lang="EN-US" style="font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;layout-grid-mode:line"> </span>

<span lang="EN-US" style="font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;layout-grid-mode:line">Knowing the root or “endpoint” of where the Signal K data is stored in iKommunicate, allows you construct specific URLs to make further restAPI calls to for instance return the latest depth data. Also included in this “endpoints” file is the websocket URL;  **ws://192.168.0.33/signalk/v1/stream** which you will need to open a Web Socket to receive Signal K delta messages.</span>

<span lang="EN-US" style="font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;layout-grid-mode:line"> </span>

<span lang="EN-US" style="font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;layout-grid-mode:line">The Signal K schema supports the storage of data from multiple vessels. Assuming that there is AIS data coming in, you may have the data for many vessels stored in the iKommunicate memory. To make it easy to extract your own vessel’s data, Signal K defined an alias called “self” which can be used in URLs and Commands when you want to refer to data from your own vessel. For example a web app can specifically request data from Self, with the following URL request…</span>

<span lang="EN-US" style="font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;layout-grid-mode:line"> </span>

<span lang="EN-US">[<span style="font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;layout-grid-mode:line">http://ikommunicate.local/signalk/va/api/vessels/self</span>](http://ikommunicate.local/signalk/va/api/vessels/self)</span>

<span lang="EN-US" style="font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;layout-grid-mode:line"> </span>

<span lang="EN-US" style="font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;layout-grid-mode:line">This will probably return a long list of all the data values for your vessel and if you want to be more specific, you can just ask for the navigation data by…</span>

<span lang="EN-US" style="font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;layout-grid-mode:line"> </span>

<span lang="EN-US">[<span style="font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;layout-grid-mode:line">http://ikommunicate.local/signalk/va/api/vessels/self/navigation</span>](http://ikommunicate.local/signalk/va/api/vessels/self/navigation)</span><span lang="EN-US" style="font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;layout-grid-mode:line"></span>

<span lang="EN-US" style="font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;layout-grid-mode:line">or if you want to be even more specific and just get the value for your boat’s GPS position…</span>

<span lang="EN-US" style="font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;layout-grid-mode:line"> </span>

<span lang="EN-US">[<span style="font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;layout-grid-mode:line">http://ikommunicate.local/signalk/va/api/vessels/self/navigation/position</span>](http://ikommunicate.local/signalk/va/api/vessels/self/navigation/position)</span>

<span lang="EN-US" style="font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;layout-grid-mode:line"> </span>

<span lang="EN-US" style="font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;layout-grid-mode:line">which will return something like…</span>

<span lang="EN-US" style="font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;layout-grid-mode:line"> </span>

**<span lang="EN-US" style="font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;layout-grid-mode:line">// 20160223134452</span>**

**<span lang="EN-US" style="font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;layout-grid-mode:line">// http://192.168.0.33/signalk/v1/api/vessels/self/navigation/position</span>**

**<span lang="EN-US" style="font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;layout-grid-mode:line">{</span>**

**<span lang="EN-US" style="font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;layout-grid-mode:line">  "position":</span>**

**<span lang="EN-US" style="font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;layout-grid-mode:line">  {</span>**

**<span lang="EN-US" style="font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;layout-grid-mode:line">    "timestamp": "2015-09-20T18:51:7.000Z",</span>**

**<span lang="EN-US" style="font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;layout-grid-mode:line">    "latitude": 47.66245651245117,</span>**

**<span lang="EN-US" style="font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;layout-grid-mode:line">    "longitude": -122.4427719116211,</span>**

**<span lang="EN-US" style="font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;layout-grid-mode:line">    "altitude": 2.799999952316284,</span>**

**<span lang="EN-US" style="font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;layout-grid-mode:line">    "source":</span>**

**<span lang="EN-US" style="font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;layout-grid-mode:line">    {</span>**

**<span lang="EN-US" style="font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;layout-grid-mode:line">      "label": "self",</span>**

**<span lang="EN-US" style="font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;layout-grid-mode:line">      "type": 2,</span>**

**<span lang="EN-US" style="font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;layout-grid-mode:line">      "src": 2490369,</span>**

**<span lang="EN-US" style="font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;layout-grid-mode:line">      "pgn": 129029</span>**

**<span lang="EN-US" style="font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;layout-grid-mode:line">    }</span>**

**<span lang="EN-US" style="font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;layout-grid-mode:line">  }</span>**

**<span lang="EN-US" style="font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;layout-grid-mode:line">}</span>**

<span lang="EN-US" style="font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;layout-grid-mode:line"> </span>

<span lang="EN-US" style="font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;layout-grid-mode:line"> </span>

<span lang="EN-US" style="font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;layout-grid-mode:line">By studying the Signal K spec, you will be able to see the breakdown of each branch and work out what URL you need to build to access any data object in the schema…</span>

<span lang="EN-US" style="font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;layout-grid-mode:line"> </span>

<span lang="EN-US">[<span style="font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;
layout-grid-mode:line">http://signalk.org/specification.html</span>](http://signalk.org/specification.html)</span>

<span lang="EN-US" style="font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;layout-grid-mode:line"> </span>

<span lang="EN-US" style="font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;layout-grid-mode:line">In the future, iKommunicate will support the HTTP “Put” command to allow an app to send data to iKommunicate; either to store settings or to pass data back to NMEA devices.</span>

<span lang="EN-US" style="font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;layout-grid-mode:line"> </span>

## <a name="_Toc444505931"><span lang="EN-US" style="layout-grid-mode:line">4.2.<span style="font:7.0pt &quot;Times New Roman&quot;">               </span> </span><span lang="EN-US" style="layout-grid-mode:line">Signal K Delta Messages (Web Socket)</span></a>

<span lang="EN-US" style="font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;layout-grid-mode:line">For more advanced web apps that want to display lots of live data, iKommunicate supports the real time streaming of converted data via a web socket using the Signal K Delta File format. All websockets are on port 80 (default) and so you do not need to pass any port information when opening a socket.</span>

<span lang="EN-US" style="font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;layout-grid-mode:line"> </span>

<span lang="EN-US" style="font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;layout-grid-mode:line">iKommunicate is constantly receiving NMEA2000 PGNs and NMEA0183 Sentences and as each new updated NMEA message comes in and is converted into a small Delta File. iKommunicate can stream these small Delta Messages to any device that has opened a web socket.</span>

<span lang="EN-US" style="font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;layout-grid-mode:line"> </span>

<span lang="EN-US" style="font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;layout-grid-mode:line">On a typical boat, with a reasonably sized NMEA network, the amount of data coming in to iKommunicate and being converted in to Delta messages is quite large and some apps may not wish to receive all of this data. To filter the Delta messages that a Signal K gateway/server sends out to an app, the app may “subscribe” to receive particular data when it changes. Subscriptions are a very useful tool and more information can be found at…</span>

<span lang="EN-US" style="font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;layout-grid-mode:line"> </span>

<span lang="EN-US">[<span style="font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;layout-grid-mode:line">http://signalk.org/developers/subscription_protocol.html</span>](http://signalk.org/developers/subscription_protocol.html)</span>

<span lang="EN-US" style="font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;layout-grid-mode:line"> </span>

<span lang="EN-US" style="font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;layout-grid-mode:line">Subscriptions are not supported in Version 1 of iKommunicate, but you do need to send a general subscription command to iKommunicate to make it start sending all Delta Messages with no filtering.</span>

<span lang="EN-US" style="font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;layout-grid-mode:line">You cannot simply open a Web Socket in a browser and see the data coming in, but some browsers do have extensions to display websocket data. If you are using Chrome, install the “Simple WebSocket Client” extension and then you will be able to display the Delta file data that iKommunicate creates.</span>

<span lang="EN-US" style="font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;layout-grid-mode:line"> </span>

<span lang="EN-US" style="font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;layout-grid-mode:line">Once you have the extension installed, you need to enter iKommunicate’s web socket URL which can be found in the “Endpoints” file detailed in section 4.1 or you can create it yourself if you know the IP address of your iKommunicate, for example **ws://<ip_addr>/signalk/v1/stream**</span><span lang="EN-US"></span>

<span lang="EN-US" style="font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;layout-grid-mode:line"> </span>

<span lang="EN-US" style="font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;layout-grid-mode:line">Once you have entered the URL, click the “Open” button and Chrome will open a websocket with iKommunicate. You should see the Signal K websocket “heartbeat” message appear every second or so…</span>

<span style="font-family:&quot;Courier New&quot;;
color:black">
</span>**_<span lang="EN-US" style="font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;
layout-grid-mode:line">{ "context": "vessels", "updates": []}</span>_**

<span lang="EN-US" style="font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;layout-grid-mode:line"> </span>

![](iKommunicate_SDK_V1-0wiki_files/image013.jpg)<span style="font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;layout-grid-mode:line"> </span>

<span lang="EN-US" style="font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;layout-grid-mode:line"> </span>

<span lang="EN-US" style="font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;layout-grid-mode:line">Now send the following subscription command to iKommunicate to start the Delta file transmission…</span>

<span lang="EN-US" style="font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;layout-grid-mode:line"> </span>

**_<span lang="EN-US" style="font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;layout-grid-mode:line">{"context": "vessels.self", "subscribe": [{ "path": "*"}]}</span>_**

<span lang="EN-US" style="font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;layout-grid-mode:line"> </span>

![](iKommunicate_SDK_V1-0wiki_files/image014.jpg)

<span lang="EN-US" style="font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;layout-grid-mode:line"> </span>

<span lang="EN-US" style="font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;layout-grid-mode:line">This subscription command which is the only one that iKommunicate currently supports, tells iKommunicate to transmit all “Self” data and you should immediately see the Delta messages start to scroll down the window.</span>

<span lang="EN-US" style="font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;layout-grid-mode:line"> </span>

<span lang="EN-US" style="font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;layout-grid-mode:line">The following simple HTML and Javascript webpage example, shows how to open a websocket, send the subscription command, display the Signal K JSON data and close the websocket.</span>

<span lang="EN-US" style="font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;layout-grid-mode:line"> </span>

<span style="font-family:&quot;Courier New&quot;;color:black"><!DOCTYPE html></span>

<span style="font-family:&quot;Courier New&quot;;color:blue"><html></span>

<span style="font-family:&quot;Courier New&quot;;color:blue"><head></span>

**<span style="font-family:&quot;Courier New&quot;;color:black"> </span> **<span style="font-family:&quot;Courier New&quot;;color:blue"><meta</span> <span style="font-family:&quot;Courier New&quot;;color:black"></span> <span style="font-family:
&quot;Courier New&quot;;color:red">charset</span><span style="font-family:&quot;Courier New&quot;;
color:black">=</span>**<span style="font-family:&quot;Courier New&quot;;color:#8000FF">"utf-8"</span>**<span style="font-family:&quot;Courier New&quot;;color:blue">></span>

**<span style="font-family:&quot;Courier New&quot;;color:black"> </span> **<span style="font-family:&quot;Courier New&quot;;color:blue"><meta</span> <span style="font-family:&quot;Courier New&quot;;color:black"></span> <span style="font-family:
&quot;Courier New&quot;;color:red">http-equiv</span><span style="font-family:&quot;Courier New&quot;;
color:black">=</span>**<span style="font-family:&quot;Courier New&quot;;color:#8000FF">"X-UA-Compatible"</span>** <span style="font-family:&quot;Courier New&quot;;color:black"></span> <span style="font-family:
&quot;Courier New&quot;;color:red">content</span><span style="font-family:&quot;Courier New&quot;;
color:black">=</span>**<span style="font-family:&quot;Courier New&quot;;color:#8000FF">"IE=edge"</span>**<span style="font-family:&quot;Courier New&quot;;color:blue">></span>

**<span style="font-family:&quot;Courier New&quot;;color:black"> </span>**

**<span style="font-family:&quot;Courier New&quot;;color:black"> </span> **<span style="font-family:&quot;Courier New&quot;;color:blue"><title></span>**<span style="font-family:&quot;Courier New&quot;;color:black">Signal K Sample Consumer</span>**<span style="font-family:&quot;Courier New&quot;;color:blue"></title></span>

**<span style="font-family:&quot;Courier New&quot;;color:black"> </span>**

**<span style="font-family:&quot;Courier New&quot;;color:black"> </span>**

<span style="font-family:&quot;Courier New&quot;;color:blue"><script</span> <span style="font-family:&quot;Courier New&quot;;color:black"></span> <span style="font-family:
&quot;Courier New&quot;;color:red">type</span><span style="font-family:&quot;Courier New&quot;;
color:black">=</span>**<span style="font-family:&quot;Courier New&quot;;color:#8000FF">"text/javascript"</span>**<span style="font-family:&quot;Courier New&quot;;color:blue">></span>

<span style="font-family:&quot;Courier New&quot;;color:black"> </span>

<span style="font-family:&quot;Courier New&quot;;color:green">// First ask user what IP Address iKommunicate is</span>

**<span style="font-family:&quot;Courier New&quot;;color:navy">var</span>** <span style="font-family:&quot;Courier New&quot;;color:black">ipaddr **=** prompt**(**</span><span style="font-family:&quot;Courier New&quot;;color:gray">"Please enter iKommunicate IP Address"</span>**<span style="font-family:&quot;Courier New&quot;;color:black">,</span>** <span style="font-family:&quot;Courier New&quot;;color:black"></span> <span style="font-family:
&quot;Courier New&quot;;color:gray">"i.e. 192.168.1.20"</span>**<span style="font-family:&quot;Courier New&quot;;color:black">);</span>**

<span style="font-family:&quot;Courier New&quot;;color:green">// Ideally you would get the IP address automatically using Bonjour/mDNS</span>

<span style="font-family:&quot;Courier New&quot;;color:black"> </span>

<span style="font-family:&quot;Courier New&quot;;color:black"> </span>

**<span style="font-family:&quot;Courier New&quot;;color:navy">function</span>** <span style="font-family:&quot;Courier New&quot;;color:black">WebSocketTest**()**</span>

**<span style="font-family:&quot;Courier New&quot;;color:black">{</span>**

<span style="font-family:&quot;Courier New&quot;;color:black">   </span> <span style="font-family:&quot;Courier New&quot;;color:green">// Construct the Websocket URL by adding IP Address to Signal K path</span>

<span style="font-family:&quot;Courier New&quot;;color:black">     </span> **<span style="font-family:&quot;Courier New&quot;;color:navy">var</span>** <span style="font-family:&quot;Courier New&quot;;color:black">signalKWebSocket **=**</span> **<span style="font-family:&quot;Courier New&quot;;color:navy">new</span>** <span style="font-family:&quot;Courier New&quot;;color:black">WebSocket**(**</span><span style="font-family:&quot;Courier New&quot;;color:gray">"ws://"</span> <span style="font-family:&quot;Courier New&quot;;color:black">**+** ipaddr **+**</span> <span style="font-family:&quot;Courier New&quot;;color:gray">"/signalk/v1/stream"</span>**<span style="font-family:&quot;Courier New&quot;;color:black">);</span>**

<span style="font-family:&quot;Courier New&quot;;color:black"> </span>

<span style="font-family:&quot;Courier New&quot;;color:black">     </span> <span style="font-family:&quot;Courier New&quot;;color:green">// Open WebSocket Callback</span>

<span style="font-family:&quot;Courier New&quot;;color:black">      signalKWebSocket.onopen **=**</span> **<span style="font-family:&quot;Courier New&quot;;color:navy">function</span>****<span style="font-family:&quot;Courier New&quot;;color:black">()</span>**<span style="font-family:&quot;Courier New&quot;;color:black"></span>

<span style="font-family:&quot;Courier New&quot;;color:black">      **{**</span>

<span style="font-family:&quot;Courier New&quot;;color:black">            console.log**(**</span><span style="font-family:&quot;Courier New&quot;;color:gray">"WebSocket Open"</span>**<span style="font-family:&quot;Courier New&quot;;color:black">);</span>**

<span style="font-family:&quot;Courier New&quot;;color:black">           </span> <span style="font-family:&quot;Courier New&quot;;color:green">// Web Socket is connected, send command to get data send()</span>

<span style="font-family:&quot;Courier New&quot;;color:black">           </span> **<span style="font-family:&quot;Courier New&quot;;color:navy">var</span>** <span style="font-family:&quot;Courier New&quot;;color:black">subscriptionObject **=** **{**</span>

<span style="font-family:&quot;Courier New&quot;;color:black">           </span> <span style="font-family:&quot;Courier New&quot;;color:gray">"context"</span>**<span style="font-family:&quot;Courier New&quot;;color:black">:</span>** <span style="font-family:&quot;Courier New&quot;;color:black"></span> <span style="font-family:
&quot;Courier New&quot;;color:gray">"vessels.self"</span>**<span style="font-family:&quot;Courier New&quot;;color:black">,</span>**

<span style="font-family:&quot;Courier New&quot;;color:black">           </span> <span style="font-family:&quot;Courier New&quot;;color:gray">"subscribe"</span>**<span style="font-family:&quot;Courier New&quot;;color:black">:</span>** <span style="font-family:&quot;Courier New&quot;;color:black">**[{**</span>

<span style="font-family:&quot;Courier New&quot;;color:black">           </span> <span style="font-family:&quot;Courier New&quot;;color:gray">"path"</span>**<span style="font-family:&quot;Courier New&quot;;color:black">:</span>** <span style="font-family:&quot;Courier New&quot;;color:black"></span> <span style="font-family:
&quot;Courier New&quot;;color:gray">"*"</span>

<span style="font-family:&quot;Courier New&quot;;color:black">            **}]**</span>

<span style="font-family:&quot;Courier New&quot;;color:black">            **};**</span>

<span style="font-family:&quot;Courier New&quot;;color:black">           </span> **<span style="font-family:&quot;Courier New&quot;;color:navy">var</span>** <span style="font-family:&quot;Courier New&quot;;color:black">subscriptionMessage **=** JSON.stringify**(**subscriptionObject**);**</span>

<span style="font-family:&quot;Courier New&quot;;color:black">            console.log**(**</span><span style="font-family:&quot;Courier New&quot;;color:gray">"Sending subscription:"</span> <span style="font-family:&quot;Courier New&quot;;color:black">**+** subscriptionMessage**)**</span>

<span style="font-family:&quot;Courier New&quot;;color:black">            signalKWebSocket.send**(**subscriptionMessage**);**</span>

<span style="font-family:&quot;Courier New&quot;;color:black">      **}**</span>

<span style="font-family:&quot;Courier New&quot;;color:black"> </span>

<span style="font-family:&quot;Courier New&quot;;color:black">     </span> <span style="font-family:&quot;Courier New&quot;;color:green">// Any Key Press Callback</span>

<span style="font-family:&quot;Courier New&quot;;color:black">      document.onkeypress **=**</span> **<span style="font-family:&quot;Courier New&quot;;color:navy">function</span>****<span style="font-family:&quot;Courier New&quot;;color:black">()</span>**

<span style="font-family:&quot;Courier New&quot;;color:black">      **{**</span>

<span style="font-family:&quot;Courier New&quot;;color:black">            signalKWebSocket.close**()**</span>

<span style="font-family:&quot;Courier New&quot;;color:black">      **}**</span>

<span style="font-family:&quot;Courier New&quot;;color:black">     </span>

<span style="font-family:&quot;Courier New&quot;;color:black">     </span> <span style="font-family:&quot;Courier New&quot;;color:green">// Close WebSocket Callback</span>

<span style="font-family:&quot;Courier New&quot;;color:black">      signalKWebSocket.onclose **=**</span> **<span style="font-family:&quot;Courier New&quot;;color:navy">function</span>****<span style="font-family:&quot;Courier New&quot;;color:black">()</span>**<span style="font-family:&quot;Courier New&quot;;color:black"></span>

<span style="font-family:&quot;Courier New&quot;;color:black">      **{**</span>

<span style="font-family:&quot;Courier New&quot;;color:black">           </span> <span style="font-family:&quot;Courier New&quot;;color:green">// Web Socket is Closed</span>

<span style="font-family:&quot;Courier New&quot;;color:black">            console.log**(**</span><span style="font-family:&quot;Courier New&quot;;color:gray">"WebSocket Closed"</span>**<span style="font-family:&quot;Courier New&quot;;color:black">);</span>**

<span style="font-family:&quot;Courier New&quot;;color:black">      **}**</span>

<span style="font-family:&quot;Courier New&quot;;color:black">     </span> <span style="font-family:&quot;Courier New&quot;;color:green">// Signal K Message Received Callback</span>

<span style="font-family:&quot;Courier New&quot;;color:black">     </span> **<span style="font-family:&quot;Courier New&quot;;color:navy">var</span>** <span style="font-family:&quot;Courier New&quot;;color:black">dataDiv **=** document.getElementById**(**</span><span style="font-family:&quot;Courier New&quot;;
color:gray">'data'</span>**<span style="font-family:&quot;Courier New&quot;;color:black">);</span>**

<span style="font-family:&quot;Courier New&quot;;color:black">      signalKWebSocket.onmessage **=**</span> **<span style="font-family:&quot;Courier New&quot;;color:navy">function</span>****<span style="font-family:&quot;Courier New&quot;;color:black">(</span>**<span style="font-family:&quot;Courier New&quot;;color:black">event**)** **{**</span>

<span style="font-family:&quot;Courier New&quot;;color:black">      dataDiv.innerHTML **=** JSON.stringify**(**JSON.parse**(**event.data**),** null**,**</span> <span style="font-family:&quot;Courier New&quot;;color:red">2</span>**<span style="font-family:
&quot;Courier New&quot;;color:black">);</span>**

<span style="font-family:&quot;Courier New&quot;;color:black">      **}**</span>

<span style="font-family:&quot;Courier New&quot;;color:black">           </span>

**<span style="font-family:&quot;Courier New&quot;;color:black">}</span>**

<span style="font-family:&quot;Courier New&quot;;color:black"> </span>

<span style="font-family:&quot;Courier New&quot;;color:blue"></script></span>

**<span style="font-family:&quot;Courier New&quot;;color:black"> </span>**

<span style="font-family:&quot;Courier New&quot;;color:blue"></head></span>

**<span style="font-family:&quot;Courier New&quot;;color:black"> </span>**

<span style="font-family:&quot;Courier New&quot;;color:blue"><body></span>

**<span style="font-family:&quot;Courier New&quot;;color:black">   </span> **<span style="font-family:&quot;Courier New&quot;;color:blue"><div</span> <span style="font-family:&quot;Courier New&quot;;color:black"></span> <span style="font-family:
&quot;Courier New&quot;;color:red">id</span><span style="font-family:&quot;Courier New&quot;;
color:black">=</span>**<span style="font-family:&quot;Courier New&quot;;color:#8000FF">"top"</span>**<span style="font-family:&quot;Courier New&quot;;color:blue">/></span>

**<span style="font-family:&quot;Courier New&quot;;color:black">     </span> **<span style="font-family:&quot;Courier New&quot;;color:blue"><a</span> <span style="font-family:&quot;Courier New&quot;;color:black"></span> <span style="font-family:
&quot;Courier New&quot;;color:red">href</span><span style="font-family:&quot;Courier New&quot;;
color:black">=</span>**<span style="font-family:&quot;Courier New&quot;;color:#8000FF">"javascript:WebSocketTest()"</span>**<span style="font-family:&quot;Courier New&quot;;color:blue">></span>**<span style="font-family:&quot;Courier New&quot;;color:black">Click to Open Web Socket and stream Signal K Deltas</span> **<span style="font-family:&quot;Courier New&quot;;
color:blue"></a></span>

**<span style="font-family:&quot;Courier New&quot;;color:black">     </span> **<span style="font-family:&quot;Courier New&quot;;color:blue"><p></span>**<span style="font-family:&quot;Courier New&quot;;color:black">Press any key to close Web Socket</span>**<span style="font-family:&quot;Courier New&quot;;color:blue"></p></span>

**<span style="font-family:&quot;Courier New&quot;;color:black">     </span> **<span style="font-family:&quot;Courier New&quot;;color:blue"></div></span>

**<span style="font-family:&quot;Courier New&quot;;color:black">       </span>**<span style="font-family:&quot;Courier New&quot;;color:blue"><div</span> <span style="font-family:&quot;Courier New&quot;;color:black"></span> <span style="font-family:
&quot;Courier New&quot;;color:red">id</span><span style="font-family:&quot;Courier New&quot;;
color:black">=</span>**<span style="font-family:&quot;Courier New&quot;;color:#8000FF">"data"</span>**<span style="font-family:&quot;Courier New&quot;;color:blue">/></span>

**<span style="font-family:&quot;Courier New&quot;;color:black">     </span> **<span style="font-family:&quot;Courier New&quot;;color:blue"></div></span>

**<span style="font-family:&quot;Courier New&quot;;color:black">     </span>**

<span style="font-family:&quot;Courier New&quot;;color:blue"></body></span>

**<span style="font-family:&quot;Courier New&quot;;color:black"> </span>**

<span style="font-family:&quot;Courier New&quot;;color:blue"></html></span>

<span lang="EN-US" style="font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;layout-grid-mode:line"> </span>

<span lang="EN-US" style="font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;layout-grid-mode:line">If you open the above HTML file in Chrome with the Developer Tools turned on (Ctrl+Shft+i) you will first be prompted to enter the IP address of iKommunicate and then you should see a page like the one below.</span>

<span lang="EN-US" style="font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;layout-grid-mode:line"> </span>

![](iKommunicate_SDK_V1-0wiki_files/image015.jpg)

**<span lang="EN-US" style="font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;layout-grid-mode:line"> </span>**

<span lang="EN-US" style="font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;layout-grid-mode:line">Clicking on the link at the top of the page opens the web socket with iKommunicate and the Signal K Delta File data starts to be received. To close the websocket, just press any key, which also has the effect of pausing the data reception so you can see the last Signal K message received. You can open and close the websocket as many times as you like and the status will be shown in the Developer console.</span>

<span lang="EN-US" style="font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;layout-grid-mode:line"> </span>

<span lang="EN-US" style="font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;layout-grid-mode:line">For a more complex example, that shows how to extract and display specific Signal K data, please have a look at the source code of our iKompass app, included in the SDK.</span>

<span lang="EN-US" style="font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;layout-grid-mode:line"> </span>

<span lang="EN-US" style="font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;layout-grid-mode:line">Please email</span> <span lang="EN-US">[<span style="font-family:
&quot;Arial&quot;,&quot;sans-serif&quot;;layout-grid-mode:line">support@digitalyacht.co.uk</span>](mailto:support@digitalyacht.co.uk)</span> <span lang="EN-US" style="font-family:&quot;Arial&quot;,&quot;sans-serif&quot;;layout-grid-mode:line">for more information on iKommunicate.</span>

</div>