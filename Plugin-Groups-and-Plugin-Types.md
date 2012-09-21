## Plugin Groups

OWTF defines 3 major plugin groups (-g):

* web (default) = targets are interpreted as URLs = web assessment only

* net = targets are interpreted as hosts/network ranges = traditional network discovery and probing

* aux = targets are NOT interpreted, it is up to the plugin/resource definition to decide what to do with the target

The following would run all web plugins against http://demo.testfire.net

     ./owtf.py -g web http://demo.testfire.net
                                
## Plugin Types

At the moment plugin types (-t) are mainly used for web plugins:

* passive: No traffic sent to target (analysis via third party services)

* semi_passive: Only normal-looking traffic sent to target (no malicious traffic sent)

* active: Direct vulnerability probing <= THIS REQUIRES PERMISSION

* quiet: Convenience shortcut for passive + semi_passive

* grep: Simply searches the HTTP transactions of the other plugins to look for vulnerabilities, etc

NOTE: grep plugins run automatically after semi_passive and active in the default profile

Example:
Runs only passive and semi_passive plugins against the target:

     ./owtf.py -t quiet http://demo.testfire.net