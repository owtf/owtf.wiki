## Installation

OWASP OWTF should work on most linux distros and linux derivatives. There are a few ways to install it, these are explained below.

### Option 0) Kali Linux Installation

NOTE: This assumes you have already installed [Kali Linux](http://www.kali.org/downloads/)

```
cd /root
git clone https://github.com/7a/owtf.git
```
Visit this [link](https://github.com/7a/owtf/wiki/Updates-&-Maintainance), if you are planning to use stable versions of OWTF
```
cd /root/owtf/install
./kali_install.sh
```

### Option 1) BackTrack Installation
A Linux distribution with most security tools like [Backtrack](http://www.backtrack-linux.org/) makes the OWTF installation easier:

```
apt-get install owtf
cd /pentest/web/owtf/tools
./bt5_install.sh
cd /pentest/web/owtf/install
./install.sh
```

### Option 2) Manual Installation

Step 1 – Go to http://owtf.org - redirects to OWASP Project page

Step 2 – Click on Download OWASP OWTF or [here](https://github.com/7a/owtf/tree/master/releases)

Step 3 – Select latest version + download

Step 4 – tar xvfz OWTF_xxxxxxxxxx.tar.gz -name will depend on version to install-

Step 5 – Check install scripts:

cd install ; sudo ./install.sh – Install libraries

cd tools ; ./bt5_install.sh, etc – Install tools

You can also review the install scripts online:

- [install scripts](https://github.com/7a/owtf/tree/master/install) - Install libraries

- [tool install scripts] (https://github.com/7a/owtf/tree/master/tools) - Install tools

## Missing Tools

As you run OWTF you may encounter a message like this:

    ./owtf.py -t  quiet  http://demo.testfire.net
    
    Offensive (Web) Testing Framework: An OWASP+PTES-focused try to unite great tools and make pen testing more efficient @owtfp http://owtf.org
 
    Author: Abraham Aranguren <name.surname@gmail.com> - http://7-a.org - Twitter: @7a_
 
    OWTF Version: 0.14 "London"
 
 
    [*] Loading framework please wait..

    [*] Loading Config from: /pentest/web/owtf/profiles/general/default.cfg ..
 
    [*] Loading Resources from: /pentest/web/owtf/profiles/resources/default.cfg ..
    
    [*] Loading web Plugin Order from: /pentest/web/owtf/profiles/web_plugin_order/default.cfg ..
     
    [*] The IP address for demo.testfire.net is: '65.61.137.117'
   
    [*] WARNING: Tool path not found for: /pentest/web/owtf/tools/restricted/ssl/ssl-cipher-check.pl
    
    [*] WARNING: Tool path not found for: /pentest/web/owtf/tools/restricted/arachni-v0.3-cde

    [*] WARNING: Tool path not found for: /pentest/web/owtf/tools/restricted/nikto
     
    [*] WARNING: Tool path not found for: /pentest/web/owtf/tools/restricted/ssl/TLSSLed_v1.2.sh

    [*] WARNING: Tool path not found for: /pentest/web/owtf/tools/restricted/wpscan/wpscan-1.1/wpscan.rb
     
    [*] WARNING: Tool path not found for: /pentest/web/owtf/tools/restricted/whatweb/whatweb-0.4.7/whatweb
     
    [*] WARNING: Tool path not found for: /pentest/web/owtf/tools/restricted/hoppy-1.8.1
        
    [*] 
     
    [*] WARNING!!!: 7 tools could not be found. Some suggestions:
     
    [*]  - Define where your tools are here: /pentest/web/owtf/profiles/general/default.cfg
    
    [*]  - Use the /pentest/web/owtf/tools/bt5_install.sh script to install missing tools
     
    Continue anyway? [y/n]

The solutions to fix this problem are given to you at the end of the message:
 * [Define where your tools are here: /pentest/web/owtf/profiles/general/default.cfg](https://github.com/7a/owtf/wiki/Define-where-your-tools-are)
 * Use the /pentest/web/owtf/tools/bt5_install.sh script to install missing tools

NOTE: OWASP OWTF does NOT need all tools to be installed, it will run with what you have, that is why it prompts you to:

"Continue anyway [y/n]"