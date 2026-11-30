# Project-2-Smart-Campus-Navigation-and-Facility-Analytics-System

# Overview 
The Smart Campus Navigation and Facility Analytics System is
a C++ application designed to manage campus facilities, building
connections, and academic departments

3 main data structures used:
- Custom Hash Table for storing and searching facility ID's
- Undirected graph for representing campus buildings and connections
- General tree for organizing academic departments

Menu-driven interface program that reads information from the text facilities
and allows users to interact with the data

# Structure
Directory:

-- Include/ : header files (.hpp)
-- src/     : Implementation files (.cpp)
-- data/    : input files 
-- testdata/ : adiitional test cases
-- README.text
-- CONTRIBUTIONS.txt : Team member contribution to project summary
-- Design_document.txt : Data structures, algorithms and design decisions
-- test_results.txt    : Test Scenarios
-- .gitignore          : excludes compiled executables and object files 

Structure:
-- FileLoading.cpp:

-- Handles reading data from the four input files using ifstream
and getline(). Each record is stored with its original line number
using the InputLine structure.

-- Skips empty lines and comments, removes leading and trailing
whitespace, and reports an error if a file cannot be opened.

-- main.cpp:

-- Serves as the starting point of the program and connects
the different modules together.

-- Handles loading data, validating building and connection records,
displaying load summaries, and running the main menu.

-- The menu allows users to display campus connections, view graph
statistics, and find reachable buildings using BFS. Other features...

-- FacilityDatabase.cpp : Stores facility records containing an ID, facility name, building name,
and category. Responsible for validating facility records, displaying facilities and searching by 
facility ID. Implements linear search to allow users to search for facilities by their complete 
name or category. Also generates a facility category report that groups facilities by category, calculates
the number of facilities in each category, and displays their percentages to one decimal place. 

-- HashTable.cpp : Uses facility ID as keys and facility positions as values. Uses custom hash strings
function and seperate chaining with buckets to handle collisions. Hash function uses the formula : hash = (hash * 31 + character) % capacity
Seperate chaining allows multiple facility records to be stored in the same bucket. A collision is counted
when a new facility ID is successfully inserted into a bucket that already contains an entry. Default capacity of 17 buckets.
Facility ID's are normalized to uppercase before hashing, inserting, and searching. 

-- CampusGraph.cpp : Campus Graph represents buildings as vertices and direct walkways as 
undirected edges. Displays building connectiosn, calculating graph counts and degrees, and
using Breadth First Search (BFS). The campus graph uses an adjancency list to store neighboring buildings.
Graph also implements shortest-path navigation using BFS with parent tracking and a connectivity report.

-- DepartmentTree.cpp : The tree represents the academic department hierarchy using a General
tree. Includes adding departments, searching for departments, displaying the hierarchy, performing
preorder traversal, postorder, level-order (using a queue), and department statistics.


Input Files:

-- buildings.txt   : Contains the names of campus buildings.
-- connections.txt : Contains pairs of connected buildings separated by |.
-- facilities.txt  : Contains facility IDs, names, buildings, and categories.
-- departments.txt : Contains department names and their parent departments.

-- The files are loaded from the data/ directory in the following order:
buildings.txt, connections.txt, facilities.txt, departments.txt.

Compiling and Running the Program:

-- Open a terminal in the Project2 directory.
g++ -std=c++17 -Wall -Wextra -Iinclude src/*.cpp -o campus

Then:
 ./campus data

Optional Data Directory:
-- By default, the program reads data from the data/ folder.
-- A different data directory can be provided through a
command-line argument for testing purposes.

-- Example:
./campus testdata/tree_root_only

-- This allows the program to run using another set of input
files without changing the source code.


Final Menu Options:


1. View all facilities
2. Search facility by ID
3. Search facility by name
4. Search facility by category
5. View campus graph
6. Display graph counts and degrees
7. Find reachable buildings (BFS)
8. Find shortest path (BFS)
9. Add department
10. Search department
11. Display department hierarchy
12. Run preorder traversal
13. Run postorder traversal
14. Run level-order traversal
15. Department statistics
16. Facility category report
17. Graph connectivity report
18. Exit 




GitHub Repository Link: https://github.com/Emman03-tech/Project2.git