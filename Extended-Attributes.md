___IDL Extended Attributes Supported by jsinterop-gen___

The following standard extended attributes are supported by the generator:
- Constructor and CustomConstructor: adds a constructor to the interface.
- NamedConstructor: creates a new interface extending from the one where the named
constructor is defined, with the name of the named constructor, and adds
the constructor (Example: named constructor `Image` defined in `HTMLImageElement`).
- ~~NoInterfaceObject: marks an interface definition as an abstract definition, that does not have a corresponding class in the model, but rather is meant to be implemented by other classes.~~

These additional extended attributes are defined and implemented specifically for jsinterop-gen:
- `GenericReturn`: for a method that returns type X, generate instead a return type of
\<T\> \<T extends X\>`. Applies to interface methods only (including callbacks when defined 
as callback interface).

Example:

The IDL interface method definition `HTMLElement createElement(String tagName);`

would generate the following Java code

```
@JSMethod
public final native HTMLElement createElement(String tagName);
```
If we add the [GenericReturn] extended attribute in front of the method definition,
`[GenericReturn] HTMLElement createElement(String tagName);`

the following Java code is emitted instead:
```
@JSMethod
public final native <T> <T extends HTMLElement> createElement(String tagName);
```
This allows for example calling document.createElement without a need to cast to the target type. 

- `GenericSub(T)`: substitutes the following type with the type parameter. Applies
to methods (for their return type), method arguments, interface attributes and dictionary 
members.
- `GenericParameter(T)`: makes the type a type parameterised with T.
  Applies to interfaces, dictionaries, methods (for their return type)
  if the return type is ObjectType, method arguments if the type is
  ObjectType, and dictionary members if the type is ObjectType
- `GenericExtend(T)` same as GenericParameter, but for the extended type.
- `Deprecated`: adds the `@Deprecated` annotation to the method or attribute. Currently 
applies to interface methods and attributes only.
- `JsTypeName(newTypeName)`: overrides the default @JsType name with
  newTypeName. Currently applies to interfaces only.
- `JsPropertyName(newPropName)`: overrides the default @JsProperty name with newPropName. 
Currently applies to interface static attributes only, since those are generated as fields 
(others are generated with getters and setters)
- `JavaName(X)`: provides an alternate name X for a method, when the regular name
would conflict with an inherited or parent method name (for example, same method
with same signature, but static in one class and not the other).