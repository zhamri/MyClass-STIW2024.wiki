## SECTION B:
### Question 1

Given the following statement of requirements for part of an online ticketing system:

Online train booking system is a system that sells train tickets to a specific destination.  The process begins when the user access the system, a menu display of potential destinations is activated, along with a message to the user to select a destination. Users should select their destination and insert date of travel.  Once a destination has been selected, the system will display amount of charge and users are requested to input their credit card details. Its validity is checked and the user is then requested to input their required personal details including name, personal identification number, email address and phone number.  If one of the information is missing or incorrect format, system will prompt an error message. When the credit transaction has been successfully validated and personal details are completed, then the train ticket is issued.  Then the system will send a message via email and phone to alert the users about their travel details.

<ol type="a">
  <li>Based on the given scenario, input personal details is one of the functional requirement.  Please identify others functional requirements of the system.</li>
  <li>Give TWO potential non-functional requirements for the system.</li>
  <li>Write user and system requirement for functional requirement of “input personal details”.</li>
</ol>

### Question 2

Assume that you as a software tester was asked to conduct white box testing for the following segment of code.  The testing technique to be used is a hybrid testing of Basic Path Testing and Branch Testing methods.
```java
while (x <100) {
    if (a[x] % 2 == 0)  
         parity = 0;
    else
         parity = 1;
    switch (parity) {
      case 0 : println ( “a[“ + x + “] is even”);
      case 1 : println ( “a[“ + x + “] is odd”);
     default : println ( “Unexpected Error”);
    }
   x++;
}
p = true;
```

<ol type="a">
  <li>Draw a control flow graph based on the given code.</li>
  <li>Determine the cyclomatic complexity value.</li>
  <li>Derive a set of basis path based on the value.</li>
</ol>

### Question 3

A software development project involves with 8 main activities (A -> H).  Table 1 shows a list of activities that should be performed to complete a project together with the duration and dependencies of each activity.

#### Table 1

|Activity|Duration (day)|Dependency|
|:--:|:--------:|:---:|
|A|8| |
|B|5|A|
|C|6|A|
|D|8|B, C|
|E|9|C, E|
|F|3|E|
|G|7| |
|H|8|D, F|

<ol type="a">
  <li>Based on the given information, draw the activity network of the project.</li>
  <li>Determine the critical path of the project.</li>
  <li>Due to uncertainty during the development, two activities which are D and E need some extension.  As a project manager, you need to revise the schedule and determine the maximum number of days for activity D and E can be delayed without interrupt the whole project.</li>
</ol>