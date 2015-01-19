### The Yin of YANG

"What's up with YANG" you may be asking yourself? This page will attempt to answer some of your questions about this topic. On this page you will learn about why we needed YANG, what YANG is, and how BVC and ODL use YANG for developing SDN applications.

---
#### Why YANG?
---

Network management and control systems use protocols for exchanging configuration and operational information with network devices. The earliest common protocol was the [Simple Network Management Protocol](http://en.wikipedia.org/wiki/Simple_Network_Management_Protocol) (SNMP), which used a data modeling language called [Structure of Management Information](http://en.wikipedia.org/wiki/Structure_of_Management_Information) (SMI).

As NETCONF became popular as a successor to SNMP, a new data modeling language was needed, one which was updated to today's environment, and which defines aspects of a data model such as APIs to be called (referred to as "RPCs"), and Notifications to be sent (from the data model to subscribers). For these reasons, YANG is the chosen data modeling language for NETCONF.

> **Note:** If you are thinking "SMI is to SNMP as YANG is to NETCONF", you are exactly correct.

However - and this is important - as a language for defining the attributes, APIs, and notifications of a model, YANG is the chosen language for MD-SAL. Applications use YANG to define the RPCs that will become RESTCONF APIs; to specify the information (data) contained in the object being modeled; and to specify any notifications to be sent to interested listeners.

> **Note:** So although YANG has historically been linked to NETCONF, for MD-SAL application development, YANG's use as a modeling language is entirely independent of NETCONF.


---
#### What exactly is YANG?
---

This page is not intended to be a tutorial on YANG, as this is done adequately elsewhere. Below are a few useful links for learning more about the details of YANG:

| YANG Link | Description |
| --- | --- |
| [Yang Central](http://www.yang-central.org/twiki/bin/view/Main/WebHome) | Location for all things related to YANG, including tutorials, documents, examples |
| [NETCONF Central](http://www.netconfcentral.org/) | NETCONF-oriented but with much information about YANG, including RFCs and tutorials |
| [NETCONF-YANG paper](http://www.tail-f.com/wordpress/wp-content/uploads/2013/02/Tail-f-Presentation-Netconf-Yang.pdf) | Tail-F document describing both NETCONF and YANG |

The links above provide good tutorials on YANG and how it is used.

Although this is not a tutorial, a simple YANG definition of DHCP may be helpful here.

> **Note:** The example below is taking from the yang-central web site

```yang
module dhcp {
  namespace "http://example.com/ns/dhcp";
  prefix dhcp;

  import yang-types { prefix yang; }
  import inet-types { prefix inet; }
  import ieee-types { prefix ieee; }
  import interfaces { prefix if; }

  organization "yang-central.org";
  description "Partial data model for DHCP, based on the config of
               the ISC DHCP reference implementation.";

  container dhcp {
    description
      "configuration and operational parameters for a DHCP server.";

    leaf max-lease-time {
      type uint32;
      units seconds;
      default 7200;
    }

    leaf default-lease-time {
      type uint32;
      units seconds;
      must '$this <= ../max-lease-time' {
        error-message
          "The default-lease-time must be less than max-lease-time";
      }
      default 600;
    }

    uses subnet-list;

    container shared-networks {
      list shared-network {
        key name;
        leaf name {
          type string;
        }
        uses subnet-list;
      }
    }
  }

  grouping subnet-list {
    description "A reusable list of subnets";
    list subnet {
      key "network prefix-length";
      leaf network {
        type inet:ip-address;
      }
      leaf prefix-length {
        type uint8 {
          range "0..128";
        }
      }
      container range {
        presence "enables dynamic address assignment";
        leaf dynamic-bootp {
          type empty;
          description
            "Allows BOOTP clients to get addresses in this range";
        }
        leaf low {
          type inet:ip-address;
          mandatory true;
        }
        leaf high {
          type inet:ip-address;
          mandatory true;
        }
      }

      container dhcp-options {
        description "Options in the DHCP protocol";
        container router-list {
          leaf-list router {
            type inet:host;
            ordered-by user;
            reference "RFC 2132, sec. 3.8";
          }
        }
        container domain-list {
          leaf-list domain-name {
            type inet:domain-name;
            reference "RFC 2132, sec. 3.17";
          }
        }
        list custom {
          key option;
          leaf option {
            type uint32;
          }
          choice type {
            leaf ipv4-address {
              type inet:ipv4-address;
            }
            leaf string {
              type string;
            }
          }
        }
      }

      leaf max-lease-time {
        type uint32;
        units seconds;
        default 7200;
      }

      container leases {
        config false;
        description
          "Contains status information about active leases.";
        list lease {
          key address;

          leaf address {
            type inet:ip-address;
          }
          leaf starts {
            type yang:date-and-time;
          }
          leaf ends {
            type yang:date-and-time;
          }
          leaf mac-address {
            type yang:phys-address;
          }
        }
      }

      container interface-filter {
        description
          "The DHCP server will only respond to requests for this
           subnet when they come from one of these interfaces";
        leaf-list interface {
          type keyref {
            path "/if:interfaces/if:interface/if:ifName";
          }
        }
      }
    }
  }
}
```


---
#### How does BVC (and ODL) use YANG?
---

If you are looking for something a little closer to home - home being ODL and the Brocade Vyatta Controller - there are some examples of the use of YANG in defining MD-SAL applications. The following lists the major examples of YANG definitions for MD-SAL applications:

| Application | Description |
| --- | --- |
| [Ping](https://wiki.opendaylight.org/view/Ping) | MD-SAL application to ping a network device |
| [Toaster](https://wiki.opendaylight.org/view/OpenDaylight_Controller:MD-SAL:Toaster_Step-By-Step) | Our old friend the toaster, step-by-step |

If you have been through the page on MD-SAL, you know about the Maven Archetype that can be used to build a skeletal MD-SAL application. When you do this, you will 
---
#### Conclusion
---