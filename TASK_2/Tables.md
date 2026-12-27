# Tables in HTML
-  ```<table>``` is used to define table.
- ```<tr>``` (tr: table row) create table row
- ```<td>``` (td: table data) used to enter table data or table column.
- ```<th>``` (th: table heading) used to give heading to a column in table.
- ```<thead>``` (thead: table header) 
-  ```<tbody>``` table body
- ```<tfoot>``` table footer
- ```<caption>``` provides caption to the table


```HTML
<!--Table-->
<table border="1">
        <thead>
            <tr>
                <th>Name</th>
                <th>Class</th>
                <th>Grade</th>
            </tr>
            </th>
        </thead>
        <tbody>
            <tr>
                <td>Pradeep</td>
                <td>12</td>
                <td>A</td>
            </tr>
            <tr>
                <td>Monika</td>
                <td>12</td>
                <td>B</td>
            </tr>
            <tr>
                <td>Sunita</td>
                <td>12</td>
                <td>C</td>
            </tr>
        </tbody>
        <tfoot>
            <tr>
                <td colspan="3">Total Students: 3</td>
            </tr>
        </tfoot>
    </table>
```

![Table](Table.png)
- ```<colgroup> and <col> ``` given below code

```HTML
 <table border="1">
        <colgroup>
            <col span="1" style="background-color: lightgray">
            <col span="1" style="background-color: lightblue">
        </colgroup>
        <caption>Another Table</caption>
        <tr>
            <th>Header 1</th>
            <th>Header 2</th>
            <th>Header 3</th>
        </tr>
        <tr>
            <td>Data 1</td>
            <td>Data 2</td>
            <td>Data 3</td>
        </tr>
        <tr>
            <td>Data1</td>
            <td>Data2</td>
            <td>Data3</td>
        </tr>
    </table>
```
![COLGROUP](COLGROUP.png)

- Attributes like ```<rowspan=''>``` and ```<span=''>``` can be used with ```<tr>``` or ```<td>``` tag
```HTML

<!--ROWSPAN AND COLSPAN TAG-->
    <!-- ROWSPAN-->
     <br>
     <br>
    <table border="1">
        <caption>Rowspan Example</caption>
        <tr>
            <th>HEADER 1</th>
            <th>HEADER 2</th>
            <th>HEADER 3</th>
        </tr>
        <tr >
            <td rowspan="2">data1</td>
            <td>data2</td>
            <td>data3</td>
        </tr>
        <tr >
            <td>data4</td>
            <td>data5</td>
        </tr>
    </table>
    <!-- COLSPAN-->
      <br>
     <br>
     <table border="1">
        <caption>COLSPAN</caption>
        <tr>
            <th>HEADER 1</th>
            <th>HEADER 2</th>
            <th>HEADER 3</th>
        </tr>
        <tr >
            <td colspan="2">data1</td>
            <td>data2</td>
           
        </tr>
        <tr >
            <td>data4</td>
            <td>data5</td>
            <td>data6</td>
        </tr>
    </table>
```

![colrowspan](span.png)

# Shortcuts

- ```tr>td*4``` gives:
```HTML
<tr>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
</tr>
```

- ```tr*3>td*3``` gives:
```HTML
<tr>
            <td></td>
            <td></td>
            <td></td>
        </tr>
        <tr>
            <td></td>
            <td></td>
            <td></td>
        </tr>
        <tr>
            <td></td>
            <td></td>
            <td></td>
        </tr>
```