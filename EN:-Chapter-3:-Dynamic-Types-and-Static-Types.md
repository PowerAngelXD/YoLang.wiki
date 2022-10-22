[Back to Contents](content.md)

In this chapter, you will learn about dynamic types (`dynamic`) and static types (`static`) in Yolang.


In Yolang, for all variables declared without modifiers, their type can only be the type at initialization, and yovm will give an error at runtime if it is given a value of another type; however, in some cases we need a variable that can change its type at any time, so ----`dynamic` and `static` are born

The common way to declare a `dynamic` or `static` variable is as follows, both of them are modifiers in Yolang, so if you encounter a new modifier in the future, just write it in the following way

```go
dynamic var a: string = "hello";
static var b: integer = 0;
var c: boolean = false;
```

The first line of the above code is a statement declaring ``dynamic``, and after this line is run, the following code will be legal.

```go
a=3;
a=null;
a="hello world";
```

As you can see, when a variable is declared as a ``dynamic`` type variable, the right value in the assignment operation on this variable can be of a different type than the original one

The second line of code is equivalent to the third line of code, the only difference is that the second line of code explicitly specifies that variable b is a static variable, and since it is declared as a static variable, the following code is illegal.

```go
b=null;
b="hello world";
```

As you can see, when a variable is declared as a ``static'' type, the right value of the assignment operation on the variable must match its original type

The third line of code, which may not be visible as a `dynamic` or `static` variable, is considered a `static` variable in Yolang without the `dynamic` or `static` modifier, which means that the following code is also illegal.

```go
c=1;
c="world!";
```

So in chapter 2, the initialization method `var n;` is meaningless because it defaults to `null` and is `static`, which means it can only ever be of type `null` and not of any other type

In addition, the use of `dynamic` and `static` has another taboo point ---- cannot specify whether to declare constants as `dynamic` or `static`, for example, the following code is illegal in its entirety.

```go
dynamic const a: integer =1;
static const b: string = "hello";
```

Why?

Because a constant is an unchanging quantity, after it has been initialized its value is only the value it was at the time of initialization, and if it is assigned an error.

The purpose of `dynamic` and `static` is to specify how to assign a value to a __variable__ after it has been assigned; obviously, constants cannot be assigned a value, so such a modification is meaningless and will be prohibited.