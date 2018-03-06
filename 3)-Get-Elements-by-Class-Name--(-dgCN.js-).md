[Back to Table of Contents](https://github.com/PimpTrizkit/PJs/wiki/1)-Table-of-Contents)

&emsp;&emsp;&emsp;&emsp;*"You Gotta Have Class." - PT*

*This is just an alias function to shorten other JS code.*

"dgCN" alias for "document.getElementsByClassName".

This will search inside `document` for elements that have a `className` equal to the string specified. And then return a HTML Collection of those elements.

<h3>Code:</h3>

```JavaScript
const dgCN=(c)=>document.getElementsByClassName(c);
```

<h3>Usage:</h3>

```JavaScript
let hc = dgCN("myClassName");
```

<h3>Return:</h3>

A HTML Collection of HTML Elements, from inside `document`,  that have `className` equal to the parameter specified. NOTE: If no such elements exists, the collection will be empty.

<h3>Params - dgCN(c):</h3>

**c** = < ClassName String >&emsp;* *REQUIRED*
* A string to search in `document` for elements of the same className.
* This function uses `document.getElementsByClassName()`, and is just an alias.