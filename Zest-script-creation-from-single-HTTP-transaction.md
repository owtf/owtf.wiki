####What is it ?
<pre>
When a specific transaction is selected (by clicking view on that transaction) 
and if the user wants to create a single Zest script from that transaction 
then that can be done by clicking Create a Zest Script Button as shown below.

<a href="http://imgur.com/OBbao00"><img src="http://i.imgur.com/OBbao00.png" title="Hosted by imgur.com" /></a>
</pre>

####How it works ?
<pre>
-When the “Create a Zest script" button is clicked, an api call to <a href="https://github.com/owtf/owtf/blob/lions_2014/framework/interface/api_handlers.py#L128" target="_blank">ZestScriptHandler</a> 
 is made. 
-It is a POST request with no data as target_id and transaction_id can be 
 obtained from api url itself. 
-POST request is used as easier when multiple transactions selected. 
-From api handler, the function from <a href="https://github.com/owtf/owtf/blob/lions_2014/framework/zest.py" target="_blank">zest module</a>, <a href="https://github.com/owtf/owtf/blob/lions_2014/framework/zest.py#L16" target="_blank">TargetScriptFromSingleTransaction</a> 
 is called.
-This will create zest script by executing the jar file.
</pre>


