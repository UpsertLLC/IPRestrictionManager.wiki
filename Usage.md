# Using the Module
Documentation on the use and administration of ip restrictions.

## Navigating to the IP Restriction Manager
The Ip Restriction Module is only accessible to system administrators. An administrator can navigate to the module in two different ways.
1. Navigating directly to `/#IRM_IPRestrictionManager` in the browsers url
2. Navigating to `Admin > IP Restriction Management`

## Administering IP Restrictions
To create a restriction, you will need to click “Create” from the IP Restriction Modules submenu tabs. New restrictions will be in effect when current users refresh the browser or reauthenticate.

The fields presented on the quick create are outlines below:

### IP Range 
Type: Text

The IP restrictions you would like to implement. Valid restriction types are:
* Specific IP format: 1.2.3.4
* Wildcard format: 1.2.3.*
   * you may use `*` or `*.*.*.*` to signify any ip address
* CIDR format: 1.2.3/24  OR  1.2.3.4/255.255.255.0
* Start-End IP format: 1.2.3.4-1.2.3.5 

### Status
Type: Dropdown

Whether or not the restriction is enabled/disabled. If the status is ‘Disabled’, the restriction will not be in effect.

### Platforms
Type: Multi-Select

The allowed platforms a user can access.

### Description
Type: Text

A description of the restriction for administrative use.