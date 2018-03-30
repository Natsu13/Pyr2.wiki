There is soo many operators but like in other programing languages

| Operator | Example of use | explanation                                       |
|----------|----------------|---------------------------------------------------|
| ---      | ---            |                                                   |
| ==       | a == b         |                                                   |
| !=       | a != b         |                                                   |
| &&       | a && b         |                                                   |
| \|\|     | a \|\| b       |                                                   |
| >        | a > b          |                                                   |
| <        | a < b          |                                                   |
| +        | a + b          |                                                   |
| -        | a - b          |                                                   |
| ++       | a++            |                                                   |
| --       | a--            |                                                   |
| /        | a / b          |                                                   |
| *        | a * b          |                                                   |
| .        | a.b()          |                                                   |
| new      | new a()        |                                                   |
| return   | return a       |                                                   |
| call     | a()            |                                                   |
| get      | a              | get value from variable                           |
| is       | a is int       |                                                   |
| ..       | [1..5]         | create **Range** contructor in pyr `range(0, 5);` |

## Overriding operators
Yes you can!
Just simple in your class write
`operator function equal(Integer sec) -> bool`
This override the equal "==" operator
return type must be bool or you will get star getting errors

The first argument is the second variable for equal

Every operators function in finnal compile is replace like this

`Integer.prototype.operator_equal_190FF81E = function(sec)`

at start is added "operator_" and at end is added hash maked of name, parameters and body of function. Thats mean you can't simply write 

`function operator_equal(Integer sec) -> bool`

this is only for safe
In finnal code for example in JavaScript is equals called like this

`if(intgr.operator_equal_190FF81E(intgr))`