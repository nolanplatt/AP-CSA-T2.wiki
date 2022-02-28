You will be provided most of the remaining class time and homework time to complete and submit the following: 

Final program code (created independently or collaboratively) 
A video that displays the running of your program and demonstrates functionality you developed (independent) 
Wiki with design ideas and usage (created independently)

**Ideas**
1. Profile Page
- Example profile page based on the person SQL model [here](https://github.com/nolanplatt/AP-CSA-T2/blob/main/src/main/java/com/nighthawk/csa/data/SQL/Person.java)
- An example URL would look like `https://nighthawkrecruiting.tk/player?id=1`
- Query the database with the given ID, return JSON data, JSON data is parsed and formatted into HTML to be displayed on the profile page. 
[Example Profile Design](https://www.figma.com/file/VnCPlGrckCOZvVugTwLjHX/Nighthawk-Recruiting?node-id=102%3A2)
2. Profile List
- Display all profiles in a table using axios and javascript's `appendChild` method. 
- something like this:
```js
var tableRef = document.getElementById('playerTable');
var newRow = tableRef.insertRow(-1);
var nameCell = newRow.insertCell(0);
var name = document.createTextNode(resp.data[i].name);
nameCell.appendChild(name);
```