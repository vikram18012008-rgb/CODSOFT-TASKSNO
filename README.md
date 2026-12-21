# CODSOFT-TASKSNO
task=1 TO-DO LOST

tasks = []

while True:
    print("\n===== TO-DO LIST =====")
    print("1. Add Task")
    print("2. View Tasks")
    print("3. Update Task")
    print("4. Delete Task")
    print("5. Exit")

    choice = input("Enter your choice: ")

    if choice == "1":
        task = input("Enter new task: ")
        tasks.append(task)
        print("Task added successfully!")

    elif choice == "2":
        print("\nYour Tasks:")
        if len(tasks) == 0:
            print("No tasks available")
        else:
            for i, task in enumerate(tasks, 1):
                print(i, ".", task)

    elif choice == "3":
        for i, task in enumerate(tasks, 1):
            print(i, ".", task)

        num = int(input("Enter task number to update: "))

        if 1 <= num <= len(tasks):
            new_task = input("Enter updated task: ")
            tasks[num - 1] = new_task
            print("Task updated successfully!")
        else:
            print("Invalid task number")

    elif choice == "4":
        for i, task in enumerate(tasks, 1):
            print(i, ".", task)

        num = int(input("Enter task number to delete: "))

        if 1 <= num <= len(tasks):
            tasks.pop(num - 1)
            print("Task deleted successfully!")
        else:
            print("Invalid task number")

    elif choice == "5":
        print("Thank you!")
        break

    else:
        print("Invalid choice")

task=2  CALCULATOR

print("SIMPLE CALCULATOR")

a = float(input("Enter first number: "))
b = float(input("Enter second number: "))

print("1. Addition")
print("2. Subtraction")
print("3. Multiplication")
print("4. Division")

choice = input("Enter your choice: ")

if choice == "1":
    print("Answer =", a + b)

elif choice == "2":
    print("Answer =", a - b)

elif choice == "3":
    print("Answer =", a * b)

elif choice == "4":
    if b == 0:
        print("Cannot divide by zero")
    else:
        print("Answer =", a / b)

else:
    print("Invalid choice")

task=3 PASSWORD GENERATOR

import random
import string

print("PASSWORD GENERATOR")

length = int(input("Enter password length: "))

characters = string.ascii_letters + string.digits + string.punctuation

if length > 0:
    password = ""

    for i in range(length):
        password = password + random.choice(characters)

    print("Generated Password:", password)
else:
    print("Please enter a valid length")