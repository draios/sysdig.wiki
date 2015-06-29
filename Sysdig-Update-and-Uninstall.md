![](https://ga-beacon.appspot.com/UA-40398182-5/sysdig/Sysdig-Update-and-Uninstall?pixel)

##Update

Updates are installed as part of the normal system updates available with _apt-get_ and _yum_. If you want to force an update here are the instructions for the various distributions.

**Debian, Ubuntu**
```
apt-get update  
apt-get -y install sysdig
```

**CentOS, RHEL, Fedora, Amazon Linux**
```
yum clean expire-cache
yum -y install sysdig
```

**OSX**
```
brew upgrade sysdig
```

##Uninstallation

Here are the instructions for the various distributions.

**Debian, Ubuntu**
```
apt-get remove sysdig
```

**CentOS, RHEL, Fedora, Amazon Linux**
```
yum erase sysdig
```