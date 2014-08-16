####**What is Zest ?**<br>
<pre>
<b>Zest</b> is an experimental specialized scripting language developed by the 
Mozilla security team and is intended to be used in web oriented security tools.
<a href="https://developer.mozilla.org/en-US/docs/Zest" target="_blank">https://developer.mozilla.org/en-US/docs/Zest</a>
</pre>
####**What is ZAP ?**<br>
<pre>
ZAP is an easy to use integrated penetration-testing tool for finding vulnerabilities 
in web applications, which has in-built functionality to run Zest Scripts.
<a href="https://www.owasp.org/index.php/OWASP_Zed_Attack_Proxy_Project" target="_blank">https://www.owasp.org/index.php/OWASP_Zed_Attack_Proxy_Project</a>
</pre>

####**Quick Guide**<br>
<pre>
-Quick <a href="https://github.com/owtf/owtf/wiki/Quick-Guide-to-get-started-with-Zest,ZAP-and-Replay" target="_blank">guide</a> to get started 
<a href="https://www.youtube.com/watch?v=-Q_tHX0zexo" target="_blank">-Video tutorial</a>
</pre>
####**Installation**<br>
<pre>
<a href="https://github.com/owtf/owtf/wiki/Zest-and-ZAP-API-Installation" target="_blank"> Installation guide </a>
</pre>

####**How is this useful in OWTF ?**<br>
<pre>
<b>OWTF</b> does a great job in finding vulnerabilities and building the report, 
but unfortunately in many cases developers and system administrators may lack 
the security knowledge to understand or reproduce the problem. 

Zest integration will facilitate the understanding of security issues by 
developers and system-administrators despite their potential lack of security knowledge 
or lack of skill to run penetration testing tools.

While it is necessary to describe vulnerabilities (using Reports), this project
will allow security teams to create reproducible test scripts (Zest Scripts), 
which they can then share with the developers. 

These scripts can be used by the developers to:
                         <b>    -Reproduce the issues</b>
                         <b>    -Create their fixes</b>
                         <b>    -Test the created fixes</b>

Additionally this will allow OWTF to send HTTP requests(implemented) and Zest scripts (not implemented yet)
to third party tools, such as ZAP. 
ZAP will be able to run Zest scripts and send HTTP requests sent from OWTF. 
OWTF will be able to run Zest scripts and send HTTP requests on its own.

Ultimately, information exchange via HTTP requests and Zest scripts from OWTF to 
third-party tools will be feasible.
This will ensure that users can reproduce or verify vulnerabilities found by OWTF 
from any third party tool able to replay HTTP requests or run Zest scripts, 
such as ZAP.

<a href="http://imgur.com/qDkXC8g"><img src="http://i.imgur.com/qDkXC8g.jpg" title="Hosted by imgur.com" /></a>

</pre>
####**What features of Zest and ZAP are implemented in OWTF ?**<br>

* [Zest script creator module](https://github.com/owtf/owtf/wiki/Zest-Script-Creator-module)
* [Zest script creation from single HTTP transaction](https://github.com/owtf/owtf/wiki/Zest-script-creation-from-single-HTTP-transaction)
* [Zest script creation from multiple HTTP transaction](https://github.com/owtf/owtf/wiki/Zest-script-creation-from-multiple-HTTP-transactions) (macro of requests)
* [HTTP request editing window ](https://github.com/owtf/owtf/wiki/HTTP-Request-Editing-Window-%28Replay-Function%29)(from which you can replay the request)
* [Zest script Console](https://github.com/owtf/owtf/wiki/Zest-scripting-console)
* [Record a Zest script](https://github.com/owtf/owtf/wiki/Zest-Script-Recording-Functionality) functionality
* [Zest script Runner](https://github.com/owtf/owtf/wiki/Zest-Runner-module)
* [Forward HTTP request to ZAP](https://github.com/owtf/owtf/wiki/Forward-HTTP-request-to-ZAP)

</pre>
####**Additional Information**<br>
<pre>
More resources on Zest : (will be updated soon)
</pre>
