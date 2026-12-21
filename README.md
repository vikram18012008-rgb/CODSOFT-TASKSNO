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