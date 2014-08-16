####What is it ?
<pre>
An editing window similar to ZAP to change/modify/edit the particular
request and get response according to that.
To replay a request,Follow these steps.

1)Select View from the transaction you wish to edit and replay.
2)Click replay.

<a href="http://imgur.com/621wNOb"><img src="http://i.imgur.com/621wNOb.png" title="Hosted by imgur.com" /></a>

3) You will get a separate window. You can edit the request here. 
After editing, Click the send button.Automatically Response tab will be 
loaded with response headers and body segregated. 
If the edited request is invalid, then it will show an error.

<a href="http://imgur.com/PWvK2sR"><img src="http://i.imgur.com/PWvK2sR.png" title="Hosted by imgur.com" /></a>

<a href="http://imgur.com/mF4ON9w"><img src="http://i.imgur.com/mF4ON9w.png" title="Hosted by imgur.com" /></a>
</pre>




####How it works ?
<pre>
-On clicking Send button in the editing window, an api call with 
 POST request is made, to the class <a href="https://github.com/owtf/owtf/blob/lions_2014/framework/interface/api_handlers.py#L199" target="_blank"> ReplayRequestHandler </a>, Which uses 
 another class called <a href="https://github.com/owtf/owtf/blob/lions_2014/framework/interface/api_handlers.py#L239" target="_blank">HTTPRequest</a>(Derived from BaseHTTPRequestHandler) 
 to derive a valid HTTP request from the text of the edited window. 
-Then request is sent and the received response is sent back to the UI.
-<a href="https://github.com/owtf/owtf/blob/lions_2014/framework/interface/ui_handlers.py#L71" target="_blank">UI handler</a>
-<a href="https://github.com/owtf/owtf/blob/lions_2014/framework/interface/templates/replay_request.html" target="_blank">UI Window</a>

</pre>