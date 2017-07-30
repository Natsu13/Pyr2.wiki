Example of function
`````
static function sayWho(string name) -> string {
	string p = 'none';
	return p;
}
`````
For now is there only one modifer:
* static 
	- this make the function callable outside instance from class name
	- outside class is modifer usseles but not cause compilation error only warning

the next you need specify name and list of arguments with types

the last optional parameter is return type it's defined by -> symbols you define return class type, 
if you don't define it, it's stay dynamic and calculated by first return type, 
if first return type is string then all other return types must be string!

You can return void but then you can you only return; without the return value!

You can simply map external function to pyr like this for JavaScrip alert

`external function alert(string message) -> void;`

## Overriding function
Yes you can override functions like in other languages
For example override string class with some tets function like this

```
function string.Test() -> string {
	return "Test";
}
```
then you can use 
```
string test = "ahoj";
test.Test();
```