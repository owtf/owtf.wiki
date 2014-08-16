####What is it ?
<pre>
A single zest script can be created from multiple transactions of a specific target.
Follow these steps :

1) Open transaction_log window :

<a href="http://imgur.com/gcu0q6H"><img src="http://i.imgur.com/gcu0q6H.png" title="Hosted by imgur.com" /></a>

2) Click create zest script, a new column to select the transactions will appear, 
select the transactions from which you want to create the zest script.

<a href="http://imgur.com/9RUSDOi"><img src="http://i.imgur.com/9RUSDOi.png" title="Hosted by imgur.com" /></a>
                
3) Click send, a modal will ask for the script name, enter the name you want to 
give to the script (only alpha-numeric characters allowed). If the script with 
that name already exists, then it will NOT be over-wriiten.

<a href="http://imgur.com/3OEgAVW"><img src="http://i.imgur.com/3OEgAVW.png" title="Hosted by imgur.com" /></a>
       
Then Click generate and script will be created (with .zst extension)
</pre>
####How it works ?
<pre>
-The selected transactions id are fetched using jquery, Passed to the 
 <a href="https://github.com/owtf/owtf/blob/lions_2014/framework/interface/api_handlers.py#L128" target="_blank">ZestScriptHandler</a> using an API call as a POST request containing list 
 of transaction_id as the payload.
-From API handler,<a href="https://github.com/owtf/owtf/blob/lions_2014/framework/zest.py#L21" target="_blank"> TargetScriptFromMultipleTransactions</a> is called in the zest module.
-Which creates the zest script for the given transactions.
</pre>
Detailed Pictorial representation of how to create requests can be found <a href="https://drive.google.com/file/d/0B-VG4PbB8hWOTGY1SklTWHdiNzQ/edit?usp=sharing" target="_blank">here</a>.
