# Lists in HTML
- You can create Nested List also i.e. List in List
- ### Unordered List
    - ul : unordered lists
    - li : list Items
    ```HTML
    <!-- Unordered List -->
    <ul>
        <li>English</li>
        <li>Mathematics</li>
        <li>Science</li>
    </ul>
    ```
    ![Unordered List](UnorderedList.png)

    - Type can be disc,circle,square,none

    ```HTML
    <!-- Type Unordered List -->
    <ul type='circle'>
        <li>English</li>
        <li>Mathematics</li>
        <li>Science</li>
    </ul>
    ```
    ![Type In Unordered list](type_in_ul.png)

- ### Ordered List
    - ol : ordered list
    - li : list Items
    - li*3 : gives three li tags

    ```HTML
    <!-- Ordered List -->
     <ol>
        <li>English</li>
        <li>Maths</li>
        <li>Social Science</li>
     </ol>
    ```
    ![Ordered List](OrderedList.png)

    - Reversed ordering
    ```HTML
    <!-- Ordered List -->
     <ol reversed="True">
        <li>English</li>
        <li>Maths</li>
        <li>Social Science</li>
     </ol>
    ```
    ![Reversed Ordered List](Reversed_ordered_list.png)


    - Can we start numbering from anywhere? - Yes

    ```HTML
    <!-- Custom Numbering Ordered List -->
     <ol start='101'>
        <li>English</li>
        <li>Maths</li>
        <li>Social Science</li>
     </ol>
    ```

    ![Custom Numbering in Ordered list](custom_numbering_ol.png)


    - Can we Change bullets here like other than numbering? - Yes
    - Can be numbers,alphabets,roman numbers

    ```HTML
    <!-- Custom TYPE Ordered List -->
     <ol type='A'>
        <li>English</li>
        <li>Maths</li>
        <li>Social Science</li>
     </ol>
    ```

    ![Custom type in ordered list](type_in_ol.png)

    - Also we can use multiple attributes like start,type,reversed at once

- ### Nested Lists
    - we can change type in this also
    - Also we can create ordered list in unordered list or unordered list in ordered list
    ```HTML
    <ol type="A">
        <li>English</li>
        <ol>
            <li>Grammar</li>
            <li>Composition</li>
        </ol>
        <li>Maths</li>
        <li>Social Science</li>
    </ol>
    ```

    ![NestedList](NestedList.png)

- ### Definition List
    - dl : definition list

    ```html
     <!-- Definition List -->
    <h5>Definition List</h5>
    <dl>
        <dt>HTML</dt>
        <dd>Hyper Text Markup Language</dd>
        <dt>CSS</dt>
        <dd>Cascading Style Sheets</dd>
        <dt>JS</dt>
        <dd>JavaScript</dd>
    </dl>
    ```
    ![Definition list](DefinitionList.png)

    - Example is Dictionary

## SHORTCUT
- ol>li*2
    ```HTML
        <ol>
            <li></li>
            <li></li>
        </ol>
    ```

- Use TAB to go from a tag to another to enter values