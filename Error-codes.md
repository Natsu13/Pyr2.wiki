| Code | Section | Meaning |
|------|----------------|-----------------------------------------------------------------------------------------------------------------|
| 000 | UnaryOp | Expecting a top level declaration, you can't call function outside function on top |
|  |  |  |
| 100 | SymbolTable | Internalerror what can't normaly occured ups... |
| 101 | Assign | Variable can't be implicitly converted from left type to right type |
| 103 | Assign | Variable on right side not exists |
| 104 | Assign | Variable on right side not exists |
| 105 | Assign | Variable on left side can't be implicitly converted to right side type variable |
| 106 | Assign | Variable on left side can't be implicitly converted to right side type variable |
| 107 | Assign | Variable on left side can't be implicitly converted to integer |
| 108 | Assign | Variable on left side can't be implicitly converted to string |
| 109 | Assign | Variable on left side can't be implicitly converted to date type what is defined from new insatance |
| 110 | Assign | Variable can't be implicitly converted to date type because you are alerady defined date type for this variable |
| 111 | Assign | Variable is alerady declared and you triing to redeclare it |
| 112 | Assign | Variable inside string not exists |
| 113 | Parameter List | Optional parameters must be at end of all others parameters |
|  |  |  |
| 200 | UnaryOp | You must specify all generic types when creating instance of class |
|  |  |  |
| 300 | BinOp | Variable not support specific operator |
| 301 | BinOp | Operator can't be applied for right variable type |
| 302 | Variable | Date type not support 'get' operator |
| 303 | Variable | Date type support 'get' operator, but arguments are wrong |
|  |  |  |
| 400 | Block | You define return type as void then you can't return value |
| 401 | Block | Return variable not exists |
| 402 | Block | Can't convert return value to return type |
| 403 | Block | Can't convert return value to return type |
| 404 | Block | int can't be converted to return type |
| 405 | Block | string can't be converted to return type |
| 499 | Block | Block is marked as Obsolete |
|  |  |  |
| 500 | For | Variable with class don't have parent Iterable |
|  |  |  |
| 600 | Attribute | Class for attribute not found |
| 601 | Attribute | Class must have Attribute as parent |
| 602 | Properties | Properties can be used only in Class |
| 603 | UnaryOp | Class for create not found |
|  |  |  |
| 700 | Function | Parent for extending not found |
| 701 | Function | You can extend only Class and Interface |
| 702 | Function | Function inside Interface can't be static |
| 703 | Function | Function must have defined body |
| 704 | UnaryOp | Function is marked as Obsolete |
| 705 | UnaryOp | Function was found but argument types or count is bad |
| 706 | UnaryOp | Function was found but argument types or count is bad |
| 707 | UnaryOp | Function not found |
| 708 | UnaryOp | Class is Obsolete |
| 799 | Function | Static modifer outside Class or Interface is useless |
|  |  |  |
| 800 | Assign | Properties don't define setter (left part) |
| 801 | Assign | Properties don't define getter (right part) |
| 802 | Variable | Properties don't define getter |
|  |  |  |
| 900 | Import | File for importing not found in executed folder |
|  |  |  |