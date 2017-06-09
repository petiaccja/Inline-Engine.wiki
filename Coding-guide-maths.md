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