+ Node Buffers

- According to the readings, Buffers are a mechanism for reading or manipulating streams of binary data. The Buffer class was introduced as part of the Node.js API to make it possible to interact with octet streams in the context of things like TCP streams and file system operations.

- In practical terms, we used Buffers in the Bitmap lab. Buffers make sense in the context of JavaScript if you also consider the memory management involved in compiled vs procedural programming. Essentially what's happening when you create a buffer is that it is converting some kind of data, whether its a string, or a .bmp file, into a binary object. 

- By knowing how to manipulate the binary data, you can change the object itself. Again referencing the bitmap lab, where we were able to perform a range of transformations on an image through CLI commands, and have it write an output file, resulting in a different picture.