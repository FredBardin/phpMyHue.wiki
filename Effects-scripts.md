Effects scripts are written in xml in a way similar to Ant scripts. 

The syntax is not case sensitive, but tags which have begin and end must be written in the same way to match each other (ie. `<tag> </tag>`, `<Tag> </Tag>`, ...).

All attribute values can be set in string literal or be called from an already set variable (see tag `<var />` below).  
To call a variable as an attribute value, put $_variable_name_ in is string value (ie _my_attr_="$_my_var_").

***

The available tags are the following :  
**`<effect></effect>`**  
Begins and ends a script.  
Contains information attributes about the script :  
* name : name of the script (mandatory)
* comment : description of the script (optional)

**`<var />`**  
Set a variable with a value.  
Attributes :
* name : name of the target variable (mandatory)
* value : value to set (mandatory)

other tags (to be completed)  
**`<light />`**  
**`<group />`**  
**`<getcolor />`**  
**`<setcolor />`**  
**`<timer />`**  
**`<loop></loop>`**  