import tkinter as tk
from tkinter import messagebox

# Function to add a task
def add_task():
    task = entry.get()
    if task != "":
        listbox.insert(tk.END, task)
        entry.delete(0, tk.END)
    else:
        messagebox.showwarning("Warning", "Please enter a task.")

# Function to delete selected task
def delete_task():
    try:
        selected = listbox.curselection()[0]
        listbox.delete(selected)
    except IndexError:
        messagebox.showwarning("Warning", "Please select a task to delete.")

# Create main window
root = tk.Tk()
root.title("To-Do List")
root.geometry("300x400")
root.resizable(0, 0)

# Entry field
entry = tk.Entry(root, font="Arial 14")
entry.pack(pady=10, padx=10, fill=tk.X)

# Add Task Button
add_btn = tk.Button(root, text="Add Task", font="Arial 12", command=add_task)
add_btn.pack(pady=5)

# Listbox to display tasks
listbox = tk.Listbox(root, font="Arial 12", height=10, selectbackground="gray")
listbox.pack(pady=10, padx=10, fill=tk.BOTH, expand=True)

# Delete Task Button
delete_btn = tk.Button(root, text="Delete Selected Task", font="Arial 12", command=delete_task)
delete_btn.pack(pady=5)

# Run the app
root.mainloop()
