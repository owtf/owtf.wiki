####What is it ?
<pre>
Runs the zest script from the zest console and displays its output there.
Select the Zest script from the side bar and click Run the Zest Script and Bingo !
You have the output there :)

<a href="http://imgur.com/OezoN79"><img src="http://i.imgur.com/OezoN79.png" title="Hosted by imgur.com" /></a>

<a href="http://imgur.com/wcl0kh7"><img src="http://i.imgur.com/wcl0kh7.png" title="Hosted by imgur.com" /></a>
</pre>

####How it works ?
<pre>
- On clicking Run button, the script name is same to API handler and 
  also whether its a record script or a target specific script. 
  (all as a GET request).
- For eg. it test.zst is record script then uri will be
  <a>http://127.0.0.1:8009/api/targets/1/transactions/zconsole/?record=true&run=true&script=test.zst</a>
  If target script
  <a>http://127.0.0.1:8009/api/targets/1/transactions/zconsole/?record=false&run=true&script=bodgeit.zst</a>
- The request is received by same API handler <a href="https://github.com/owtf/owtf/blob/lions_2014/framework/interface/api_handlers.py#L128" target="_blank">ZestScriptHandler</a>.
- From there the methods in zest module <a href="https://github.com/owtf/owtf/blob/lions_2014/framework/zest.py#L150" target="_blank">RunRecordScript</a> or <a href="https://github.com/owtf/owtf/blob/lions_2014/framework/zest.py#L158" target="_blank">RunTargetScript</a>
  are called accordingly. 
- Which ultimately call script called <a href="https://github.com/owtf/owtf/blob/lions_2014/zest/zest_runner.sh" target="_blank">zest_runner.sh</a> in /owtf_root_dir/zest/ 
  and which calls zest_runner.jar which actually runs the scripts. 
- This executable jar is created from another small project called 
  <a href="https://github.com/dscarson/owtf_zest_runtime" target="_blank">owtf-zest-runtime</a> which is in Java and most part of it is derived from 
  Zest project itself.
</pre>

Detailed Pictorial representation of how to run zest scripts can be found <a href="https://drive.google.com/file/d/0B-VG4PbB8hWOMzl1aTdQamVkX2s/edit?usp=sharing" target="_blank">here</a>.

