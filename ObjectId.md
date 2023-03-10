# Object Identifier

Every object within a local [registry](Registry) has a monotonically increasing identifying number.

To get the id of an object, you can use code like:

```C#
if (obj as IReflected reflected)
     id = reflected.Self.Id;
```