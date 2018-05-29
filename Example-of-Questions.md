
## SECTION A:

1. There are two types of software product: generic and customized products.  Briefly describe the difference between these products.
1. What is a software engineering code of ethics?
1. Suggest the most appropriate generic software process model that might be used as a basis for managing the development of the following systems:
   <ol type="a">
      <li>An automatic train control system.</li>
      <li>A portal for campus management system which consists of several sub systems.</li>
      <li>A student account payment system that replaces an existing system.</li>
    </ol>

1. Describe TWO (2) reasons why incremental software development could be very effectively used for customers who do not have a clear idea about the systems needed and reducing risk of software failure.
1. For what types of system are agile approaches to development particularly likely to be successful?
1. Explain why it is important to make a distinction between developing the user requirements and developing system requirements in the requirements engineering process.
1. Briefly explain why testing can only detect the presence of errors, not their absence.
1. Briefly explain the different between regression testing and stress testing.
1.	Briefly describe the role of project manager.
1. What estimates have to be produced by software project managers?
1. Give TWO strategies for software pricing and briefly explain one of the strategies.
1. Briefly describe THREE main activities of quality management.
1. Briefly describe the different between product and process standards that may be defined during the quality management process.
1. Describe the meaning of application security engineering.
1. Explain how the complementary strategies of resistance, recognition and recovery may be used to enhance the survivability of a system.
1. Describe the role of a change control board or product development group.
1. Briefly describe the difference between a system version and a system release.
1. Give TWO factors that affect software product quality?
1. Give a reason why software system that is used in a real-world environment must change or become progressively less useful.
1. Three main types of software maintenance are corrective, adaptive and perfective. Describe each of these type.




---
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