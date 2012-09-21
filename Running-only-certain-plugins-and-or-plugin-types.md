* You can see the plugin types available in [the help wiki](https://github.com/7a/owtf/wiki/Using-the-help)
* You can see the plugins available by [listing them](https://github.com/7a/owtf/wiki/Listing-Plugins)

You can then call OWTF like this:

* Only runs the passive plugins:

			owtf.py -t passive https://accounts.google.com

* Only runs the Spiders_Robots_and_Crawlers plugins (including semi_passive and active!):

			owtf.py -o Spiders_Robots_and_Crawlers https://accounts.google.com

* Only runs the passive Spiders_Robots_and_Crawlers plugin:

			owtf.py -t passive -o Spiders_Robots_and_Crawlers https://accounts.google.com

* Runs all the semi_passive plugins EXCEPT (-e) Search_engine_discovery_reconnaissance:

			owtf.py -t semi_passive -e Search_engine_discovery_reconnaissance https://accounts.google.com