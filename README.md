# -python-aiml-assignment-week-2

This termwork contains four Python exercises focused on building essential programming skills for Data Science, Artificial Intelligence, and Machine Learning. The exercises cover date/time processing, mathematical logic, file handling, data analysis using NumPy/Pandas, and API-based data retrieval.

Exercise 1 — Age Calculator

This program asks the user to enter their birthdate in mm/dd/yyyy format.
It validates the date, calculates the user's current age in years, and converts the date into dd/mm/yyyy (European format).
The script includes error handling to manage invalid inputs, incorrect date formats, or non-existent dates, ensuring smooth execution for all users.

Exercise 2 — Prime Number Generator

This program accepts a start and end value from the user and validates that both are positive integers.
It then generates all prime numbers within the given range.
Prime numbers are displayed neatly, with a maximum of 10 numbers per line for readability.
The script handles negative numbers, non-integer inputs, and incorrect ranges through proper error checks.

Exercise 3 — Student Marks Processor

This exercise reads student data from an input file containing registration numbers and marks.
It computes each student’s overall score using predefined weightages and assigns grades based on scoring rules.
The processed results are stored in a structured NumPy array, sorted by performance, and written to an output file.
The script also prints grade statistics such as highest score, lowest score, and grade distribution.
Comprehensive error handling manages missing files, corrupted data, or formatting issues.

Exercise 4 — Weather Data Fetcher & Analyzer

This program retrieves real-time weather information for any city using the OpenWeatherMap API.
It analyzes temperature, humidity, and wind speed to generate a summarized weather report, classifying conditions as Cold, Mild, or Hot, with extra alerts for high wind or humidity.
All fetched data is logged into a CSV file using a dedicated logging function.
The program includes safe handling for invalid city names, API failures, and network issues.
