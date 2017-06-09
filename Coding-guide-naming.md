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
- template argument (non-class): PascalCase
- constexpr: ALL_CAPS if publicly exposed, your choice if internal only 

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
- Everything inside "inl"  
- Namespace for each module: e.g. inl::gxeng, inl::gxapi
- Maths in "inl" directly

**Documentation**  
XML Doc comments: /// &lt;tag&gt; Text &lt;/tag&gt;  
Recommended tags: https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/xmldoc/recommended-tags-for-documentation-comments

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
**Matrix layout:**  
SSE: row-major  
Packed: row-major  
Shader: row-major  
*Never explicitly specify layout in shaders!*  
*Do not index matrices in a way that depends on layout (i.e. vector of first 4 elements in memory)!*  

**Multiplication order:**  
The vector is followed by the matrix:
```
vector' = vector*MATRIX1*MATRIX2*MATRIX3
```
This way, the order in which transforms are applied aligns with left-to-right reading.  
Matrix functions are automatically configured to generate such matrices.  

**Quaternions:**  
Mathematical quaternion multiplication is used, thus *q = q2\*q1* denotes the rotation q1 followed by the rotation q2.