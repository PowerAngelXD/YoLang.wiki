[Back to directory](content.md)

> Note: Unfortunately, we are unable to provide an accurate and complete English translation for this chapter at this time.

In this section, you will get a clear idea of the scope in Yolang and how it works \
\
In Yolang, there is the concept of scope, but before that, we will take a look at Yolang's Value, Scope and Space system in source code
as follows.
! [](img/value.png)\
! [](img/scope.png)\
! [](img/space.png)
As in the above three figures, we will start our analysis from Value\
The implementation of Value can be clearly seen in Figure 1: it is based on several types of values, followed by three different composite types of values: ref, list (shared with list in case of list-like -struct type) and struct; at the same time each Value is stored as typeUnit in the figure, which is a structure that is defined as follows.
! [](img/type.png)
It can be seen that a typeUnit consists of a basicType and a compType \
\
This is the design implementation of Scope in Yolang, which is a `std::vector` composed of multiple Values, and an identifier table of type `std::vector<std::string>` outside, which is necessary to get the corresponding Value from the current scope and, of course, if you use delete on an identifier, the identifier and its corresponding Value are deleted together \
\
Figure 3 is the implementation of Space in Yolang, Space is a structure composed of multiple Scopes, each Space must have a Scope named "global" (of course, in Yolang, there is generally only one Space); deepCount is When a new Scope is created, deepCount will be incremented by 1, and when a Scope is deleted (only scopes located in `scopePool[scopePool.size() - 1]` can be deleted) deepCount will be decremented by 1, the following diagram is a good illustration of its work Principle.
! [](img/space_creates_deletes.png)\
\
\\
Next, we will talk about scopes in Yolang\
In Yolang, the scope is every Scope. Generally, when there are n Scopes (n>=2) and they are nested in layers, we make the outermost one the root Scope (the root Scope has no parent Scope); and in the process, all the nested Scopes except the root Scope, the one outside the As you can see, global is the root Scope; it is also the parent of all Scopes. The following diagram is a good illustration of the above.
! [](img/scope_relation.png)
As shown above, global is the root scope of scope-1 and scope-2, and can be said to be the parent of scope-1 and scope-2, but scope-1 is the child scope of global, and scope-2 is the only child scope of scope-1, i.e., the following relationship exists (because of the writing specification, the "-" character of scope-1 is not written on).
```
scope2 ⊊ scope1 ⊊ scope
```
From the above relation, we can infer that a Value in global must then be in all its subscopes, and similarly, if there exists scope-1, scope-2, satisfying the relation ``scope2 ⊊ scope1``, then a Value present in scope-1 must also be present in scope-2. This means that using all parent scopes in a child scope (a child scope does not necessarily have only one parent, but a root scope does not have a parent!) It is legal and correct to use the content that exists in