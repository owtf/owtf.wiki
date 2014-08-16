####What is it ?
<pre>
A new window where all the target scripts and record scripts are listed 
and viewed.
You can go to zest console from transaction_log window by clicking 
Zest Script Console as shown below :

<a href="http://imgur.com/v5uBNNh"><img src="http://i.imgur.com/v5uBNNh.png" title="Hosted by imgur.com" /></a>

The window is basically divided in two three parts :
   -Sidebar 
   -Script Content
   -Buttons

<a href="http://imgur.com/t00i9eQ"><img src="http://i.imgur.com/t00i9eQ.png" title="Hosted by imgur.com" /></a>

<b>Sidebar</b> : (collapsible)
 divided in two parts :
   <b> - Zest scripts in scope </b>: target specific scripts
   <b> - Other recorded scripts</b>: All the recorded scripts

<b>Script content</b> :
  - Script content shows the actual content of the Zest script.

<b>Buttons</b>:
    Three buttons mainly :
        - Record a Zest script
        - Forward to ZAP
        - Run the Zest script
    
</pre>

####How it works ?
<pre>
-Rendered using UI Handler <a href="https://github.com/owtf/owtf/blob/lions_2014/framework/interface/ui_handlers.py#L85" target="_blank">ZestScriptConsoleHandler</a>. 
-A new <a href="https://github.com/owtf/owtf/blob/lions_2014/framework/interface/templates/zest_console.html" target="_blank">zest_console.html</a> template has been created. 
-All the scripts and script content are loaded using the same API handler 
<a href="https://github.com/owtf/owtf/blob/lions_2014/framework/interface/api_handlers.py#L128
" target="_blank"> ZestScriptHandler</a>. 
-All the zest console functions are as GET requests.
</pre>

Detailed Pictorial representation of how to replay requests and access zest console can be found <a href="https://drive.google.com/file/d/0B-VG4PbB8hWORmtBNUZlX3Vqc0k/edit?usp=sharing" target="_blank">here</a>.
