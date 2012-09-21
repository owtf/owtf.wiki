## Installation

OWASP OWTF should work on most linux distros and linux derivatives. There are a few ways to install it, these are explained below.

### Option 1) BackTrack Installation
Since a lot of tools are called from OWTF it is handy to use a Linux distribution with most security tools like [Backtrack](http://www.backtrack-linux.org/). From Backtrack simply do:

apt-get install owtf

### Option 2) Manual Install
Option 2) Manual Install

Step 1 – Go to [http://owtf.org http://owtf.org] - redirects to OWASP Project page

Step 2 – Click on Download OWASP OWTF or [https://github.com/7a/owtf/tree/master/releases here]

Step 3 – Select latest version + download

Step 4 – tar xvfz OWTF_xxxxxxxxxx.tar.gz -name will depend on version to install-

Step 5 – Check install scripts:

cd install ; sudo ./install.sh – Install libraries

cd tools ; ./bt5_install.sh, etc – Install tools

You can also review the install scripts online:

- [install scripts](https://github.com/7a/owtf/tree/master/install) - Install libraries

- [tool install scripts] (https://github.com/7a/owtf/tree/master/tools) - Install tools

