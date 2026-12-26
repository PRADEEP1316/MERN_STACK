# Text Formatters
## Tags
- ### Headings
    - h1, h2, h3, h4, h5, h6

    ``` HTML 
    <body>
        <h1>HELLO WORLD!</h1>
        <h2>HELLO WORLD!</h2>
        <h3>HELLO WORLD!</h3>
        <h4>HELLO WORLD!</h4>
        <h5>HELLO WORLD!</h5>
        <h6>HELLO WORLD!</h6>
    </body>
    ```
    ![Headings](Headings.png)

    - To write the contents in all the headings in a single go we can use shortcut``` CTRL + ALT + DOWN ARROW ```
    
    - **Font size:**- h1>h2>h3>h4>h5>h6

- ### Paragraphs

    ```HTML
    <p>This is a paragraph tag.</p>
    <p>lorem</p> <!-- lorem is to create a sample paragraph. We can use limit 
    of words also like lorem6 gives 6 words-->
    ```
- ### br
    - br tag is used to break a line
        ```HTML
        <p>lorem <br>Lorem2</p>
        ```
        ![Break Line](BreakLine.png)

- ### hr 
    - hr tag is used to get a horizontal line
        ``` HTML
        <p>This is a Paragraph</p>
        <hr>
        ````
        ![HorizontalLine](HorizontalLine.png)

        
- ### bold tag
    ```HTML
    <p><b>BOLD TEXT</b></p>
    ``` 
    ![Bold Text](BoldText.png)

- ### Subscript ( H<sub>2 </sub>) and Superscript (2<sup>2 </sup>)

    ```HTML
     <!--SubScript-->
    <h4>Subscript:</h4>
    <p>Molecular formula of water is H<sub>2</sub>O</p>

    <!--SuperScript-->
    <h4>Superscript:</h4>
    <p>Einstein's famous equation is E=mc<sup>2</sup></p>
    ```
    ![SUP AND SUB SCRIPT](SUBSUPSCRIPT.png)

- ### Mark (Highlight something) && del tag
    ```html
    <!--<mark></mark> is used to highlight a text or something else.-->
    <p>Lorem ipsum dolor <mark>sit amet consectetur.</mark></p>

    <!--use of del tag-->
    <p>Lorem <del>Illum qui iusto </del>facere! Sequi?</p>
    ```
    ![Del and Mark Tag](del&marktag.png)   

- ### img Tag
    - use to add image on page.
    ```html
    <img src='source url/path' alt='what u want to display when image no loaded'>
    <!--We can use height width align attributes in it-->
    ```
