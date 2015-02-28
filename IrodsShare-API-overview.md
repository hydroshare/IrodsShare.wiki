# IrodsShare API overview

The IrodsShare API is a python API that connects with a postgresql database and provides an access control layer for iRODS that is much more flexible than that provided by native iRODS. It provides mechanisms for managing users, user groups, and resources. 
* A user is typically an iRODS user.
* A user group is what it sounds like: a loosely coupled group of people. Unlike regular iRODS groups, it does not take privilege to create an IrodsShare group. 
* A resource is a resource as defined in HydroShare, including a specific structure for a file bag containing research data. However, IrodsShare does not care about the format of the underlying files being protected. 

Every elementary object, including users, groups, and resources, is identified inside IrodsShare via a 32-bit uuid that refers to a metadata table. 
* users have a login and name, and can be active or inactive
* groups have a name, and can be active or inactive. 
* resources have a title and path (in iRODS), and can be mutable or immutable.

IrodsShare interprets the state of an entity as follows: 
* an inactive user cannot access any resources or groups. 
* an inactive group does not allow access to resources for its members. 
* an immutable resource cannot be changed. 
 
 