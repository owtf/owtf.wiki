#### What is it ?
<pre>
A separate project called <b>zest-owtf</b> takes care of the zest script creation. 
It is inspired from ZAP and has used some of its defined modules and molded 
in a way so that they are usable for <b>OWTF</b> purpose. The project is in Java as 
both ZAP and Zest projects are in Java. An executable JAR file is created 
which is called from a shell script (which itself is called from owtf itself.)
</pre>
####How it works ?
<pre>
The shell script is called zest_create.sh. Which resides in <a href="https://github.com/owtf/owtf/blob/lions_2014/zest/zest_create.sh" target="_blank">owtf-root-dir/zest/</a>
Basically you need to pass seven parameters to the shell script.
Which are Root directory, Output directory, targets db path , output script ,
target list,transaction list and record (true or false). 
All the paths should be absolute.
</pre>

zest-owtf : https://github.com/dscarson/zest-owtf

Documentation of zest-owtf project : https://github.com/dscarson/zest-owtf/wiki

Other Links:
zest.jar,zest_lib (external libraries needed by zest.jar) will reside here :
https://github.com/owtf/owtf-zest-jars