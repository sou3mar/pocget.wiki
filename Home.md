## POCGET : Simple Request Maker & Feed Poster
This script had written for personal use!

There are Two **Targets** in the main work!

**_One_**: The feed page or any XML content;

**_Two_**: The sender page!!

Simple Example:

`pocget.ajax({` first, import the _POCGET_ main-class and then call ajax sub-class

`"url" : "{FEED URL}",` set the feed URL (any XML content is accepted!)

`"method" : "{METHOD}",` choose a method for the request! (GET / POST)

 `"params" : "",` if the request method is "POST", Write them! Example: "param1=foo&param2=blob"

`"item" : 1,` choose the xml item (that's the XML BLOCK number) [> 0]

`"input" : ["{data}:{param}"],` make the input clear! > Pattern: [{INPUT}:{PARAMETER}],...

`"target" : ["{METHOD}",window.location.href,"{MORE_PARAMETERS}"]` set the second target and send the parsed data...

`});` close the class... :)

_pocget.ajax({_
        _"url" : "http://mytest.com/feed.xml",_
        _"method" : "GET",_
        _"params" : "",_
        _"item" : 10,_
        _"input" : ["title:myTitle"],_
        _"target" : ["POST",window.location.href,""]_
_});_

Thanks for your attention! **;)**