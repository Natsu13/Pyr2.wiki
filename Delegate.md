You can pass function by delegate in argument

Here how to declare delegate
```
delegate Func<T1, T2, TResult>(T1 arg, T2 arg2) -> TResult;
```

How to use it
```
function testact(Func<string, int, bool> predicate, string arg){
   predicate(arg, 5);
}
```

How to call it
```
testact(testfu, "Auto");
```

How look the function testfu
```
function testfu(string a, int b) -> bool{
	if(a == "Auto"){
			return true;
	}
	return false;
}
```