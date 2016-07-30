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


        "item" : 1, // Number of post (> 0)
        "input" : ["{data}:{param}"], // Pattern: [{INPUT}:{PARAMETER}],...
        "target" : ["{METHOD}",window.location.href,"{MORE_PARAMETERS}"] // Target Location and Request Method!
    });`