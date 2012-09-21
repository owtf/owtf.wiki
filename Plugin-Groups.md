OWTF defines 3 major plugin groups (-g):

* web (default) = targets are interpreted as URLs = web assessment only

* net = targets are interpreted as hosts/network ranges = traditional network discovery and probing

* aux = targets are NOT interpreted, it is up to the plugin/resource definition to decide what to do with the target

The following would run all web plugins against http://demo.testfire.net

     ./owtf.py -g web http://demo.testfire.net
                                