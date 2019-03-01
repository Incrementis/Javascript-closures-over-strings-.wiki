# Welcome to the Javascript-closures-over-strings- wiki!

<sub>This repository is part of a larger <a href="https://github.com/Incrementis/Repository-INDEX-/wiki/Effective-Javascript-Repositories">project!</a></sub>

[:arrow_backward: PREVIOUS PROJECT](https://github.com/Incrementis/Javascript-bind-and-curry-/wiki)|
[NEXT PROJECT  :arrow_forward: ](https://github.com/Incrementis/Javascript-output-code-as-string-/wiki)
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
	
	//Outputs: 0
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

The function _**eval**_ in function _**TypeYourCode**_ will interpret global variables correctly, but will not if the variable is local like in _**CodeWorksNot**_. It seems that strings are not [closures](https://github.com/Incrementis/Javascript-closures-fact-one-/wiki).

The solution for this challenge should be avoiding strings as code and using functions if possible.

## Content
The user interaction part could look like the content as seen below by starting "**index.html**" in a web browser and interacting with its features.

![ERROR: No image found!](https://github.com/Incrementis/Javascript-closures-over-strings-/blob/master/wiki_images/Figure1.png)

* "_Steps in Pixel_" defines in which steps of pixels the height and width of the rectangle/square should be increased
* "_Number of iterations_" defines how many times the rectangle/square should be increased
* "_Time in milliseconds_" defines periodically every iteration (Except the first one)
* 🅱️ utton  "_GO(Ugly)_" starts the benchmark with an implemented code which is not recommended
* 🅱️ utton  "_GO(Bad)_" starts the benchmark with an implemented code which should produce an error
* 🅱️ utton  "_GO(Good)_" starts the benchmark with an implemented code which should be fine to use


The colored areas are just for a better readability in the wiki and are not part of the content. To use the project just download the files and execute "**index.html**". Note that all files(folder "**wiki_images**" excluded) should be placed in the same folder so that the functionality of the code is guaranteed.