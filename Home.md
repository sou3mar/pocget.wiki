## POCGET : Simple Request Maker & Feed Poster
This script had written for personal use!

There are Two **Targets** in the main work!
**_One_**: The feed page or any XML content;
**_Two_**: The sender page!!

Simple Example:
`pocget.ajax({
        "url" : "{FEED URL}", // Feed URL (Cross Server Ajax)
        "method" : "{METHOD}", // Request Method (GET / POST)
        "params" : "", // Empty when method is {GET}
        "item" : 1, // Number of post (> 0)
        "input" : ["{data}:{param}"], // Pattern: [{INPUT}:{PARAMETER}],...
        "target" : ["{METHOD}",window.location.href,"{MORE_PARAMETERS}"] // Target Location and Request Method!
    });`