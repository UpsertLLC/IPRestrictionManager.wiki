Documentation on the use and administration of ip restrictions.

## Access
The Upsert® IP Restriction Module is only accessible to system administrators. An administrator can navigate to the module in two different ways.
1. Navigating directly to `/#upsert_IPRestrictions` in your browser
2. Navigating to `Admin > Upsert® IP Restriction Manager > IP Restrictions`

## Administering
To create a restriction, you will need to click “Create” from the IP Restrictions module submenu tabs. When restriction caching is enabled, new restrictions will take effect when users authenticate. Otherwise, restrictions will take effect when a user navigates, refreshes, or authenticates.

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

## Logging

By default, the system is set to log login failures blocked by IP restrictions. To review these logs, you can:

1. Navigate directly to `/#upsert_IPRestrictionLogs` in your browser.
2. Navigate to `Admin > Upsert® IP Restriction Manager > IP Restriction Logs`