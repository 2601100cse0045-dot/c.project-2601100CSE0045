Event Registration & Check-in List

1. Project Overview

This project is a simple C language program used to manage event participant registrations and attendance check-ins.

It stores participant names and college/department details using arrays and tracks attendance using 0 and 1.

2. Objectives

- Register participants for an event.
- Store participant names and college details.
- Mark participants as checked-in.
- Search participants by name or registration number.
- Display event registration summaries.
- Show participants who have not checked-in.

3. Technologies Used

- Programming Language: C
- Compiler: GCC
- Concepts: Arrays, Strings, Loops, Conditional Statements and Switch Case.

4. Data Structures Used

- "attendeeNames[80][40]" – Stores participant names.
- "org[80][35]" – Stores college/department names.
- "checkedIn[80]" – Stores attendance status.
- "maxCapacity" – Maximum number of participants.
- "regCount" – Total registered participants.

5. Features

1. Register Participant
2. Check-in Participant
3. Search by Name
4. Search by Registration Number
5. Display Event Summary
6. Display Pending Check-ins
7. Capacity Validation

6. Attendance Status

- "0" – Not Checked-in
- "1" – Checked-in

7. How to Run the Program

Step 1: Save the program as "event.c".

Step 2: Open the terminal.

Step 3: Compile the program:

gcc event.c -o event

Step 4: Run the program:

./event

8. Expected Output

--- EVENT REGISTRATION ---
1. Register Participant
2. Check-in Participant
3. Display Summary
4. Exit

9. Limitations

- Maximum capacity is 80 participants.
- Data is not permanently stored.
- Participant names are searched using exact matching.

10. Conclusion

This project helps manage event registrations and attendance easily using basic C programming concepts. It demonstrates the practical use of arrays, strings, searching and conditional statements.
