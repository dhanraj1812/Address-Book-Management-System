
===============================================================================
Project Title   : Address Book Management System.
Author          : Dhanraj Degure
Date            : 6th November 2025
===============================================================================

Description:
    This project implements a simple console-based Address Book Management 
    System in C programming language. It allows users to manage a collection 
    of contacts with details such as name, phone number, and email address.

    The program uses a menu-driven approach where users can:
        1. Create a new contact
        2. Search for an existing contact
        3. Edit contact details
        4. Delete a contact
        5. List all saved contacts
        6. Save contacts to a file
        7. Exit the program

    File Handling:
        - Contacts are saved in a CSV (Comma-Separated Values) file named 
          'contact.csv' and can be reloaded when the program runs again.
        - File operations are handled in file.c and file.h modules.

    Modules Overview:
        1. contact.c / contact.h   → Functions for creating, editing, deleting,
                                     searching, and listing contacts.
        2. file.c / file.h         → Handles saving and reading contacts to/from file.
        3. populate.c / populate.h → Contains helper functions for initialization.
        4. main.c                  → Provides the main menu and integrates all modules.

     Objective:
        - To demonstrate the use of structures, file handling, and modular 
          programming concepts in C.
        - To develop a practical application that manages personal contact data.

    Compilation:
        gcc main.c contact.c file.c populate.c -o addressbook


