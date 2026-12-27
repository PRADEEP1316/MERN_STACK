# Anchor Tag
<a href="./WebResume.html" >Code Page</a>

- ```<a href="Source link">Text</a>```
    - Source link: link of the page we want to refer to 
    - Text: The text we want to show at the place of link

- if we want to create a clickable image 
    ```HTML
    <a href="https://github.com/PRADEEP1316"><img style="float: left"src="profilepic.jpg" alt="Profile Picture" width="150"></a>
    ````
- Above examples open the link in same tab.```<target="_self">```
- To open the link on new tab we use ```<target="_blank">```

### Creating links for the content in same page <hr>
- We can create an attribute ```id="idname"``` and then we can provide id name in href in  anchor tag <a href="anchortag.html">Anchor Tag File</a>
```HTML
<a href="#connect"><p>Connect with me</p></a>

<!-- Some part of anchortag.html file -->

<h2 id="connect">Connect With Me:</h2>
    <p>Email: abc@example.com</p>
    <p>GitHub: github.com/abc</p>
    <p>LinkedIn: linkedin.com/in/abc</p>
```
- Create a mail link
    ```HTML
    <a href="mailto:abc@gamil.com">abc@gmail.com</a>
    ```
- call 
    ```HTML
    <a href="tel:9636524847">9636524847</a>
    ```