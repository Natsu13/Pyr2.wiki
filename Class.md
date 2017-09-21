```
class StringIterator:Iterator {

}
```

This is simple class define
You can after : add Interfaces and other Class

You can define the class as **external** that mean the class is not rewrited to final code.
You can too define class as **dynamic** that mean you can call anything inside wihout defining it!
It's not good... but you can use it.
```
external dynamic class console {}
```
Expose the console object to pyr

_**Constructor**_
You can define constructor with name same as class, no return type is needed
```
function StringIterator(string self) {
	this.self = self;
}
```
Then just call `StringIterator s = new StringIterator("test");` for create instance of that class
