# Reading-for-JavaScript-3

1. **Why is dot notation generally preferred over bracket notation when accessing object properties in JavaScript?**

- Dot notation is easier to read, faster to write, has better editor support and it is resolved quicker by JS.


2. **In what scenarios would you need to use bracket notation instead of dot notation to access a property in an object? Provide an example.**

- Use bracket notation when the property name is stored in a variable, and/or it has spaces or other special characters.

- **Special Character Example** 
        ```bash
        const user = {
        "first name": "Ashley",
        age: 39
        };

        -This won't work:
        console.log(user.first name); // Syntax error!

        -Use bracket notation:
        console.log(user["first name"]); // Ashley
        ```

3. **What does the `this` keyword reference when used inside a method of an object in JavaScript? Provide an example.**

- When used inside a method of an object, `this` refers to the object itself — the one that owns the method.

- **Example**
      
        const user = {
        name: "Ashley",
        greet: function() {
            console.log("Hi, I'm " + this.name);
        }
        };

        user.greet(); // Hi, I'm Ashley
        

4. **How does the behavior of the this keyword differ when used in a function inside the global context compared to when it's used inside an object method?**

- In an Object Method, it refers to the object that owns the method.

- In the Global Context it refers to the global object (window in browsers)

- **Example**
    ```bash
    function showName() {
    console.log(this.name); // undefined (unless name is global)
    }

    showName(); // this -> global object

    name = "Ashley";
    showName(); // "Ashley"
    ```

5. **Multiple choice: An object can contain a function which is called a...**

    **A.** Mini-function

    **B.** Method

    **C.** Sub-function 

    **D.** Literal

- Answer is **B.** Method


6. **An object factory is a…**

    **A.** Function that accepts an object as an argument

    **B.** For loop that loops exactly once

    **C.** Function that returns an object

    **D.** Conditional statement that is always true

- Answer is **C.** Function that returns an object


7. **What index does an array begin at?**

- An array in JS begins at index 0, (not at index 1)

8. **What is one way to add an item to an array?**

- One way to add an item to an array in JavaScript is by using the `push` method. It adds the new item to the end of the array.

- **Example**
    ```bash
    const fruits = ["apple", "banana"];
    fruits.push("orange"); // adds to the end
    // or fruits[2] = "orange"; if you know the exact index

    console.log(fruits); // ["apple", "banana", "orange"]
    ```

9. **What property on the array object tells you how many items are in the array?**

- the `.length` property tells you how many items are in the array

10. **What is the difference between a parameter and an argument?**

- A **parameter** is a variable listed in a function's definition, like a placeholder.

- An **argument** is the actual value you pass into the function when you call it.
