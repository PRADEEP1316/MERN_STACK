# CSS : Cascading Style Sheet
- Three ways to use CSS
    - Inline CSS
        ```HTML
        <h1 style="color:rgb(34, 79, 183)">Welcome to Laundry Wallah / Launday Mart.</h1>
        ```
    - Internal CSS
        - For this we use ```<style>``` tag in the same file and it should be in ```<head>``` tag
        ```HTML
        <head>
            <style>
                h2{
                    color: red;
                }
            </style>
        </head>
        ```
    - External CSS
        - we will be using seperate file ```style.css```
        - we link css file with html file using ```<link  rel="stylesheet" href="style.css">```
    - Inline has the highest priority. while in external and internal css the one which will be executed at last has the highest priority.
- ### Adding icon to website ```favicon```
    - We can create our desired icon using website <a href="https://favicon.io">Favicon</a>
    <br></br>
<hr>

# Selectors in CSS
- ### Syntax
    ```CSS

    /* 
    Selector Syntax:
    selectortype{
        propertykey: propertyvalue;
    }

    */
    ```

- Element Selector

    ```CSS
    /*  1.Element Selector  */
    h2{
        color:white;
        background-color: black;
    }
    ```

- ID Selector
    - styling using id attribute and always use ```#``` before ```id name```
    - ID's are always unique
    - no two elements on the same webpage should ever share the same id name.
    bcz it will cause problems while  using javascript

    ```CSS
    /*  2. ID Selector  */
    #pid{
        color:rgb(42, 165, 108);
        font-family: Georgia, 'Times New Roman', Times, serif;
    }
    #pid1{
        color:blueviolet;
    }

    ```

- Class Selector
    - use ```.``` before class name
    - To create multiple class names use space between them ```class="class1 class2"``` it will create two classes named class1 and class2
    ```CSS
    /* 3. Class Selector  */

    .pclass1{
        color: rgb(134, 33, 33)    ;
    }

    .pclass2{
        background-color:yellow;

    }
    ```

- Universal Selector
- Direct Child Selector
- Descendant Selector
- Nested Selectors
    - How to use same Style for multiple selectors?
        - we can use same style for multiple selectors by using comma between them
        ```CSS
        /* 7. Nested Selector */
        /* How to same style for multiple selectors?  */
        #pid,.pclass1,p{
            font-family:'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }
        ```

### Priority order
- Inline CSS > ID Selector > Class Selector > Element Selector > Universal Selector