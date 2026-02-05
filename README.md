# Python Core Test 1

## Advanced Library Management System – Data Structures

**Edition**

**Duration:** 3–4 hours  
**Marks:** 100  
**Level:** Intermediate–Advanced  

---

## Problem Statement

You are building a Library Management System for a small community library. The system should  
work entirely in the terminal and allow the librarian to perform various operations. This project will  
test your skills in control flow, loops, functions, file handling, and Python data structures.

---

## Requirements

• Store books as a list of dictionaries with keys: id (int), title (str), author (str), available (bool).  
• Save all data in 'library_data.json' so the library persists between runs.  
• Implement menu-driven functionalities to: Add Book, View Books, Borrow Book, Return Book,  
Search Books.  
• Validate all inputs (no negative IDs, no empty titles).  
• Use separate functions for each feature.  

---

## Data Structure Enhancements

• Use a Set to store all unique authors and display them sorted alphabetically.  
• Use a list of Tuples (book_id, title) for sorting and searching.  
• Maintain a Borrowed Books Queue (FIFO) using a list.  
• Maintain a Recently Returned Books Stack (LIFO) using a list.  
• Add a feature to display books sorted by title using sorted().  
• Implement manual Linear Search for keyword in title/author without using 'in'.  
• Create a dictionary comprehension for {title: status} of only available books.  
• Implement Binary Search for title when list is sorted (no built-in find/index).  

---

## Menu Example

1. Add Book  
2. View Books  
3. Borrow Book  
4. Return Book  
5. Search Books  
6. View Authors (Set)  
7. View Borrow Queue  
8. View Recently Returned Stack  
9. View Books Sorted by Title  
10. Available Books Dictionary  
11. Exit  

---

## Example Output

Unique Authors: {'Paulo Coelho', 'Eric Matthes', 'J.K. Rowling'}  
Borrow Queue: [2, 5, 1]  
Recently Returned Stack: [3, 1]  
Books Sorted by Title:  
1 The Alchemist Paulo Coelho Available  

5 Harry Potter J.K. Rowling Borrowed  
2 Python Crash Course Eric Matthes Available  
Available Books Dictionary:  
{'The Alchemist': 'Available', 'Python Crash Course': 'Available'}  

---

## Skills Tested

• Core Python: if/else, loops, functions, file handling  
• Data Structures: lists, dicts, sets, tuples, stacks, queues  
• Algorithms: sorting, searching (linear & binary)  
• Real-world thinking: persistent storage, menu-driven app  
• Code structuring: modular functions, reusable code  
