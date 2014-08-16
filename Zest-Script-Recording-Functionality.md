####What is it ?
<pre>
A functionality to record the transactions while browsing the web 
using OWTF proxy, and creating a Zest script from the recorded transactions. 
Similar to record a zest script functionality in ZAP. 

This is how to use it :

1)Go to zest console and click button ‘Record a Zest Script’ , 
  It will turn to a red button ‘Stop Recording !’

<b>Note</b> : The special thing about zest recording is it applies to all 
       the targets’ zest consoles.
       What I mean is, if you start recording from one target’s zest consoles, 
       the record buttons in all the targets’ zest consoles will turn red.
       In short, this functionality has kinda “global scope”.

<a href="http://imgur.com/lwAgPYv"><img src="http://i.imgur.com/lwAgPYv.png" title="Hosted by imgur.com" /></a>

2) Now browse the web (after making sure you have configured OWTF proxy ).
When you hit Stop recording , a Zest script called Default.zst will be 
created containing all the transactions from the beginning of the recording.
You can view content of this script from any target’s zest console. 
</pre>




####How it works ?
<pre>
- This one is tricky but simple.There is transaction_logger in proxy module. 
  Which logs the transactions from the cache files into the database. 
  While logging into database, the function LogTransactions from 
  transaction_manager is called.
- We have a global setting in general profile called <a href="https://github.com/owtf/owtf/blob/lions_2014/profiles/general/default.cfg#L442" target="_blank">“ZEST_RECORDING”</a>
  which is set to False by default.Whenever recording is started it is set to true.
- So, when <a href="https://github.com/owtf/owtf/blob/lions_2014/framework/db/transaction_manager.py#L187" target="_blank">LogTransactions</a> is called and if ZEST_RECORDING is set to true then 
  these transactions are added to the  list in zest module. 
  (list is called recordedTransactions).
- Each time a new transactions comes it is added as a tuple (target_id,transaction_id) 
  into the list.(list is expanded).
- When the recording is stopped, the list of tuples is passed to method <a href="https://github.com/owtf/owtf/blob/lions_2014/framework/zest.py#L36" target="_blank"> 
  CreateRecordScript</a>, which creates Zest script from the given tuples.

</pre>
Detailed Pictorial representation of how to record zest scripts can be found <a href="https://drive.google.com/file/d/0B-VG4PbB8hWONnB0TXVZNFFKeGs/edit?usp=sharing" target="_blank">here</a>.

