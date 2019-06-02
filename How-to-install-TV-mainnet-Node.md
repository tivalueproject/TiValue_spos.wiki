This page is for mainnet. To install testnet node, please go to [[How to install TV testnet Node]] 

# Install JRE 1.8

Ubuntu users can use the following commands to install JRE.

```
sudo add-apt-repository -y ppa:webupd8team/java
sudo apt-get update
sudo apt-get -y install oracle-java8-installer
```
Now you can check your JRE installation. Run start console and execute command 
```
java -version
```

If you see

```
java version "1.8.0_74"
Java(TM) SE Runtime Environment (build 1.8.0_74-b02)
Java HotSpot(TM) 64-Bit Server VM (build 25.74-b02, mixed mode)
```
then it is good, you can move to the next step!

But if you get an error, then check your installation and try to find some better tutorials in google.

Note. It's necessary to install Oracle JRE 8 with 64-bit version.

# Installation from deb package

## Installation from Systemd deb package
You should use the deb with Systemd if you have an operating system **Ubuntu >= 15.04** or **latest Debian releases**.

Just download latest tv deb and install it with 

```
sudo dpkg -i tv*.deb
```

Now it's time to check your tv config! It's embedded into the deb package and unpacked to /usr/share/tv/conf/tv.conf and symlinked to /etc/tv/tv.conf. Please read [[TV Mainnet Node Configuration File]] and edit tv config with caution.

Systemd users can start the node with 

```
sudo systemctl start tv.service 
```
 
 and enable autoload on start with 
 
```
sudo systemctl enable tv.service
```

Systemd users can find tv app logs in journald storage like that 

```
journalctl -u tv.service -f
```
You can read about journald tips here.

Default tv directory (for wallet, blockchain and other node files) is /var/lib/tv/.tv/. If you want to change tv directory, you should change **directory** in /etc/tv/tv.conf 

```
sudo vi /etc/tv/tv.conf
```
```
vsys {
  directory = <set to your path>
  logging-level = DEBUG
  ...
```

# Installation for advanced users
Download or build latest version of `tv.jar` and required configuration file for mainnet to any folder, for example `/opt/tv`.

Check out the configuration file, it is very important!!! On this depends the safety of your wallet and money.

Just open it via your favorite text editor, read the documentation of the configuration file.

Then start console, navigate to the folder with the jar file with the command 
```
cd /opt/tv
```
and start tv node with command 
```
java -jar tv.jar tv-config.conf
```
Now you can write a script to run every node, which you like and use it! I hope it's worth it!