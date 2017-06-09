## Error handling guide

The **engine uses exceptions** for error handling. The main reasons behind this choice are that:
- exceptions cannot be overlooked
- exceptions result in much smaller error handling code if properly used along with RAII
- exceptions travel all up the stack automatically, unlike "if spaghetti" and repetition for error codes.

**Error codes are completely prohibited** from the engine, even on interface levels. **Boolean return values** are accepted when overlooking errors is of no signifant consequence, and the nature of the error is a simplistic yes or no, and the error is relatively frequent or expected.

**Assertions** are heavily used by the engine to help development.

### To throw, or not to throw
When to use **exceptions** and when to use **asserts**?
Both exceptions and assert serve the same purpose: validate input and give a signal if it's wrong. The difference is that asserts make a local decision that the program must be terminated, whereas exceptions let the caller decide. In many cases, lower level code cannot know with what intention it was called, thus it cannot decide on its own. Use asserts if it is certain that the local or caller context contains a programming bug, use exceptions otherwise.

An assertion can and must be eliminated by fixing the parts of the software that trigger it. Assertions are useful to detect internal state corruption or invalid input that is produced by a bugous caller. An example of state corruption is a null pointer to the previous or next node in a doubly linked list's non-end element. Another one is a binary search tree node having a greater left child. Examples for invalid input are out-of-bounds indices, nullptr input when clearly stated it's invalid, or negative value for elapsed time. Even though these might not mean programmer errors (though likely), it is evident in the context that the caller can and should ensure correct input values. Negative elapsed time is definitely a bug.

Exceptions, on the other hand


