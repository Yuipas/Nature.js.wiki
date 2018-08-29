### random()

* **Description:** if arg1 is a an array, the function returns a random object inside that array, if arg1 is a number, it returns a random value between arg1 and arg2.

* **Example(s):** 
    ```javascript
    let list = [];
    for(let i = 0; i < 10; i++) {
      list.push(Math.floor(nt.util.random(2, 10)));
    }

    nt.util.print(
       list
    );
    
    /*
     * Array(10)
     * ├─ 3
     * ├─ 5
     * ├─ 6
     * ├─ 9
     * ├─ 7
     * ├─ 6
     * ├─ 4
     * ├─ 8
     * ├─ 3
     * └─ 7
     */
    ```

    ```javascript
    const trainingData = [
           [0, 0],
           [0, 1],
           [1, 0],
           [1, 1],
    ];
              
    console.log(nt.util.random(trainingData)); // [0, 1]
    ```

* **Syntax:** nature.util.random(arg1, arg2)
* **Parameters:** 
  - arg1: number or array
  - arg2: number
* **Returns:** object (if arg1 is an array) or number.