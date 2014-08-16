####What is it ?
<pre>
A functionality to forward HTTP requests to ZAP to analyse and 
testing purpose.ZAP python API has been used.
Just clicking forward button on the transaction window does the job.


<a href="http://imgur.com/2UFZzlf"><img src="http://i.imgur.com/2UFZzlf.png" title="Hosted by imgur.com" /></a>

<a href="http://imgur.com/C2A78Bu"><img src="http://i.imgur.com/C2A78Bu.png" title="Hosted by imgur.com" /></a>
</pre>
####How it works ?
<pre>
- A new module called <a href="https://github.com/owtf/owtf/blob/lions_2014/framework/zap.py" target="_blank">zap.py</a> has been added.
  Which leverages zap api to call specific functions.
- On clicking forward button, a new handler <a href="https://github.com/owtf/owtf/blob/lions_2014/framework/interface/api_handlers.py#L264" target="_blank">ForwardToZAPHandler</a> receives 
  the GET request.Which calls ForwardRequest of zap.py which ultimately 
  calls send_request method of <a href="https://github.com/owtf/owtf/blob/lions_2014/framework/zap.py#L1" target="_blank">ZAP API</a>.
</pre>

Detailed pictorial representation of how to forward requests to ZAP can be found <a href="https://drive.google.com/file/d/0B-VG4PbB8hWORVpsN1l5c0h2ZkU/edit?usp=sharing" target="_blank">here</a>.
