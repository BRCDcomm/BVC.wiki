### The Yin of YANG

"What's up with YANG" you may be asking yourself? This page will attempt to answer some of your questions about this topic. On this page you will learn about why we needed YANG, what YANG is, and how BVC and ODL use YANG for developing SDN applications.

---
#### Why YANG?
---

Network management and control systems use protocols for exchanging configuration and operational information with network devices. The earliest common protocol was the [Simple Network Management Protocol](http://en.wikipedia.org/wiki/Simple_Network_Management_Protocol) (SNMP), which used a data modeling language called [Structure of Management Information](http://en.wikipedia.org/wiki/Structure_of_Management_Information) (SMI).

As NETCONF became popular as a successor to SNMP, a new data modeling language was needed, one which was updated to today's environment, and which defines aspects of a data model such as APIs to be called (referred to as "RPCs"), and Notifications to be sent (from the data model to subscribers). For these reasons, YANG not only used for protocols like NETCONF, but also in the definition of MD-SAL models.

So as a language for defining the attributes, APIs, and notifications of a model, YANG is the chosen language for MD-SAL. Applications use YANG to define the RPCs that will become RESTCONF APIs; to specify the information (data) contained in the object being modeled; and to specify any notifications to be sent to interested listeners.

---
#### What exactly is YANG?
---

This page is not intended to be a tutorial on YANG, as this is done adequately elsewhere. Below are a few useful links for learning more about the details of YANG:

| YANG Link | Description |
| --- | --- |
| [Yang Central](http://www.yang-central.org/twiki/bin/view/Main/WebHome) | Location for all things related to YANG, including tutorials, documents, examples |
| [NETCONF Central](http://www.netconfcentral.org/) | NETCONF-oriented but with much information about YANG, including RFCs and tutorials |
| [Tail-F] | [NETCONF-YANG paper](http://www.tail-f.com/wordpress/wp-content/uploads/2013/02/Tail-f-Presentation-Netconf-Yang.pdf) [NETCONF-YANG slideshow](http://www.slideshare.net/tailfsystems/netconf-yang-tutorial) |
 

---
#### How does BVC (and ODL) use YANG?
---

---
#### Conclusion
---