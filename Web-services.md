phpMyhue has some simple web services available.  
'Simple' means that they are _simply_ built with url+query string and json for data. 
***
The available services are the following :  

### Hue commands
>* **url** : _\<phpmyhue\>_/hueapi_cmd.php  
>* **parameters** :  
>    - _action_ : hue bridge object to target  (ie: lights, lights/_\<id\>_/state, groups, ...)  
>    - _cmdjs_ : command content to send to hue bridge in json format (see [offcial api documentation](http://www.developers.meethue.com/philips-hue-api) for details)  
>    - _method_ : Optional - http method to use to interact with hue rest interface, default: put (=modify)

>ie. : _\<phpmyhue\>_/hueapi_cmd.php?action=lights/1/state&cmdjs={"on":true}  
>turn on light with id 1 

### Effects scripts launching
>* **url** : _\<phpmyhue\>_/main.php?rt=runeffect  
>* **parameters** :  
>    - _effect_ : name of effect file to launch (without the .xml extension)
>    - _debug_ : Optional - if set to true, launch effect in trace mode, default: false 

>ie. : _\<phpmyhue\>_/main.php?rt=runeffect&effect=celebration  
>launch effect script 'celebration.xml'  

>Remark : effect file names are case sensitive depending on your web server operating system.
