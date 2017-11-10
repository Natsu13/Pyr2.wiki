Now you can define properties!

```
string Message => 
{
	get { return this._message; }
	set { this._message = value; }
}
```

then you can just call `this.Message` to get or set value!
When you cal this the code call the function inside Getter and Setter
There you can use keyword **value** for get the setting value.

Then in code you can see this.

```
Obsolete.prototype.Property$Message = {
    get: function(){
      return this.$self._message;
    },
    set: function(value){
      this.$self._message = value;
    }
  }
```

you can write empty Properties too!

```
string Message => {get; set;}
```

then output would like this

```
Obsolete.prototype.Property$Message = {
    $value: '',
    get: function(){
      return this.$value;
    },
    set: function(value){
      this.$value = value;
    }
  }
```