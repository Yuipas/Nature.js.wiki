- argMax(Array): returns the index of the maximum value in an array.
  ```javascript
  let array = [1.2, 0.2, 0.6, 0.1, -0.1, 1, 0];
  let label = nature.util.argMax(array); // label = 0.
  ```
- max(Array): returns the maximum value in an array.
  ```javascript
  let array = [1.2, 0.2, 0.6, 0.1, -0.1, 1, 0];
  let maxim = nature.util.max(array); // maxim = 1.2.
  ```
- random(min, max): returns a random value between min and max.
- random(Array): returns a random object of the array.
  ```javascript
  let array = [1.2, 0.2, 0.6, 0.1, -0.1, 1, 0]
  let rand = nature.util.random(array) - nature.util.random(1);
  ```
- oneHot(index, length): returns a oneHot array.
  ```javascript
  nature.util.print(
    nature.util.oneHot(2, 5)
  );
  /* 
   * prints:
   * Array(5)
   * ├─ 0
   * ├─ 0
   * ├─ 1
   * ├─ 0
   * └─ 0
   */
  ```
- clone(object): returns a [deep](https://en.wikipedia.org/wiki/Object_copying#Deep_copy) copy of an object.
   ```javascript
   let profile = {name: 'Yuipas', http: 'https://github.com/Yuipas'};
   let shallow = profile;
   let deep = nature.util.clone(profile);
  
   shallow.name = 'Elon Musk';
   console.log(profile.name); // Elon Musk
   console.log(deep.name);    // Yuipas
   ```
- isEqual(array, array_): checks if both contents are the same.
- generateTree(array): generates a tree view of the array.
- print(arrays, ..., ...): prints the generated tree of an array.