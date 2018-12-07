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

You can define default value for arguments
```
function range(int start, int end, int step = 1) -> Range { return new Range(start, end, step); }
```

You can too overide function with same name like this
```
function range(int end) -> Range { return new Range(0, end); }
```

## Anonymous function
[Lambda functions](https://github.com/Natsu13/Pyr2/wiki/Lambda)

Here is two way to do it
Old...
```
lambda fnc = { (int a, int b) -> a + b };
console.log(fnc(5, 2));
```
New!
```
qqq = (x) => { return x == "test"; };
qqq("test");
```

## Inline function
Just write this
```
inline function hello(string message){
  print(message);
  if(1 > 10){
    print("This is alwais false!");
  }
}
```
this will copy body of function whenever you call it! Just like normal inline function.