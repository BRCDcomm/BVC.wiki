### Creating SDN Applications for MD-SAL

You may have heard that building MD-SAL applications is a difficult and complicated process. This has certainly been true in the past. However, through the use of helpful functionality such as Maven archetypes, the process has become much simpler. In this page we consider the process that you will undertake in building an MD-SAL application.

---
#### Process Overview
---

At a high level, your development process will resemble what is shown in the figure below.

![development process](https://raw.githubusercontent.com/BRCDcomm/BVC/master/images/dev-cycle.PNG)

As shown in the diagram, the process is as follows:

* **Archetype:** Generate your application using the archetype functionality of Maven. This creates all of the folders, Java files, YANG files, pom.xml files, and feature.xml files that you need in order to build a fully-functional, installable MD-SAL application.

* **Model:** Customize your application by making modifications to your YANG model definition, creating your application's data, RPCs, and notifications. This model (or these models) will be the foundation of your application.
 
* **Code:** Modify your code to implement the appropriate functionality required for your application, based on the model defined in the step above. Much of your code for an MD-SAL application will be auto-generated, but there is still work to be done, as you implement the code which will dictate the unique behavior of your application.

* **Build:** Run "mvn clean install" to build your application, thus pulling together model and code artifacts, and building your application based on the definition of your "feature". The good news is that the archetype will have created most of the functionality required for this "build" step - all you will need to do is run the Maven command listed above.

* **Install:** Install your application into the appropriate location within your controller installation. For the Brocade Vyatta Controller, the installation process involves unzipping the file created by the "build" step above, and placing it into the controller's directory. After which you will run the "install" script to actually install your application into the controller.

* **Test:** Exercise the functionality of your application within the controller, testing to make sure it is working as desired. Testing an SDN application will often require analysis of log files, and/or remote debugging via an Interactive Development Environment such as Eclipse.

* **Repeat:** Return to the "Model" or "Code" steps (or both), and repeat the process above, in order to fix, refine, and improve your application.

We now look at each of these steps in greater detail.

---
#### Archetype
---

An archetype is basically a template following a pattern for building a specific type of project. In our case, we run Maven with the "archetype:generate" _goal_, in order to create a project (or set of projects) according to the archetype parameters we provide.

Note that there are multiple MD-SAL archetypes. Some archetypes are provided for OpenDaylight in general; it is best to consult the ODL wiki pages for possible archetypes that can be used to build sample projects.

Archetypes are also provided by Brocade. These can be referenced for building either a "sample" application, with some of the most important functionality pre-provisioned; or a "basic" application, which is only the bare bones of an MD-SAL project.

An example of running the Brocade "sample" archetype is shown below:

    mvn archetype:generate 
            -DarchetypeGroupId=com.brocade.developer
            -DarchetypeArtifactId=brocade.dev.plugin.ext.archetype.sample.task
            -DarchetypeVersion=1.1.1.100-SNAPSHOT
            -DarchetypeRepository=http://localhost:8081/nexus/content/groups/public/

In the example above the archetype command specifies the Brocade archetype group ID, artifact ID, version, and the location of the repository from which to pull the archetype. As you run through the archetype steps, you will be asked a few questions such as your own group ID, archetype ID, version number, and application name.

> **Note:** In order to access the Brocade repository for building this archetype, you must have a support contract with Brocade. Contact your local Brocade representative or the Brocade developer portal for this information.

The entire archetype process using the Brocade repository, and the files and folders it creates, is shown in the figure below:

![archetype process](https://raw.githubusercontent.com/BRCDcomm/BVC/master/images/archetype-process.PNG)

In order to understand the image, start at the middle in the oval marked "Archetype". Looking above you can see a proxy repository which is set up in order to get access to the Brocade repository. The Archetype will reach out to the Brocade repository through the proxy, in order to pull down the artifacts and instructions required to create your MD-SAL application.

Looking down below the Archetype oval, you see the major folders that are created by the Archetype. These are:

* **features:** In this folder is stored the features.xml file, which will be used by Maven when your application is built. It defines your application (aka "feature"), as well as its dependencies, configuration file location, etc.
* **model:** In this folder is stored the "model" for your application, which is stored in a YANG file. In addition to your model file, the Archetype will build this directory such that it runs the "YANG tools", which will create Java files from the model definitions in the YANG file.
* **provider:** In this folder is stored your application's actual implementation code. You will find a number of auto-generated Java files, but also a special Java package and file where you will modify code and add capabilities to your application.
* **karaf.extenstions:** Into this folder the build process will place the created object code and other application artifacts, which will be used for installing your application into the controller.

With these folders and files created by the Archetype, you can build your application by running "mvn clean install" from the parent folder - the folder directly above "model", "provider", "features", etc. And once the build is complete, you can install your application into the controller. Your new MD-SAL application will even show up in the REST GUI for the controller. Your model will now be operational within MD-SAL. All that is left is to modify the model and the code to customize your application to implement the features and functionality that you desire.

---
#### Model
---

Your YANG model defines the data, RPCs (APIs), and Notifications that your application will implement. The sample YANG model creates a number of items that may be useful for providing patterns that you may want to imitate in the implementation of your application. The following YANG snippet shows a simple implementation of the "whitelist" model, used in a sample application that will be described in detail and available on this wiki.

    container whitelist {
        description "Top-level container for all whitelist objects.";
        list whitelist-entry {
            key "ip-addr";
            leaf ip-addr {
                type inet:ipv4-address;
                description "ipv4 address of an allowed destination";
            }
        } 
    }

> **Note:** We will continue to use this "whitelist" application as a sample for this and future examples.

The YANG "whitelist" model above defines the following data:

* A container representing a "whitelist" object definition.
* A list of "whitelist-entry" types of objects, indexed ("keyed") by the "ip-addr" values.
* A "whitelist-entry" object which contains just one item ("leaf"), which is an IP address.

The following are the general descriptions of the basic YANG items you will run across in your YANG data items:

* **container:** A _container_ is used to enclose an important portion of the model. There can be more than one container in your model. Containers will become Java classes that can be referenced as part of the model.
* **list:** A _list_ is basically an array of some type of object or structure. For example, a list of "persons" might have inner fields for first name, last name, address, phone number, etc. In the example above, the list is a collection of whitelist-entry.
* **leaf:** A _leaf_ is a scalar variable of a particular built-in or derived type.
* **leaf-list:** Another type of list is the more basic _leaf-list_, which is a list of simple leaf nodes.

> **Note:** There are also YANG definitions for RPCs and Notifications. We keep this example short and simple in order to focus on the basics, and to help in getting your MD-SAL application up and running.

##### Communication via the Model

Typical Java applications use various methods for communication between services or components. One common method is to use a Java Message Service (JMS) mechanism, which provides a bus for communication between message producers and message subscribers. Using JMS allows for _loose coupling_ between components in a system.

Another common method may be to use direct Java references provided within your OSGi framework, for invoking methods provided by each service. Components expose their methods for invocation by other components within the framework. Since knowledge of each service and associated methods is required, this is considered a form of _tight coupling_.

MD-SAL provides another mechanism for communicating between services and components in a system, which can be considered _model-based_ communication. In this environment, components communicate through modifications to the model objects stored in the MD-SAL data store. 

The figure below compares these mechanisms:

![model-based communication](https://raw.githubusercontent.com/BRCDcomm/BVC/master/images/model-communication.PNG)

On the left you can see traditional methods for communication between Java components - either direct, or via a JMS bus. On the right you can see model-based communication, where one component or application makes changes to an object in the MD-SAL Data Store, and _listeners_ for model object changes receive notifications when changes have occurred. These listeners then act on the changes to the model.

##### Auto-generated Java code

After your model is defined, and you perform the build operation ("mvn clean install") from the parent directory, you will see that the build process has generated a number of Java packages and files, representing the model you have defined. In the figure below you can see the auto-generated packages, created from the one WhitelistApp YANG file:

![auto-generated packages](https://raw.githubusercontent.com/BRCDcomm/BVC/master/images/model-eclipse-packages.PNG)

> **Note:** In the images above and below, you can see we are displaying the _model_ project, "whitelist.model" in this case, in Eclipse. In the next section we will be examining your code, which will be located in the _provider_ project, "whitelist.provider" in this case.

In the figure below, you can see some of the actual classes created from the items inside the WhitelistApp YANG file. In this case we see classes associated with the "whitelist-entry" definition from our YANG file:

![auto-generated files](https://raw.githubusercontent.com/BRCDcomm/BVC/master/images/model-eclipse-files.PNG)

The point here is that within your "model" project, these MD-SAL build tools automatically generate a significant amount of code for you, based on your model definition.

---
#### Code
---

The code you will be modifying, if using the Brocade Vyatta Controller archetype, will be located in your "provider" project. The following figure shows the "whitelist.provider" project, and the packages it creates:

![provider packages](https://raw.githubusercontent.com/BRCDcomm/BVC/master/images/provider-eclipse-packages.PNG)

There are two packages in the project shown above. One has a name which reflects our example application itself - "com.acme.sdn.training". The other has a very long package name, similar in some ways to the packages we examined in the "Model" section above. These other packages have names that begin with "org.opendaylight.yang.gen...".

> **Note:** In general, **the code you modify will be in your own package**, that is the one with the name that reflects your organization and application. The other packages, starting with "org.opendaylight.yang.gen...", are auto-generated and you can pretty much leave them be.

Details of coding your MD-SAL application, including examples, are provided now and in the future in other wiki pages. However, at a high level, your code will be concerned with implementing the following functions:

* **Data Broker:** The Data Broker provides access to the MD-SAL data store, including reading and writing data, as well as receiving notifications of model changes. Your application will be given a reference to the Data Broker on initialization.

* **RPC Registry:** The RPC Registry is used coordinate RPC calls made by external entities - other applications, users - into your application. You will receive a reference to the RPC Registry on initialization.

* **Notification Service:** The Notification Service is used to generate notifications to listeners who have registered for events related to your application. You will receive a reference to the Notification Service on initialization.

---
#### Build and Install
---

Building and installing your application are pretty straightforward tasks.

##### Build

In order to build your application you run "mvn clean install" from your parent directory:

    ... /whitelist$ mvn clean install

This will build all of the child projects (model and provider folders), and will build your target zip file into the karaf.extensions folder, using information provided in your features folder (features.xml).

> **Note:** Don't be confused by the fact that you are running the Maven "install" goal - while this goal may actually perform an installation in other environments, in our case it is actually just building the zip file mentioned above. The actual installation comes later.

##### Install

The installation process is covered in the quick start guide, but in general the process is as follows:

Change directory into the your karaf.extension "target" directory:

    ... /whitelist$ cd karaf.extension/target

Next you will unzip your application into the controller location:

    ... /karaf.extension/target$ unzip WhitelistApp-1.0-SNAPSHOT.zip -d /opt

This will unzip your target application zip file and place it into the appropriate location in the "/opt/bvc/.extensions" folder. Be clear however that the command above is correct, in that you will specify the destination of the unzip as "/opt". The unzip will correctly place your application artifact into the correct folder.

> **Note:** Make sure you copy the zip file from your "karaf.extension/target" folder. There is another zip file, identically-named, in the "karaf.extension/target/**extensions**" folder. Do not unzip that one.

Next you will change directory to the folder for the controller, "/opt/bvc", and run the install script.

    ... /karaf.extension/target$ cd /opt/bvc
    /opt/bvc$ ./install

> **Note:** Remember to consult the current quick start guide for the specific instructions, as the details above may change from release to release, as modifications and improvements are made to the process.

---
#### Test
---

Testing your application can be done in a number of ways, but two that may be most useful are **logging** and **remote debugging**.

* **Logging:** Standard log messages are placed into the main karaf.log file. This will be the location of your log messages as well, if you use the standard logging mechanism referenced by the archetype-built code. You can either use the "taillog" script, or you can manually perform a "tail -f" on the log file itself, perhaps piping it through grep in order to filter out everything except messages associated with your application.

* **Debugging:** Since your application is running in an OSGi container, you must use remote debugging through an IDE such as Eclipse in order to set breakpoints and examine the operation of your application. 

##### Remote Debugging
In order to set up remote debugging you must first enable debugging by un-commenting the KARAF_DEBUG variable in /opt/bvc/controller/bin/setenv file:

    export KARAF_DEBUG=T # Enable debug mode

Next you must configure your IDE for remote debugging. For example, in Eclipse you would select "Run->Debug Configurations", then on the list on the left right-click on "Remote Java Application", and create a new debug configuration, with the following connection properties:

    Connection Properties:
        Host: localhost
        Port: 5005

The most important item above is to specify the debug port, which for the Brocade Vyatta Controller is 5005. Once this is set up, you will be able to set breakpoints, stop execution, step through code, etc., as you would when debugging a general application.

---
#### Conclusion
---

This has been a lot of information, but it does represent the general process you will go through in developing an MD-SAL application. Basically:

* Creating your initial application is simply a matter of running the archetype, building the application, and installing it into the controller.
* Customizing that initial application into your own SDN MD-SAL application is a process of modifying the model and code as desired, then going through the process of build, install, test, and repeat.

Hopefully this has given your the information and encouragement required to begin creating your own SDN application.

