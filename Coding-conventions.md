## Code style
**Naming**
- Variables: camelCase
- Functions: PascalCase
- Class Members: m_camelCase
- POD Struct Members: camelCase
- Member Funcions: PascalCase
- Enums: ePascalCase
- Enum Constants: ALL_CAPS
- File Names: CamelCase

**Indentation**
- 1 tab per indent
- Set tabs to 4 spaces 
- Mix tabs & spaces for fine alignment
- Opening braces same line 
- Don't be retard

**Member ordering**  
```c++
class C {  
    // private typedefs, classes, constexprs, friends, etc.  
public:  
    // constructor -> operator= -> indexers -> public interface  
protected:  
    // protected member functions  
protected:  
    // protected member variables  
private:  
    // funtcions  
private:  
    // variables  
};  
```

**Namespaces**  
- Whole project in "inl"  
- Namespace for each module: e.g. inl::gxeng, inl::gxapi  

**Documentation**  
XML Doc comments: /// <tag> Text </tag>

## Maths conventions
**Coordinate spaces:**  
Axis designation:  
```
|--------| Handedness | X---- | Y------ | Z------ |  
|--------|------------|-------|---------|---------|  
| World- | Right----- | Right | Forward | Up----- |  
| Camera | Left------ | Right | Up----- | Forward |  
| NDC--- | Left------ | Right | Up----- | Forward |  
```