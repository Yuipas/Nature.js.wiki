# Nature.js
## Networks

### Creation
Networks require an array containing the layers it's going to use.

```javascript
let layers = [
  new nature.class.Layer({inputSize: 2, units: 4}),
  new nature.class.Layer({units: 1})
];

let network = new nature.class.Network(layers);
```
It can be also created by using shortcuts.
```javascript
let network = new nature.FNN(4, 3);
```
***
### Properties
- id: Unique id of the object.
- layers: Array of layers.
- info: Contains info about the network:
  - inputs: Input size of the network.
  - outputs: Output size of the network.
  - layers: Number of layers of the network.
***
### Functions
- toArray: Transforms the output values of the layers to arrays.
- forward:
   Activates the network to produce an output.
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

***