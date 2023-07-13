Documentation on the use and administration of ip restrictions.

## Configuration

To configure the Upsert® IP Restriction Manager, navigating to `Admin > Upsert® IP Restriction Manager > Configuration Settings`. 

### Status

Type: Dropdown

Determines whether the IP Restriction Manager is enabled or not. When disabled, all restrictions are disabled in the application.

### Cache Restrictions

Type: Dropdown

Determines whether to cache each users ip restrictions. When enabled, changes to a users restrictions will only take effect when they reauthenticate.

### Allow Local Access

Type: Dropdown

Determines whether users on the localhost of the applications server can access the plugin. This is beneficial for On-Site instances if troubleshooting is needed.

### Log Level

Type: Dropdown

The log levels to store. This is used to track user logins and troubleshooting ip restrictions. The recommended value is "Failure".

### Allow SugarCRM Support Access

Type: Dropdown

Determines whether the SugarCRM Support users are excluded from IP restrictions.

### Globally Allowed IPs

Type: List

List of IPs that all users are allowed to login from. By default, allows SugarCloud IPs access: 54.153.90.191/32, 54.153.90.96/32.

## Accessing IP Restrictions

The Upsert® IP Restriction Manager is only accessible to system administrators. An administrator can navigate to the module in two different ways.
1. Navigating directly to `/#upsert_IPRestrictions` in your browser
2. Navigating to `Admin > Upsert® IP Restriction Manager > IP Restrictions`

## Administering IP Restrictions
To create a restriction, you will need to click “Create” from the IP Restrictions module submenu tab. When restriction caching is enabled, new restrictions will take effect when users authenticate. Otherwise, restrictions will take effect when a user navigates, refreshes, or authenticates.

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