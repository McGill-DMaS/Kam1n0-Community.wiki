#Installation

The current distribution of Kam1n0 plugin for IDA-Pro is bundled with a local Kam1n0 engine. In order to have it working properly, you need the following dependencies:

* [Required] The latest 8.x JRE/JDK distribution from [Oracle](http://www.oracle.com/technetwork/java/javase/downloads/index.html) (x64/x86).
* [Required] The latest version of IDA Pro with the python plugin [idapython](https://code.google.com/p/idapython/) plugin installed. The python plugin and runtime should have already been shipped with IDA-Pro. Re-install IDA-Pro if necessary. 

It is pretty simple to install. Download the latest ```.msi``` installation file for Windows at our [release page](https://github.com/steven-hh-ding/Kam1n0-Plugin-IDA-Pro/releases). Follow the instructions to install the plugin and runtime. Please note that the plugin has to be installed at the IDA-Pro plugins directory which is located at ```$IDA_PRO_PATH$/plugins```. The installer will validate the path. 

#Where Kam1n0 engine stores your data
At the end of installation, the installer will ask you to select the path to store local data. All the data and log files will be stored there. Also it creates a folder ```~/Kam1n0/``` to store plugin data and errors.




