README – Hospital Management System (Python)

This project is a basic Hospital Management System made using Python. It runs in the terminal and uses a simple menu-based interface. The purpose of making this program is to understand how Python handles data through lists, dictionaries, user-defined functions, and loops. Everything in the program is stored temporarily in memory and is meant for learning, not for real hospital use.

What this program can do

The program allows you to:

Add new patients
Add new doctors
Create appointments by selecting a patient and a doctor
View all patients
View all doctors
View all appointments
Exit the program

All records are stored in three separate lists called patients, doctors, and appointments. Each new entry is saved as a dictionary inside these lists.

User-defined functions in the program

The program uses several custom functions. Each function handles one specific section of the system. Below is a simple explanation of what each function does and how it works while the program is running.

show_menu()

This function only prints the menu options on the screen. It is called every time before asking the user for a choice. It does not take any input and it does not return anything. Its job is just to display the available choices.

New_patient()

This function is used to add a new patient. It asks the user for the patient’s name, age, and problem. After that, it generates a unique ID for the patient. This ID is created by checking the last patient in the list and adding 1 to the previous ID. The details are stored as a dictionary inside the patients list. A confirmation message is shown when the patient is added.

Doctor()

This function works the same way as New_patient(), but for doctor records. It takes the doctor’s name and specialty from the user, then creates a unique doctor ID. The record is stored inside the doctors list. A message is displayed to confirm that the doctor has been saved.

Appointment()

This function links a patient and a doctor together to create an appointment. Before continuing, the function checks if at least one patient and one doctor exist. If not, it stops and asks the user to add the missing data.

If data exists, the function displays all patients and doctors with their IDs. The user is asked to enter a patient ID, a doctor ID, and a date. Using this information, an appointment dictionary is created and stored in the appointments list. A confirmation message is shown afterwards.

view_patients()

This function displays all patient records. If no patient exists, it prints a message saying so. If there are patients, it prints their ID, name, age, and problem one by one.

view_doctors()

This function prints the list of all doctors. If the doctors list is empty, it prints a message. Otherwise, it shows each doctor’s ID, name, and specialty.

view_appointments()

This function prints out all appointments created so far. It checks if the appointments list is empty. If not, it finds the corresponding patient name and doctor name by matching IDs. It then prints the appointment in a readable format with the patient name, doctor name, and date.

How the program runs

The bottom part of the code contains a while loop that runs continuously until the user chooses the exit option. Each time the loop runs, the menu is shown, and the user is asked to enter a number. Based on the number, the program calls the respective function. This makes the program interactive and easy to use.

How to run the program

Save the file in Python.
Open a terminal or command prompt.
Run the file by typing:

python filename.py

You can then follow the menu to use the system.

Purpose of this project

This project was made to practise Python basics, including:

Functions
Lists and dictionaries
Menu-driven programs
Handling user input
Simple data management using IDs

It is a beginner-friendly project and can be improved further by adding file storage, data editing, deleting records, or a graphical interface.# gym-management-system
