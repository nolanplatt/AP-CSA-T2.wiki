<h1> General Requirements </h1>

<h2> You will be provided most of the remaining class time and homework time to complete and submit the following: </h2>

<p> Final program code (created independently or collaboratively) </p>

- An individual/pair wiki page with the description and outline of the MVC/Creative process.
-  Ideas, Breakdown, and having three distinct deliveries toward that plan (Phase 1, Phase 2, Final).

<p> This weeks grading will be focussed on idea, breakdown, and having three distinct deliveries toward that plan (Phase 1, Phase 2, Final).  This weeks grading Phase 1 should have design, code plan, and how idea fits into general project. </p>

<h2> Ideas </h2>

- nutrition quiz
- nutrition information page (BMI, nutrition, how to find it, etc.)
- recruitment page(needs login/signup)
- request for recruiting athletes(use database recruitment check)
- scoreboards

<h2> Breakdown </h2>

### MVC (Javascript + HTML)
Calling Javascript function from HTML input (IN HTML):
```
<input id="[javascript variable]" placeholder="wHaTeVer"><br>
```
Calling Javascript function from HTML Button (IN HTML):
```
<button class="btn" onclick="[function name]()">
  [name of button]
</button>

or

<button class="btn" onclick=[function name]();>
  [name of button]
</button>
```
Code Snippet that receives the HTML input (IN JAVASCRIPT):
```
document.getElementById("[javascript variable]").value
```
Javascript function that returns an HTML element (IN JAVASCRIPT):
```
function [function name]() {
  document.getElementById("[html element]").innerHTML = "[stuff to display]";
}
```
HTML element (IN HTML):
```
<p id="[html element]"></p>
```

### MVC (Java + HTML)
HTML input to Java (IN HTML):
```
<input name="[html variable you wish to send to java]" id="wHaTeVeR" autocomplete="off" autofocus>
```
Receive HTML from Java (IN JAVA):
```
@GetMapping("/[name of html page]")
    public String greeting(@RequestParam(name= "[html variable you wish to send to java]", required=false, defaultValue="[default value of html variable if the user didn't input anything]") String [java variable], Model model) {
```
Add HTML elements in Java (IN JAVA):
```
model.addAttribute("[html element]", "[stuff to display]");
```
Send information back to HTML (IN JAVA):
```
return "[name of html page]";
```
HTML element (IN HTML):
```
<p th:text="${[html element]}"></p>
```

<h2> Deliveries </h2>

<h3> nutrition quiz </h3>

<table>
  <tr>
    <th>Code Plan</th>
    <th>Design</th>
    <th>How it fits into the general project</th>
  </tr>
  <tr>
    <td>All java backend code, works on if-statements and conditionals, as well as a do-while statement to randomize but also to make sure it doesn't pick the same question twice.</td>
    <td>Text box for answer input, and a question displayed above. If they answer correctly, display "Correct!" and move on to the next randomized question. If they answer wrong, display "Wrong" and display the same question again.</td>
    <td>This can help athletes with body education, knowing their body and how it relates to the world.</td>
  </tr>
</table>

<h3> User types, recruiter or student(needs login/signup) </h3>

<table>
  <tr>
    <th>Code Plan</th>
    <th>Design</th>
    <th>How it fits into the general project</th>
  </tr>
  <tr>
    <td>allow different types of users with signup to be a student or recruiter for recruitment, if available.</td>
    <td>use java backend to identify user type and use it to define what their account can do</td>
    <td>recruitment of student athletes for better opportunities.</td>
  </tr>
</table>

<h3> request for recruiting athletes </h3>

<table>
  <tr>
    <th>Code Plan</th>
    <th>Design</th>
    <th>How it fits into the general project</th>
  </tr>
  <tr>
    <td>allows student users to decide who is requesting to recruit them with java for backend and javascript for updating</td>
    <td>recruiters will be able to press a recruit button on a athlete card on a recruitment page compared with database "recruited?" data</td>
    <td>allows student athletes to benefit from recruitment for more athletic opportunities</td>
  </tr>
</table>

<h3> scoreboards </h3>

<table>
  <tr>
    <th>Code Plan</th>
    <th>Design</th>
    <th>How it fits into the general project</th>
  </tr>
  <tr>
    <td>Use Javascript for the Timer, use Java backend for team scores. Timer is Async in minutes/seconds</td>
    <td>Two score areas: Home and Guest, can add points to each side. Timer can be set and runs asyncronously</td>
    <td>A sample scoreboard used to simulate a real billboard during a practice game.</td>
  </tr>
</table>