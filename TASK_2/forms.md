# Forms in HTML
- syntax: ```<form action=""></form>```
- In action we can also give a page link in same folder to navigate to that page after submit.
- ### Input ```<input type="">``` tag and its Attributes:
    - To get data from user we use ```<input type="">``` tag.This is self closed tag.
    - ```minlength="00"``` and ```maxlength="00"```
    - ```required``` used to set compulsory
    - ```type=''``` in input this attribute is used to specify what type to data to be entered.By default it is Text ```<input type='text'>```
        - ```text```
        - ```number``` 
        - ```password```
        - ```email```
        - ```date```
        - ```button```
        - ```color```
        - ```radio``` use to create multiple select options but if we use ```radio``` only we are able to select all the options so we use ```name=''``` attribute to create a group.
        - ```reset``` reset complete form.
        - ```submit```
        - ```checkbox```
    - If we want to get a value to be selected by default in ```radio``` type we use ```checked``` attribute for that value
    - To set default value in input box we use ```value``` attribute
    - ```disabled``` attribute is used when we want to disable an input i.e. user cannot enter any value
    - Binding  ```input``` and ```label``` tag with use of ```id=''``` in ```input``` and ```for=''``` in ```label``` tag with same **values**.
- ```lable``` used to give a lable to input box
- ```placeholder``` attribute in ```input``` tag is used to text in box.
- ```textarea``` tag is used to get a area where we want write text and it size can be modified by using``` rows=""``` and ```cols=""``` attribute in it.
- ### Creating dropdown
    - using ```select``` and ```option``` tag
```HTML
<h2>Forms in HTML</h2>
    <form action="WebResume.html">
        <!-- type="text" -->
         <!--Placeholder-->
        <label for ="fname">First Name: </label>
        <input type="text" id="fname" placeholder="Enter your first name" required>
<!--default value using value attribute-->
        <label for ="mname">Middle Name: </label>
        <input type="text" id="mname" value="kumar">
<!-- disabled attribute -->
        <label for ="lname">LastName: </label>
        <input type="text" id="lname" disabled>
        <Br></Br>

        <!-- type="password" -->
        <label for ="password">Password: </label>
        <input type="password" id="password">
        <br></br>

        <!-- type="email" -->
        <label for ="email">Email: </label>
        <input type="email" id="email">
        <br></br>

        <!-- type="number" -->
        <label for ="age">Age: </label>
        <input type="number" id="age">
        <br></br>

        <!-- type="radio" -->
        <label for ="gender">Gender: </label>
        <input type="radio" value="male" ><label for ="">Male</label>
        <input type="radio" value="female" ><label for ="">Female</label>
        <!-- here is problem i.e. we are able to select both the options but only one should be selectable so here we use name attribute -->
        <br></br>
        <input type="radio" name="gender" id="male"><label for ="male">Male</label>
        <input type="radio" name="gender" id=""><label for ="">Female</label>
        <!-- so name attribute ensures only one can be selected i.e. they belong to the same group -->

        <!--The another thing is if we want to select an option we have to click on that box but what if we want that option to be selected if we click on the lable or the text. Then here we use the 'for' attribute from lable and id attribute from input.-->

        <!--binding the input to the label-->
        <br></br>
        <input type="radio" name="Gender" id="male" ><label for ="male">Male</label>
        <!-- Checked by default -->
        <input type="radio" name="Gender" id="female"  checked><label for ="female">Female</label>
        <br></br>
        <!-- type='color'-->
        <label for ="favcolor">Favorite Color: </label>
        <input type="color" id="favcolor">
        <br></br>

        <!-- creating dropdown -->
        <label for="paymentoptions">Payment Options: </label>
        <select name="paymentoptions" id="paymentoptions">
            <option value=""></option>
            <option value="creditcard">Credit Card</option>
            <option value="debitcard">Debit Card</option>
            <option value="paypal">Paypal</option>
            <option value="netbanking">Net Banking</option>
        </select>
<br></br>
        <!-- Text area-->
         <label for="message">Write your message here:</label>
        <textarea name="message" placeholder="Enter your message here..." rows="25"cols="50"></textarea>
        <br></br>
        <!-- type="checkbox" -->
        <label for ="">Hobbies: </label>
        <input type="checkbox" id="reading"><label for ="reading">Reading</label>
        <input type="checkbox" id="writing"><label for ="writing">Writing</label>
        <input type="checkbox" id="coding"><label for ="coding">Coding</label>  
        <br><br>
        <input type="reset" value="Reset">
        <input type="submit" value="Submit">
    </form>
```