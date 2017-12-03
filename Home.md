Dreamhost-Dynamic-DNS-Updater
=============================

This project is to build a small Windows Service that will update Dreamhost's DNS entries to point to your home machine.

## Building ##

The project is built using C# in Visual Studio 2012. You can also build the project using `msbuild` via the `build.cmd` script in the root of the project.

Simple logging is doing via NLog to `Logging.log` where the executable is run, but can be configured via *NLog.config*.

## Installation ##

After the project is built, add your DreamHost API key and host information into the Service/App.config file.

    <add key="API_Key" value="XXXXXXXXXXXX" />
    <add key="DH_User" value="" /> <!-- This is no longer used -->
    <add key="HostnameCSV" value="host.example.com" />

Run `install.cmd` from the root of the directory from the command line to install the Windows Service.

## Uninstalling ##

To remove the service once it has been installed or if the API key or hostname changes, run `sc.exe delete DreamHostDynamicDNSUpdater` from the command prompt with administrator privileges.

## Notes ##

Currently, there is no real exception handling in place and the log configuration is the only real output of the service.

## Pre-Built Binary ##

Here is a link to a pre-built binary from my local machine. Your mileage my vary. 

[v0.0.1](wiki/v0.0.1.zip)