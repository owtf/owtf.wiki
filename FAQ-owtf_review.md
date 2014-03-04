You can do one of 2 things:

Option 1) Run owtf from a different directory
Then a new owtf_review directory will be created on that location

Option 2) Delete OR rename the previous owtf_review directory
Then the new owtf_review directory will contain only the results from the new scan

Ususally, given that in owtf you can run different iterations of even the same scan (i.e. owtf.py -t passive, -t semi_passive, etc.) merging results is a desired feature, but you can use the options above when that is not desired.