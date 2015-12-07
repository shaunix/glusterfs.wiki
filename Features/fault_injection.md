Feature
-------

Add fault injection capabilities to gluster.

Summary
-------

This feature adds white and grey box support for testing rare events unlikely to happen on their own.

Owners
------

Krishnan Parthasarathi<kparthas@redhat.com>

Shyamsundar Ranganathan<srangana@redhat.com>

Dan Lambright <dlambrig@redhat.com>

Atin Mukherjee <amukherj@redhat.com>

Current status
--------------

In Design

Detailed description
--------------------

The mechanisms are for forcing errors or unusual circumstances to happen. This may be done in two ways.

The first "white box" way is to force conditionals within the code to be entered. Each point in the code where such a conditional has been instrumented is given a unique identifier. To enable the fault, the identifier is used. When the program counter reaches the conditional, it will be entered if the fault has been enabled.

The second "grey box" way is to insert faults at the level of the translator (as opposed to a line of code). A new translator is built that would learn state transitions and modify them in order to force unusual circumstances to occur which can be tested.

Benefits to glusterfs
---------------------

Increase code coverage.

Scope
-----

### Nature of proposed change

### Implications on manageability

A mechanism to enable/disable faults while gluster is running shall be introduced.

### Implications on presentation layer

### Implications on persistence layer

### Implications on 'GlusterFS' backend

### Modification to GlusterFS metadata

### Implications on 'glusterd'

How to test
-----------

User experience
---------------

Dependencies
------------

Documentation
-------------

Status
------

Comments and discussion
-----------------------
