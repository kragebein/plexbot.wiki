# Reference sheet

Plexbot transactions happens through the use of the IMDBID of the item in question.

Variables:
Necessary variables that needs to be in place first:

who_orig = name of the executor. 
cmd = command to run (.search blah blah)
channel = what channel this is input from (and where the bot should reply).

imdbid = will always be the imdbid of whatever has been input to the system if available. 
rating_key = will always be the rating key of the imdbid in question if available.
grandfather_rating_key = will also be present if this is for a show. 

Special variables
DEBUG = if set, output will go to STDERR instead of channel. 

functions:
function() { description } [what needs to load before calling function]

search() { Will let you input $* as search parameters, will inherit variables } [CORE]
request() { Will let you input $* as request parameters, will inherit variables } [CORE]
refresh() { Will let you refresh $imdbid $season $episode (tt12345 5 2) } [CORE]
sql() { Does simple sql transactions } [DATABASE]
notify() { will add or remove $imdbid to the notify list. } [PLUGIN]
say() { say "$who :$message will reply $who with an answer. } [PROTO]
missing() { Missing will let you do .missing $imdbid $season $episode (tt12345 5 3) and force a download of a missing episode } [PLUGIN]
delete() { Will PERMANENTLY DELETE $imdbid from the database, filesystem and from the service it was downloaded on } [PLUGIN]
getimdbid() { use this to get the imdbid from the previous transaction } [CORE]

ttdb() { Will take (imdbid|rating_key) and convert it to (rating_key|imdbid). } [always loaded]
log() { log (n|w|s|) message will log whatever. if debug is on, log will output will be sendt to STDERR. } [always loaded]
uac() { Will check if user is authorized to use bot } [always loaded]
uaa() { Will check if user is admin.} [always loaded]


