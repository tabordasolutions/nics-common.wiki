# OpenAM: Server Configurations

## Prerequisites

* Running OpenAM Enterprise 12.0.4
* A fully-qualified domain name configured to use when referencing the OpenAM server. This guide will use am.nicsdev.tabordasolutions.net

## Initialize OpenAM

Access OpenAM by the FQDN: [am.nicsdev.tabordasolutions.net/openam](http://am.nicsdev.tabordasolutions.net:8080/openam).

You will be presented with a default configuration and a custom configuration option. Choose the default configuration
and select 2 passwords to use. Write them down.

amAdmin/password1

UrlAccessAgent/password2

## Configure OpenAM Web Policy Agent

* Add the agent (webagent/webagent). 
Click Access Control Tab, then click top level realm. Then Click Agents. Click new agent button.
name: webagent
password: webagent
server url: http://www.nicsdev.tabordasolutions.net:8080/openam
agent url: http://www.nicsdev.tabordasolutions.net:8080
click add/create.

* Turn off FQDN check 
* Flip the "Invert Not Enforced URLs" on Application Tab
* Add the following to the "Not Enforced URLs" list, which is now the enforced URLs list: http://www.nicsdev.tabordasolutions.net:8080/em-api

## Configure NICS Group and Admin User
* click subjects tab from main menu and create users

* Good refs in the guides
* nicsadmin/Password#1

## Configure Initial NICS User

* Add user ```tester@tabordasolutions.net``` with password ```password1```