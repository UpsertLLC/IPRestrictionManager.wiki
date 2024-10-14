# Prerequisites
Requirements for installation

## Supported Versions
* 12.x
* 13.x
* 14.x

## Supported Editions
* Professional
* Enterprise
* Ultimate

## Supported Databases
* MySQL
* MSSQL
* Oracle
* DB2

## Supported Languages
* English

# Module Loadable Package

## Download

The latest pre-built package can be downloaded from [here](https://upsertconsulting.com/plugins/ip-restriction-manager/).

## Build

To build the installer package, you will need to download the contents of this repository and execute:
```
php build.php
```
Once completed, the installer `*.zip` package will be located under `./builds/` and can be installed using `Admin > Module Loader`

# Installation
Installation instructions for generating and installing a module loadable package.

1. Login to your SugarCRM instance with an administrator account.
2. Navigate to `Admin > Module Loader`
3. Browse to the `Upsert® IP Restriction Manager` package and upload it.
4. Click the Install button for the `Upsert® IP Restriction Manager` package.
5. If you agree to the License Agreement, select ‘Accept’ and click ‘Commit’.

# Upgrading
When upgrading to the latest release, there are several important steps to follow.
1. Make a backup of your SugarCRM filesystem.
2. Make a backup of your SugarCRM database.
3. Follow the uninstallation steps and make sure to select ‘Do Not Remove Tables’ when prompted by the module loader uninstall wizard to remove database tables.
4. Follow the installation steps to install the latest package from this repository.

# Uninstallation
Steps for uninstalling the plugin.

## Through Module Loader
1. Login to your Sugar instance with an administrator account.
2. Navigate to `Admin > Module Loader`
3. Find the `Upsert® IP Restriction Manager` entry in the list of installed plugins and click ‘Uninstall’.
4. a) If you are planning to install an updated package, you will want to select ‘Do Not Remove Tables’. Please note that this is very important. Doing this will leave all relationship, template and backup records intact for when you install the updated package.    
   b) If you are not planning to continue using the `Upsert® IP Restriction Manager` in the future, you will want to select ‘Remove Tables’.
   