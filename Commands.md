# Linux Command
* sudo !!
* ls //list directory **ls [option] [file]**
  - options
    -l(long listing)
    -a(directory including hidden file)
    -R(subdirectories recursively)
    -s(size of file)
    -h(human redable format 4k, 16M, 32Gb etc)

* mkdir xyz && cd $_ //create a folder named xyz and cd in to it
* top // info about task, memory, cpu and swap
* netstat -tupln
* netstat -tupan

# Mac Command
## Package Manager:
### homebrew
### MacPorts

### running apache
* sudo apachectl start
* sudo apachectl stop
* sudo apachectl restart


# Tools
* **htop** : interactive system-monitor process-viewer, **q** for exit
  -  

## Iptables
* Command line firewall utility that uses policy chain to allow or block traffic.
* Comes pre installed on any linux distribution.
* To update or install it **sudo apt-get install iptables**
* Three types of chain: input(behavior for incoming connections), output(), forward
* 


# vi command
* editing read only file- :w !sudo tee %
* find string- :/string
* go to line number- :20
