# IrodsShare API overview

The IrodsShare API is a python API that connects with a postgresql database and provides an access control layer for iRODS that is much more flexible than that provided by native iRODS. It provides mechanisms for managing users, user groups, and resources. 
* A user is typically an iRODS user.
* A user group is what it sounds like: a loosely coupled group of people. Unlike regular iRODS groups, it does not take privilege to create an IrodsShare group, nor to add and remove people from the group. Instead, a simple ownership model for groups allows owners to delegate responsibilities for adding and removing users and generally managing the group. 
* A resource is a resource as defined in HydroShare, including a specific structure for a file bag containing research data. However, IrodsShare does not care about the format of the underlying files being protected. 

Every elementary object, including users, groups, and resources, is identified inside IrodsShare via a 32-bit uuid that refers to a metadata table. 
* users have a login and name, and can be active or inactive
* groups have a name, and can be active or inactive. 
* resources have a title and path (in iRODS), and can be mutable or immutable.

IrodsShare interprets the state of an entity as follows: 
* An *inactive user* cannot access any resources or groups. 
* An *inactive group* does not allow access to resources for its (still active) user members. 
* An *immutable resource* cannot be changed. 

As well, access by each user to each kind of object has a state. 

The states of user access to a resource can be: 
* 'own': owner: can do anything to a resource, including unsharing it or deleting it. 
* 'rw': read-write: can read and update the resource and can share it with users and groups. 
* 'ro': read-only: can read and share the resource. 
* 'ns': read-only without sharing: can read but cannot share the resource with others. 

The states of user access to a group can be: 
* 'own': can do anything, including deleting the group or removing users. 
* 'rw': can invite but not remove users from the group. 
* 'ro': can see members of the group but cannot invite other members into it. 

Resource protections include: 
* privileges granted to specific users: these combine when multiple people grant privileges to the same resource. If one shares a resource as 'rw' and another as 'own', the actual access is 'own'. 
* privileges granted to specific groups: these combine with privileges assigned to users and the most powerful privilege becomes effective. 


 
 