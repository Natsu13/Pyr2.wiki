You can return named tuple like:
```
return (project: 13,end: 72);
```

You need class NamedTuple what is located inside package "**System.NamedTuple**"

Then return type of this funcion must be like this
```
NamedTuple<int,int>
```
You can obtain variable with this function for now... `NamedTuple.GetComponent(0)` or `NamedTuple.Get("project")`