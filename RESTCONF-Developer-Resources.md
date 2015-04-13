The Brocade Vyatta Controller's RESTCONF API provides the ability to program your network.  It allows creation of automation scripts/applications that will monitor, configure and control network flow within your network.  It supports programming heterogenous network devices from different vendors as long as the device supports the OpenFlow protocol and/or the NETCONF protocol.  You can use the RESTCONF API with any programming/scripting language that allows making HTTP requests and receiving HTTP responses.

> NOTE:  RESTCONF is not suitable for every application and this is why the Brocade Vyatta Controller also supports the Java MD-SAL interface.  To understand RESTCONF interface relative to MD-SAL check out this [discussion](https://github.com/BRCDcomm/BVC/wiki/Developing-REST-Applications-on-BVC) and also the [MD-SAL app development page](https://github.com/BRCDcomm/BVC/wiki/Developing-MD-SAL-Applications-on-BVC) 

#### BVC Installation / Upgrade videos.
Videos demonstrating installation of Brocade Vyatta Controller  

| BVC Version | Install        | Upgrade      |
|-------------|----------------|--------------|
| 1.2.0       | Coming         | [Upgrade 1.1.1 to 1.2.0](https://www.youtube.com/watch?v=WkFiClu7c_M) |
| 1.1.1       | [Install](http://brcdcomm.github.io/BVC/jekyll/update/devops/netdev/appdev/2015/01/19/install-brocade-vyatta-controller.html) | N/A |

#### POSTMAN collection
Reference documentation for BVC RESTCONF using Google Chrome PostMan utility. 
 
1. [Install POSTMAN](https://www.youtube.com/watch?v=glDbM7v4qIo)
1. [Install/Use BVC POSTMAN Collection](https://www.youtube.com/watch?v=iV7G8e6B8zM)

| BVC Version | POSTMAN Import URL             | Last Updated |
|-------------|--------------------------------|--------------|
| 1.2.0       | https://www.getpostman.com/collections/c1cfc91ba7db14690c17 | April 7, 2015 |
| 1.1.1       | https://www.getpostman.com/collections/30ce3a322b46da54c3eb | March 15, 2015|

#### Language Support
Although you can write RESTCONF applications in any programming language, having a language-specific support library can make your development quicker and your programs smaller.  This table provides links to language-specific libraries and sample applications that use those.  The sample applications provide examples of what BVC is capable of as well as providing sample code you can borrow for your own applications.

| Language | Helper Library Intro                                                                                                 | Helper Library Source                              | Sample Applications Intro                                                                                                   | Sample Applications Source                                       |
|----------|----------------------------------------------------------------------------------------------------------------------|----------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------|
| Python   | [pybvc video](http://brcdcomm.github.io/BVC/jekyll/update/devops/netdev/appdev/2015/03/01/restconf-app-2.html) | [pybvc](https://github.com/jebpublic/pybvc) | [pybvcsamples video](http://brcdcomm.github.io/BVC/jekyll/update/devops/netdev/appdev/2015/03/01/restconf-app-2.html) | [pybvcsamples](https://github.com/jebpublic/pybvcsamples) |
| Ruby     | coming                                                                                                               | coming                                             | coming                                                                                                                      | coming                                                           |
| Perl     | coming                                                                                                               | coming                                             | coming                                                                                                                      | coming                                                                 |



#### Device-specific Status
Because the Brocade Vyatta Controller exposes programming interfaces that depend on the underlying support of the network device it is important to be able to understand what is and is-not supported for each network device you will program.  This section captures the status of the tools for each specific device, including the base set of functions for each version of BVC.  Support level is one of the following:

* complete - the tool has all the device-specific functions
* partial - the tool has some device-specific functions but is not comprehensive
* base - the tool has no device specific support, but base controller functions are available

| Device                          | Install                                                                                                                  | POSTMAN  | Language Library Support | Language Sample Support  |
|---------------------------------|--------------------------------------------------------------------------------------------------------------------------|----------|--------------------------|--------------------------|
| Brocade Vyatta Controller 1.1.1 | [video](http://brcdcomm.github.io/BVC/jekyll/update/devops/netdev/appdev/2015/01/19/install-brocade-vyatta-controller.html)                                                                                                                     | complete | [pybvc](https://github.com/jebpublic/pybvc)                  | [pybvcsamples](https://github.com/jebpublic/pybvcsamples)           |
| Brocade Vyatta Controller 1.2.0 | [Upgrade 1.1.1 to 1.2.0](https://www.youtube.com/watch?v=WkFiClu7c_M)                                                                                                                     | complete | [pybvc](https://github.com/jebpublic/pybvc)                  | [pybvcsamples](https://github.com/jebpublic/pybvcsamples)           |
| Mininet                         | [video](http://brcdcomm.github.io/BVC/jekyll/update/devops/netdev/appdev/2015/01/28/install-connect-mininet-to-bvc.html) | complete | [pybvc](https://github.com/jebpublic/pybvc)                  | [pybvcsamples](https://github.com/jebpublic/pybvcsamples)           |
| Brocade Vyatta 5600 vRouter     | coming                                                                                                                   | partial  | [pybvc](https://github.com/jebpublic/pybvc) (partial)        | [pybvcsamples](https://github.com/jebpublic/pybvcsamples) (partial) |
| HP ProCurve/ ProVision 2920                         | [video](https://www.youtube.com/watch?v=_qw--tFSj9E)                                                                                                                     | base   | [pybvc](https://github.com/jebpublic/pybvc) (base)         | [pybvcsamples](https://github.com/jebpublic/pybvcsamples) (base)                   |
| Brocade MLX                        | coming                                                                                                                     | base   | [pybvc](https://github.com/jebpublic/pybvc) (base)         | [pybvcsamples](https://github.com/jebpublic/pybvcsamples) (base)                   |
| Brocade VDX                        | coming                                                                                                                     | base   | [pybvc](https://github.com/jebpublic/pybvc) (base)         | [pybvcsamples](https://github.com/jebpublic/pybvcsamples) (base)                   |
| Brocade ICX                        | coming                                                                                                                     | base   | [pybvc](https://github.com/jebpublic/pybvc) (base)         | [pybvcsamples](https://github.com/jebpublic/pybvcsamples) (base)                   |

#### YANG For RESTCONF Developers
YANG is a definition language that is used by OpenDaylight and Brocade Vyatta Controller to define the external capabilities of all the modules within them.  Therefore, the RESTCONF API is one representation of the underlying YANG definitions.  As a RESTCONF developer you can go pretty far with just understanding the POSTMAN collection and support libraries defined on this page, but if you want a slightly deeper understanding or you wonder how we (or API Explorer) determine the RESTCONF methods then this section will provide you a high level understanding.  For a deeper understanding you will want to go directly to the IETF standards for yang as well as yang-central.org.

* [YANG for RESTCONF Developers video](https://www.youtube.com/watch?v=w8i_5FB-Afo)

Although as a RESTCONF developer you don't strictly need to be a YANG expert, if you wish more detailed information about YANG please check the [wiki page for YANG](https://github.com/BRCDcomm/BVC/wiki/YANG).