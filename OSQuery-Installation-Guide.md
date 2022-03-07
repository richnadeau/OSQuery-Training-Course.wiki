## Overview

OSQuery is compatible with Windows, macOS, CentOS, FreeBSD, and almost every Linux OS. This service has no dependencies either making it extremely convenient and easy to install! Below are install guides for different Operating Systems.

### Installation Guide for Debian + Ubuntu Based Systems

Run these following commands as the 'root' user.

```
export OSQUERY_KEY=1484120AC4E9F8A1A577AEEE97A80C63C9D8B80B
apt-key adv --keyserver keyserver.ubuntu.com --recv-keys $OSQUERY_KEY
add-apt-repository 'deb [arch=amd64] https://pkg.osquery.io/deb deb main'
apt-get update
apt-get install osquery
```

You can now test your installation to make sure it works by using the following command to open up the OSQuery CLI

`osqueryi`

![image](https://user-images.githubusercontent.com/54722625/156948724-346f098f-58c1-41cf-a62b-bd470abbdcad.png)

**Hint:** Use control + D to quit out of OSQuery CLI

### Source(s)

https://github.com/OpenSecureCo/Demos/blob/main/Osquery