**Description:** Activates the network to produce an output.
**Syntax:** 
**Example(s):**
   ```javascript
   xor.forward(0, 0);
   xor.forward([0, 0]);
   ```

   ```javascript
   nature.util.print(
        xor.forward([0, 0], [0, 1], [1, 0], [1, 1])
        // xor.forward([0, 0]),
        // xor.forward([0, 1]),
        // xor.forward([1, 0]),
        // xor.forward([1, 1])
   );
   ```
