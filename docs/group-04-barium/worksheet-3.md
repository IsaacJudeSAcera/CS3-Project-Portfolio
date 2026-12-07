# WORKSHEET 3

## UML Class Diagram, Design Explanation, and Approval

### 1. UML Class Diagram (Upload as Separate Image File)

Create your UML Class Diagram using an appropriate diagramming tool.

Your diagram should include:

- Class names
- Attributes
- Methods
- Relationships
- Appropriate UML notation
- Multiplicity/cardinality, where appropriate
  <img width="1086" height="762" alt="image" src="https://github.com/user-attachments/assets/69966bae-437d-4f65-9dc3-3f5e9164db35" />



---

### 2. Explain Your Class Diagram

#### A. Explain Your Classes

| Class | What does it represent? | Why is it needed? |
|---|---|---|
| Teacher | The one who gives the activity. | The class is needed to give and receive activities from a student |
| Student  | The one who receives activities and tasks from the teachers and submits the outputs. | It is needed to receive the activities that the teacher gives, and submit them back. |
| Worksheet | The object to be handed out by the teacher and completed by the students.| It is needed because the objects under this class are used by both teachers and students. |

#### B. Explain Your Relationships

| Relationship | Explanation |
|---|---|
| Association | All relationships between these classes are association because they interact with one another |
|  |  |
|  |  |

#### C. Overall Design Explanation
In this proposed system the teacher class starts by creating a worksheet object then handing it to the student to complete and submit, then the student receives and interacts with the worksheet. Finally the worksheet is marked as complete and submitted to the teacher for grading.

