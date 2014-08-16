* **Creating Zest script**<br><br>
&nbsp;&nbsp;&nbsp;From Single transaction :<br>
<pre>
       -Go to transaction_log.
       -Select a transaction(By clicking 'View').
       -Click 'Create a Zest Script' Button.
       -Enter the name of the script.
       -Click 'Generate'.
       -A zest script will be created in /owtf_output_dir/targets/http://example.com /zest/
</pre>
&nbsp;&nbsp;&nbsp;From Multiple transaction :<br>
<pre>
       -Go to transaction_log.
       -Click 'Create a Zest Script' Button.
       -Select the transactions.
       -Enter the name of the script.
       -Click 'Generate'.
       -A zest script will be created in /owtf_output_dir/targets/http://example.com /zest/
</pre><br>
* **Recording Zest script**<br><br>
<pre>
       -Go to transaction_log.
       -Click 'Zest Script Console'
       -Click 'Record a script' Button.
       -Enter the name of the script.
       -Browse the web using OWTF MiTM proxy.
       -Click 'Stop Recording'.
       -A zest script will be created in /owtf_output_dir/misc/recorded_scripts/
</pre><br>
* **Runnig a Zest script**<br><br>
<pre>
       -Go to transaction_log.
       -Click 'Zest Script Console'
       -Select a Zest script from the side-bar.
       -Click 'Run the Zest Script' Button
       -You will have the Output of script on that window.
</pre><br>
* **Replaying an HTTP request**<br><br>
<pre>
       -Go to transaction_log.
       -Select a transaction (by clicking 'View').
       -Click Replay.
       -An HTTP console shows up where you can edit the request.
       -Click Send.
       -You will get output under the response tab.
</pre><br>
* **Forwarding request to ZAP**<br><br>
<pre>
       -Go to transaction_log.
       -Select a transaction (by clicking 'View').
       -Click Forward (Make sure ZAP proxy is listening on the configured port in the framework_config).
       -Request shows up in the ZAP with response(by sending again).
</pre><br>