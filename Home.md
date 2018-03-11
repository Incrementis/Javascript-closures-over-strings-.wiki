# Welcome to the Javascript-closures-over-strings- wiki!

<sub>This repository is part of a larger <a href="https://github.com/Incrementis/Repository-INDEX-/wiki/Effective-Javascript">project!</a></sub>

[:arrow_backward: PREVIOUS PROJECT](https://github.com/Incrementis/Javascript-bind-and-curry-/wiki)|
[NEXT PROJECT  :arrow_forward: ](#)
***

Javascript`s [eval](https://github.com/Incrementis/Javascript-function-eval-/wiki) allows to represent code with strings.
And maybe there could be a situation where the question arouses: "_Is it useful to write code as strings?_"
And when that doubt comes, it is recommended not to represent code as strings.
A reason shall follow with an example:

```javascript
function TypeYourCode(stringCode)
{
	eval(stringCode);
}


var globalArray = [];

function CodeWorks(code)
{
        //Using a global variable as string code
	TypeYourCode("globalArray.push(0);");
	
	//Outputs:
	console.log(globalArray[0]);
	
}


function CodeWorksNot(code)
{
	var localArray = [];
	
        //Using a local variable as string code
	TypeYourCode("localArray.push(1);");
	
	//Should never reach this row of code
	console.log(localArray[0]);
	
}


//---WORKS
CodeWorks();

//---Uncaught ReferenceError: localArray is not defined
CodeWorksNot();

```

The function eval in function _**TypeYourCode**_ will interpret global varibles correctly, but will not if the variable is local like in _**CodeWorksNot**_. It seems that strings are not closures.

The solution for this challenge should be avoiding strings as code and using functions if possible.

## Content
The user interaction part should look like the content as seen below by starting "**index.html**" in a web browser.

![ERROR: No image found!](https://github.com/Incrementis/Javascript-closures-over-strings-/blob/master/wiki_images/Figure1.png)

STILL IN WORK!!