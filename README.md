📒 Personal Address Book (C++ Project)

This is a simple Contact Management System written in C++.
It allows users to add, view, search, edit, and delete contacts using file handling.
All contact information is stored in a text file (mycontacts.txt) so that it persists between runs.

🚀 Features

➕ Add a New Contact
Enter first name, last name, phone number, email, and address.
Contacts are stored in a text file.

📋 List All Contacts
Display all saved contacts in a formatted way.

🔍 Search for a Contact
Search using:

Phone number

First name

Last name

🗑️ Delete a Contact
Remove a contact by searching with phone number, first name, or last name.

✏️ Edit a Contact
Update details of an existing contact.

💾 File Storage
Contacts are saved in mycontacts.txt for persistence.

🛠️ How It Works

The program uses a class contact with attributes:

fname (First Name)

lname (Last Name)

phone_number

email

address

File handling (fstream) is used to:

Append new contacts (ios::app)

Read existing contacts

Rewrite file when editing or deleting contacts

The main menu provides options to perform all actions interactively.

📂 File Structure
project-folder/
│
├── mycontacts.txt   # Stores saved contacts (auto-generated)
├── main.cpp         # Source code (your file)
└── README.md        # Project documentation

▶️ Usage

Compile the program

g++ main.cpp -o addressbook


Run the program

./addressbook


Follow the menu options to add, list, search, delete, or edit contacts.

📌 Example

Main Menu:

[1] Add a new Contact
[2] List all Contacts
[3] Search for contact
[4] Delete a Contact
[5] Edit a Contact
[0] Exit


If you choose 1, you can add details like:

Enter first name : John
Enter last name  : Doe
Enter phone number : 123456789
Enter email address : john@example.com
Enter address : NY


Saved in mycontacts.txt as:

John
Doe
123456789
john@example.com
NY

📖 Requirements

C++ compiler (e.g., g++, clang++, or MSVC)

Works on Windows, Linux, and macOS

Uses <conio.h> → For getch(), works best on Windows.

On Linux/macOS, you can remove #include <conio.h> and replace getch() with cin.get().

🔮 Future Improvements

Store contacts in CSV or JSON instead of plain text.

Add input validation (e.g., valid phone/email format).

Implement GUI version (Qt/GTK).

Encrypt contact data for privacy.

👨‍💻 Author

Developed as a C++ file handling project for learning purposes.

Suitable for beginners in C++, especially for practicing OOP + File I/O.
