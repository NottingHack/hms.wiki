The current permissions/authorization system in HMS needs to be thrown away and completely replaced, below I shall detail the horros of the current system: 

### Currently

A member can belong to one or more groups, permissions are based on groups (e.g. all members in group X can do feature Y) but this association only exists in code (and is thus restrictive, bug-prone, and possibly incorrect since which groups can do what is decided at coding time usually with no discussion etc.). Because multiple groups share permissions, the current system requires a large amout of 'if member is in group X or member is in group Y' checks that get very complex and are prone to copy/paste errors. The current system also makes changing permissions a code change (that is quite likely to introduce a bug).

These are all very obviously wrong things with the current implementation, however there lurks a deeper evil which is relatively unknown. There is a system in HMS where you can add potential links to display to the user, these links will only be displayed if the user is authorized to perform the action, this is a nice feature to have, however in order to facilitate it the NavComponent has to check with the AuthUtilComponent to see if the user is allowed to perform the action. Becuase there is no database-backed list of what permissions a user has and what permissions an action requires the AuthUtilComponent has to ask the controller for the action (via the isAuthorizzed method), this can require constructing a new controller in what could be charitibly described as an 'un-supported' way (and would actually be described as a dirty hack).

An extra annoyanc eof this method is that there needs to be multiple tests to check that you can perform an action as a user from each of the groups that is able to do so (e.g. if an action can be performed by both members in the Full Access group and by members in the Member Admin group, you need to have 2 times the number of tests for that action, to check that one group has not been missed in some cases).

### The Ideal System

A proper system for this would be permission based.

Permissions would be defined in code in such a way that a permissions table could be automatically generated (should be pretty simple to add to the 'setup' process), permissions are matched to groups by way of database associations. When a user logs in the session will store a list of all the permissions they have based on the groups they belong to (possibly the session, need to check how secure this is). It then becoms trivial to check if a user has a permission set (and no controllers will need to be constructed to do so).

The only unresolved issue with this potential implementation is the nice behaviour of the NavComponent being able to tell if a user is able to perform a request and if not not to add the link. There is a posibility to use ACO/ARO (a database that specifies a list of requests and which users can perform them) but this has issues with granularity, as by defautl it only goes down to the method onthe controller level, so it makes it impossible to do things like have a view method that only lets non-admins view their own profile (as this would need to be constrained on the argument passed into the function).

It may be possible to resolve this for having different methods (and requests) for view-own and view-other but this seems to get complex pretty quickly and poses issues with which link should be presented to the user (in some pages you'd want to fall-back to the view-own if view-other were not availible, but sometimes you'd want to display nothing).

It may be possible to use the ACO/ARO approach down to the controller action level and then manually check the permissions after that, but then there seems to be no way to check if a user is able to perform a request without trying it, which defeats the point of the NavComponent.