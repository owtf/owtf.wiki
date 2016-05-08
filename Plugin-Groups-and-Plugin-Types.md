## Plugin Groups

OWTF defines 3 major plugin groups (-g):

* web = targets are interpreted as URLs = web assessment only

* network = targets are interpreted as hosts/network ranges = traditional network discovery and probing

* auxiliary = targets are NOT interpreted, it is up to the plugin/resource definition to decide what to do with the target

The following would run all web plugins against http://demo.testfire.net

      ./owtf.py -g web http://demo.testfire.net
                                
## Plugin Types

Plugin types (-t) option can be used to run plugins of same type contained in a group :

* passive: No traffic sent to target (analysis via third party services)

* semi_passive: Only normal-looking traffic sent to target (no malicious traffic sent)

* active: Direct vulnerability probing <= THIS REQUIRES PERMISSION

* quiet: Convenience shortcut for passive + semi_passive

* grep: Simply searches the HTTP transactions of the other plugins to look for vulnerabilities, etc

NOTE: grep plugins run automatically after semi_passive and active in the default profile

NOTE: Plugin group should be used with plugin type option, if group is not specified it is decided based on the target type.

        IP/HOSTNAME -> network plugin group
        URL         -> web plugin group

###Example:

Runs only passive and semi_passive plugins against the target (web group is selected as target is a URL): 

     ./owtf.py -t quiet http://demo.testfire.net

Runs only active plugins against the target (group is decided based on target):

     ./owtf.py -t active 127.0.0.1 localhost http://127.0.0.1 http://127.0.0.1:8080
* Runs active web plugins against http://127.0.0.1 and http://127.0.0.1:8080
* Runs active network plugins against 127.0.0.1 and localhost

Runs only bruteforce plugins against the target:

     ./owtf.py -t bruteforce -g network 127.0.0.1


