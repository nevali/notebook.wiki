# Introduction

_PROJEKT-30_, so named because in the sequential numbering of "projects" allocated disk space on my NAS it was the 30th in the list, is a project intended to answer the following question:

Given that [inexpensive mini-ITX motherboards](https://deskpi.com/products/deskpi-super6c-raspberry-pi-cm4-cluster-mini-itx-board-6-rpi-cm4-supported) which can house six also inexpensive (at the time) but moderately powerful compute modules have been available for some time (and I have several of them), and each of which can have SSDs or external GPUs or other PCI-Express devices attached to it, what would the operating system need to be that allowed you to most effectively use that as _a computer_? People have been building all kinds of SBC-based clusters over the last fewer years, but they almost exclusively act as a set of distinct autonomous nodes.

And more generally: what kind of operating system scales from smartphones to supercomputers? Yes, Linux can. NetBSD probably can too. But if your "computer" is a fleet of nodes, some of which exist for a _purpose_ whilst others might be more generally-available for whatever crunching you might want to do, then your average Linux distribution, or the BSDs, or even Windows for that matter, is only ever going to provide you the most basic of foundations on which you will need to add a great deal to find usefulness.

The concept of treating six (or a hundred, or a thousand…) distinct computers as "a computer" might seem a bit alien, but it's certainly not new. Supercomputers are exactly this: often there'll be different classes of node, with some designs having those performing the actual compute running some highly-specialised stripped-back OS that can only be communicated with in any form by special control nodes. Supercomputers don't make any effort to hide their composition—indeed typically they're boasted about!—mainly because each one is a bespoke design and build costing millions (if not more).

Mainframes, however, are more interesting. When you learn about mainframes, you hear lots of talk of how clever they are at "offloading" work to specialist "processors". Do you know what another word for "processor" is? Computer. A mainframe is a baby supercomputer in a trenchcoat, with slightly different—but certainly overlapping—design goals. Whilst a supercomputer maximises having lots and lots of the same kind of compute node, plumbed together with connectivity technologies you're familiar with, mainframes have a relatively small number of nodes, each optimised for a specific kind of task, duplicated for redundancy, and plumbed together with PCI-Express and proprietary IBM tech. And most importantly: running an operating system that makes it all look like it's one big computer, by virtue of clever abstractions and smart design and not really giving you the opportunity to peek behind the curtain.

And those abstractions are not to be understated. For example, the success of AWS rests almost entirely on coming up with monetisable abstractions that fill a need: whether you lean towards buy or build, they aim to have a product for you.

And so this leads to question: what do the abstractions need to be over a _[heterogenous](https://en.wikipedia.org/wiki/Homogeneity_and_heterogeneity)_ compute cluster that would allow the system to ferry work around to maximise efficient use of resources, taking into account the topology of the system as a whole, but also allow applications (i.e., that work) to scale based upon what's available, whether that's over one, ten, or many many nodes.

For example: POSIX doesn't specify, and the libc implementations don't provide, a standard way of detecting that you're in a multiprocessing environment so that you can tailor your behaviour accordingly. You need an MPI implementation, and although there might be a common API, you'll probably need to build against the actual implementation you're using, which is going to be dependent upon various factors, and is the sort of thing that gets decided when designing a supercomputer (even a little one).

Meanwhile, [hwloc](https://www.open-mpi.org/projects/hwloc/) is a widely-used way of gathering and expressing topology information, but it doesn't extend to all of the nodes in a cluster, and is of course completely distinct from any APIs you might need to _use_ those resources.

Finally, things like security/auth and file sharing are all a bit of a pain to set up on any open source cluster, with even the quick and dirty route having _some_ degree of overheads, whilst package management and updates are whole a barrel of laughs on their own.

# Object model

Rather than adopt a standard libc with procedural API along traditional lines, PROJEKT-30 explores the feasibility of implementing a general-purpose runtime library (equivalent to a libc or libSystem) with strong binary-compatibility guarantees, callable from a range of languages, *but* which represents the runtime environment and system services as a coherent, well-designed suite of objects with properties and methods.

Leveraging [COM](https://en.wikipedia.org/wiki/Component_Object_Model) to enforce binary compatibility and enable intra-language OOP, the object model has been approached by considering the runtime environment (in other words, abstractions of process, user, and system state, available services, capabilities, device access, and so on) as a kind of _interactive knowledge graph_.

For example, code executing in a process can obtain an _interface pointer_ for an object representing the current thread. In low-level terms, this is just a reference-counted pointer to a structure containing function pointers whose signatures are known in advance. In high-level terms, this is a node in a graph with properties and methods and relationships: the thread is part of a process, the process has an owning user and group; it's executing on a node, the node has a CPU, and perhaps a PCI bus with a switch a pair of GPUs, as well as a USB bus connected to a USB hub, into which a variety of devices could be connected; the node, which has a designated role, is part of a logical system, and the system is part of a constellation of systems which share resources. Another instance of the same code could find itself on a "single-node system" which is just a virtual machine on some hyperscaler's cloud compute.

If we simply wanted to capture the state of all of these things, it would be a great deal of effort, but we could come up with some JSON or XML or RDF schema to do so.

Instead, the goal is a set of class definitions which:—

* Define the properties, as well as class and instance methods of the class
* Specify the URI, OID, and UUIDs of the classes, or allow them to be reliably derived
* Can be represented as COM IDL definitions — i.e. a set of APIs which can be accessed from everything from C to Rust to Node to Python
* Can also be represented (where meaningful) as: LDAP schema, JSON, XML, and RDF - i.e. a set of serialisations
* Build on existing schema/specifications where possible; for example, X.500 and LDAP provide a lot of widely-used class definitions for 'enterprise objects' including things like user accounts, groups, buildings, printers, organisations and departments, ePKI entities; lstopo defines a widely-used XML schema for an individual node's topology (again, a graph)

A minimal COM runtime gets bundled up with a core set of language-neutral implementations for fundamental types (strings, UUIDs, dictionaries, lists, etc.) — this is essentially a set of _client_ code, which gets coupled with an implementation of the classes (the "_server_", although that doesn't mean 'in a separate process' or 'on a separate host' except when it's useful to do so) to form the standard userspace APIs for the platform. Whilst the underlying implementations for different functional areas would be vastly different to one another, a strong object model design would allow for every part of a computer system to be addressable, and so _tangible_, to both high- and low-level code to a broadly equivalent degree.

# Some old notes

* We create a model which defines every type of entity within our system: threads and processes, peripherals, networks, users, permissions, and so on, their properties, and their relationships, and to an extent their expected behaviours (although that’s really anticipating an implementation rather than part of the model per se and could be stripped out). Terminology here may not be what you expect, simply because we can’t (sensibly) use the same name for two different things within a single model.
* The base class is the **Object**, it exists just so there’s a common ancestor to everything to attach universal properties and behaviours to (it’s abstract)
	* A key subclass is the **Container**, which has other **Objects** as its _contents_ (a container-contained relationship is just one of many kinds of relationship that objects can have, but defining this one upfront is useful because it’s general purpose).
	* I’m not going to detail all the rest of the class hierarchy, or necessarily specify here which things are derived from what, but i’ll give a rundown of some more key entities
	* A **Realm** is a security domain, it can contain anything, but specifically has its own **Permissions**, **Roles**, and **Security Principals** that apply to its own management and all of the resources it contains
		* A **Role** is a defined set of **Permissions**
		* **Security Principals** may be ordinary **User Accounts**, **Service Accounts**, **Groups**, or **Role Instances**
			* A **Role Instance** is an assumable **Role** associated with a parent **Security Principal**
				* (For example, in Kerberos V syntax, max/diradmin@MYREALM is a Role Instance of the diradmin Role whose parent principal is max@MYREALM)
		* In an enterprise directory service, a **Realm** would typically be the object at the base DN; you might expect to find a global contact list, shared **Printers** and **Volumes**, information about other corporate **Devices**, network **Services**, and so on.
		* **Realms** can contain other **Realms**; this implies that a specific **Permission** is available in the parent Realm which allows administrative access to the child.
		* Realms can contain **Environments**, **Zones**, and **Sites**, which are three orthogonal ways of organising resources within a **Realm** (orthogonal but may of course be arranged according to common criteria)
	* A **Device** is some kind of electronic device: smartphones, TVs, printers, NASes, mice, laptops, blades, Raspberry Pis, Yubikeys, thermostats, etc.
		* There are a limited number of common properties for a **Device**, mainly related to identification and asset management (manufacturer, model, serial number, etc.)
		* A **Network Device** is a subclass of **Device** that has some kind of connectivity
			* A **Node** is a type of **Network Device** which represents a (manageable) compute device
				* A **Node** has _resources_, in the form of **Busses**, **Peripherals**, **Pools**, and **Volumes**
					* A **Bus** is a means of attaching **Peripherals** (and other **Busses**) to a **Node** (e.g., USB, SCSI, PCI)
					* A **Peripheral** is a device that attaches to a **Bus** (or directly to a **Node**) and provides some capabilities to the **Node** that can be mediated by the operating system
						* a **Processor** is a peripheral that executes a program provided to it, typically returning a result
						* a **Disk** is a Peripheral that provides random-access block storage
							* a **Slice** is a logical section of a **Disk** (defined by a partition table)
					* A **Pool** is a made of up one or more **Disks** and **Slices**
					* A **Volume** is a logical partition within a **Pool** available for user-mode file storage
					* **Nodes** may be grouped together into **Units**
						* A Unit is way of logically grouping Nodes which are physically packaged together, such as blades in an enclosure, not an autonomous entity
					* **Nodes** execute **Jobs**
						* A **Job** may be manually-triggered, provide a service on an on-going basis, or be an event-driven pipeline
						* A **Job** is a directed acyclic graph of **Tasks**, some of which may be designated as _targets_
							* **Tasks** may depend upon the successful start or the successful completion of one another
							* When a **Job** executes a **Task**, it does so within a **Partition**, which has resources allocated to it
								* A **Partition** will typically be instantiated from an OCI-compliant container image specified in the **Task** definition (overridden in the **Job** definition)
								* Within a **Partition** executes one or more **Processes**
									* Within a **Process** executes one or more **Threads**; the initial **Thread** is the **Main Thread** for the process
								* Unless a **Partition** was _signed_ by a specific known authority, it can’t contain native code
									* Generally only system-provided subsystems would ship native code
									* User code is expected to be WASM, but executables will be AOT-compiled
						* An on-going **Job** that provides system service is a **Subsystem**
							* A **Subsystem** that provides facilities to instantiate **Partitions** to support different operating environments is a **Personality**
					* A **Node** may be a member of a **Cluster**
						* if a **Unit** is added to a **Cluster** then it’s exactly the same as adding all of the **Nodes** within that **Unit** to the **Cluster** individually
				* A **Node** is a member of a **Realm** (if a **Node** is a member of a **Cluster** then the **Cluster** is the **Realm** member instead)
				* Sub-classes of **Node** represent special-purpose compute devices, which become especially relevant within the context of a **Cluster**
		* A **Cluster** is a set of **Nodes** which are managed and operated together
			* The **Nodes** within a **Cluster** coordinate and share their resources
			* The model places no constraints on the form (or bandwidth, or latency) of the interconnect between **Nodes**
			* A **Cluster** is a member of a **Realm** (because all resources on all of the **Nodes** in a **Cluster** are managed by the **Cluster**, this means the **Nodes** are intrinsically also members of that **Realm**).
			* When a **Node** is a member of a **Cluster**, it doesn’t execute **Jobs** directly: rather, the **Cluster** executes the jobs, using resources from one or more **Nodes** to do so (in other words, a clustered **Node** only executes **Jobs** under the direction of the **Cluster** itself).
			* A **Coordinator** is a type of **Node** within a **Cluster** that’s responsible for coordinating **Jobs** and resources.
				* A cluster with more than one **Coordinator** may operate in a high-availability configuration.
* We express this model as RDF/OWL, XSD, and JSON Schema, which defines a set of data interchange formats.
	* This means that, whether you’re talking about a user account or a Bluetooth keyboard or a thread that just crashed, there’s a common vocabulary for describing those properties defined by this model for each in any of JSON, XML, or an RDF serialisation
* We express the model as LDAP schema and a SNMP MIB, for persistent state management and transient state observation.
	* Clearly, being able to describe a running thread is not useful in an LDAP directory service, and being able to describe the existence of a certificate authority in an SNMP response has limited value, but it’s not necessary to aim for complete equivalence in every expression of the model, 
* At this point, if we do nothing else, it would be possible to use this model to describe a real enterprise, or part of one, or to import the schema into an LDAP directory server and use its classes to run a single sign-on system.
* We also express the model as IDL. Specifically, COM IDL.
	* COM gets a bed reputation, some of it justifiably, but at its heart, it’s a polymorphic reference counted object-oriented binary interface, and that’s kinda handy, and indeed nobody _else_ has come up with one since. Just look at the fun people have linking C++ libraries. In contrast: you define an API in terms of COM IDL, you are also defining an ABI, one which most languages have the ability to generate calls to.
	* Because we’ve generated data interchange formats and a programming interface from the same source, we can also auto-generate deserialisation implementations of the classes whose instances which conform to the ABI, and which are initialised based on the contents of some JSON, or by parsing the response to an LDAP query.
* Okay, now we have a way to represent information about our system, an API that defines what those entities look like as objects in various programming languages, _and_ the ability to create instances of those objects at will. But none of it _does_ anything. Fundamentally the only _implementation_ here so far is that hooked into the deserialisation code: you can create an object representing a **Thread** but it wouldn’t actually create a new thread of execution.
	* The next step is therefore to create real implementations of the lower-level entities from the model: 
		* Specifically, implementations of those entities which map to things your kernel (whatever kernel, but let’s assume Linux for the sake of argument) knows about. In other words, the classes that will let you obtain a Thread instance representing the current execution thread, or a Bus instance representing the USB bus.
		* On top of all of this you want to layer in some generic constructor/factory invocation code, registration hooks, that sort of thing, general object infrastructure.
		* These objects are **the** API to the system. User code begins by obtaining the instance for the current thread and working its way out from there. I/O is performed by obtaining reader and writer interfaces (respectively) and calling the relevant methods. Diagnostic logging is provided by an interface you can obtain from the process. This can all coexist with POSIX (macOS-style) if you want, or you can build POSIX APIs on top of it.
			* You can implement (big) _parts_ of this on top of a POSIX system, but some of it really needs kernel-level support to be done properly, and you definitely want kernel support for cross-process method calls on performance grounds (Mach IPCs would be fine with a bit of crowbarring of semantics).
			* The easiest way to do this is via a single objcall trap that takes an object descriptor, method index, and parameters which finds the right interface pointer in the process’ list of open objects and performs an indirect call on the appropriate method
			* This is a slow but reliable path, basically marshalling object calls across a syscall (or ioctl) boundary
			* For more fun, you can borrow the Linux vdso method and map some pages into userspace pretending to be .so (.dylib) loaded into every process; you can then use that to provide fast-path implementations of method trampolines for particular interfaces, and work with the user-space code to ensure the right method pointers point to the fast path when available
		* (Mutable) interfaces to objects are always _live_: you have a mutable **Process** object? then you can call its _kill_ method (it doesn’t mean the operation will succeed, but it will do what you’d expect); there’s no such thing as "saving changes" as an explicit operation, that becomes an implementation detail; optimisation hints are orthogonal to checkpointing, and the extent to which changes are saved _reliably_ depends on clustering/HA, etc.
		* In other words, if an object is supposed to be persistent, it persists.
	* And then, to turn this into an Actual Operating System, you’ll need to fill in the blanks in these various bits of implementation so that things like job coordination across a cluster actually works and isn’t just a bit of useless inert data generated by some code. And you need all the objects to exist within a common namespace so that user code can find them and manipulate them and so on. And then you need to build some standard subsystems. And make clustering work. And and and
* On top of all of this we need a user interface, and we’ll start with the humble command-line, because they remain very useful things for many users.
	* _Let’s preface this by saying that i’ve used Unix command-lines, in both Bourne- and C-shell flavours, continuously since about 1994 on platforms you’ve heard of and some you probably haven’t, and i am generally a fan._
	* An interactive session is just a specialised **Job** executing a command interpreter, with a particular (virtual) terminal device attached to it
		* Given this, `screen`-like capabilities ought to be the norm
	* On many systems, the primary role of the command-line is to find an executable to hand the parameters, modulo expansion, off to ASAP; the interface is simple and elegant and flexible, but consistency exists solely through convention at the executable end of the chain. This is useful especially for engineers and sysadmins, but doesn’t make a system remotely easy to use.
	* And, we are in a very object-oriented environment: we have lots of noun-shaped polymorphic entities which conform to a very strictly-defined ABI, exposed in a common namespace so as to be manipulable by user code.
	* Instead of defining our command-line in terms of executables that have a direct 1:1 mapping to commands, with most further syntax being their responsibility, we define ours in terms of _verbs_ that may be performed on different kinds of object, with a common syntax framework to deal with options, qualifiers, and so on.
		* The basic syntax is somewhat reminiscent of SQL (or perhaps even BASIC in places), taking the form :verb [:qualifiers…] :noun [:specifiers…], where :verb is what you’d tend to think of as an English-like command
			* verbs (commands) and qualifiers are case-insensitive but are written in all-caps to call them out as a literal thing
			* examples of verbs: SHOW, CREATE, DISPLAY, PLAY, START, DELETE, COPY, SET, EXECUTE
			* nouns may be an object path/URL, or a well-known name, which will be context-dependent 
				* a qualifier may be used to avoid ambiguity when referring to objects:
					* DELETE USER "max" will fail if the object "max" isn’t a user
				* some commands will require the qualifier if the kind of object can’t be determined without it, for example CREATE
			* The set of available commands is taken as being the combined set of _all_ available verbs that can be performed, but there’s no requirement that the same verb for two different types of object (as specified in terms of a COM interface ID) shares an implementation.
			* a limited number of built-in verbs such as SHOW and SET allow examination manipulation of the command environment itself, but these verbs aren’t restricted to operating only on those built-in objects
	* The aim is that the _entirety_ of this system (up to and including the **Realm**) can be traversed and managed through this command-line interface. Most of this is in turn a set of fairly thin wrappers around the COM interfaces provided by the objects. A combination of bundled config, logic in the command-line environment, and startup code conspire to ensure that when you type a command, the code that implements that command can with minimal effort retrieve the object you specified, check it’s of the correct type, and obtain a suitable interface pointer with which to do stuff.
		* Because COM interfaces are language-agnostic, you should be able to do this in whatever language you like: Rust, Python, Go, Ada, Pascal, C…
		* This also means the capability to generate machine-readable output from most commands comes at a very low cost (all of the objects are trivial to export as JSON, XML, RDF...)
	* The CREATE command creates new objects, doing so from _templates_ using a standard interface.
		* This means that, for example, creating a new Job from a docker-compose.yaml file on a cluster is a trivial one-liner: CREATE JOB "test" FROM "docker-compose.yaml" (and you can then START JOB "test" and MONITOR JOB "test")
	* Where the terminal supports it, the command-line interface should syntax/problem highlight as you type.