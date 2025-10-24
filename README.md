# Function-add-new-task
def add_task(task):     with open("tasks.txt", "a") as f:         f.write(task + "\n")     print(f"Task added: {task}")
