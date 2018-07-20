You can write anonymous function with lambda expresion

Here is example of the return lambda
```
somemethod((x) -> x == "test");
```
it translate to `function lambda(x){ return x == "test"; }`

And here full content lambda
```
somemethod((x,y) -> {
  int a = 4;
  return x == y;
});
```
it translate to `function lambda(x,y){ var a = 4; return x == y; }`