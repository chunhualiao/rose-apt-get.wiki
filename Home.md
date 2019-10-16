Welcome to the rose-apt-get wiki!

# New Package for Ubuntu 18

Instructions at: 
* https://github.com/rose-compiler/rose/wiki/Install-Using-apt-get

# Old experimental package for Ubuntu 16

```
sudo add-apt-repository ppa:liaoch/rose
sudo apt-get update
sudo apt-get install rose
```

# Some notes

Sample package control data used by Chrome browser's debian package. Many pre and post scripting to do various things to support the installation. 
* [[sample:control|control]]: specify dependencies etc
* [[sample:postinst|postinst]]: things to do after installation
* [[sample:postrim|postrm]]: things to do after uninstalling
* [[sample:prerm|prerm]]: things to do before uninstalling