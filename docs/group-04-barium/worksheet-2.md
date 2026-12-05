# WORKSHEET 2
## Identify Objects, Classes, and Relationships

**Instructions:** Use the process and proposed system from Worksheet 1 to complete this worksheet.

---

## Part 1. Identify the Objects

Identify the important people, things, records, transactions, or concepts that your proposed system needs to represent.

**Guide Question:**

If you were going to create a program for this process, what things would the program need to represent?

| No. | Object | Description |
|:---:|---|---|
| 1 |Teacher |Creates worksheets/activities and receives submissions from the pigeon hole. |
| 2 |Student |Completes the activities/worksheets. Contains grade level and submission status. |
| 3 |Worksheet |The creation of the teacher to be completed and submitted by the student. |


### Object Evaluation

For each identified object, ask:

- Does it play an important role in the process?
- Does it contain information?
- Does it perform an action?
- Does it interact with another object?
- Does the proposed system need to keep track of it?

**Reminder:** Remove objects that are not necessary for your proposed system.

---

## Part 2. Analyze Object Interactions

Determine how your identified objects interact with one another.

**Example:** `Student → submits → Request`

| No. | Object 1 | Interacts | Object 2 |
|:---:|---|---|---|
| 1 |Student |Does |Worksheet |
| 2 |Teacher |Gives |Worksheet |
---

## Part 3. Identify Possible Classes

Determine which objects can become classes in your proposed system.

Not every object needs to become a class. Choose only the objects that are important to your proposed system.

| No. | Class | What does it represent? |
|:---:|---|---|
| 1 |Teacher |The one who gives the activity.|
| 2 |Student |The one who receives activities and tasks from the teachers and submits the outputs.|
| 3 |Activity |The object to be handed out by the teacher and completed by the students.  |


---

## Part 4. Class Analysis

Analyze the attributes and methods of each identified class.

### Class No. 1

**Class Name:** Teacher

**Purpose:**  
Gives and collects the worksheets from students.

#### Attributes

| Attribute | Description |
|---|---|
|Name|Identify Teachers|
|Subject|Identify what subject the teacher teaches|
|Grade Level|Identify what grade level they are responsible for|

#### Methods

| Method Name | What does it do? |
|---|---|
|Set name|Sets the name |
|Get name|Gets the name |
|Get subject |Gets the subject|
|Set subject |Sets the subject|
|Get grade level |Gets the grade level|
|Set grade level |Sets the grade level|
|Give worksheet to student |Gives the work to the student to be done |
|Collect worksheet    |Collect worksheet from pigeon hole, if the pigeon hole is available|


---

### Class No. 2

**Class Name:** Student

**Purpose:**  
Be the one doing the receiving the homework, completes it, and submits it back.

#### Attributes

| Attribute | Description |
|:---|---|
|Name |Identifies the student |
|Grade Level |The grade level of the student |


#### Methods

| Method Name | What does it do? |
|---|---|
|Name Getter |Gets name |
|Name setter |Sets name |
|Set Grade level |Sets grade level |
|Get Grade level |Gets grade level |
|Do worksheet |Check if the worksheet is actually assigned to the student, makes the student finish the worksheet, marks it done |
|Pass worksheet |Passes worksheet to the pigeon hole, if the pigeon hole is available|


---
### Class No. 3

*Class Name:** Worksheet

**Purpose:**  
The activity that the teachers gives to the students as homework or assessments, and can be received back after the students submits.

#### Attributes

| Attribute | Description |
|:---|---|
|Name |Identifies the worksheet |
|Subject| The worksheet's subject|
|Is Done? |Identifies if the worksheet is done by the student|
|Owner Student| Identifies who is assigned this piece of work|

#### Methods

| Method Name | What does it do? |
|---|---|
|Name Getter| Gets name|
|Name setter| Sets name|
|Get subject| Gets subject|
|Set subject| Sets subject|
|Owner Getter| Gets owner|
|Owner Setter| Sets owner|
|Uncomplete| Unmarks the worksheet as done|

**Additional Classes:** Add another copy of the Class Analysis section for each additional class you identify.

**Reminder:** Keep your project simple. Avoid creating unnecessary classes.

---

## Part 5. Identify Class Relationships

Determine how your identified classes are related to one another.

| No. | Class 1 | Relationship | Class 2 | Why are they related? |
|:---:|---|---|---|---|
| 1 |Student |Association |Worksheet |Student does worksheet, worksheet remains independent |
| 2 |Teacher |Association |Worksheet |Teacher gives the worksheet to students, worksheet remains independent |


### Relationship Types

| Relationship | Description |
|---|---|
| **Association** | Two classes interact with one another. |
| **Aggregation** | One class groups or contains objects that can exist independently. |
| **Composition** | One class strongly owns another object. |
| **Inheritance** | One class is a specialized version of another class. |

**Reminder:** Use only the relationship types that make sense for your proposed system. Not all relationship types are required.
