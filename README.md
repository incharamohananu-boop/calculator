# calculator
from tkinter import *
from tkinter import messagebox

# ---------------- Functions ----------------

def add():
    try:
        result = float(num1.get()) + float(num2.get())
        output.config(text="Result: " + str(result))
    except:
        messagebox.showerror("Error", "Please enter valid numbers")

def subtract():
    try:
        result = float(num1.get()) - float(num2.get())
        output.config(text="Result: " + str(result))
    except:
        messagebox.showerror("Error", "Please enter valid numbers")

def multiply():
    try:
        result = float(num1.get()) * float(num2.get())
        output.config(text="Result: " + str(result))
    except:
        messagebox.showerror("Error", "Please enter valid numbers")


def clear():
    num1.delete(0, END)
    num2.delete(0, END)
    output.config(text="Result: ")

# ---------------- Main Window ----------------

root = Tk()
root.title("##..SIMPLE CALCULATOR##..")
root.geometry("400x500")
root.config(bg="#D6EAF8")
root.resizable(False, False)

# ---------------- Heading ----------------

Label(
    root,
    text="@SIMPLE CALCULATOR",
    font=("Arial", 20, "bold"),
    bg="#2874A6",
    fg="white",
    pady=10
).pack(fill=X)

# ---------------- First Number ----------------

Label(
    root,
    text="Enter First Number",
    font=("Arial", 12),
    bg="#D6EAF8"
).pack(pady=10)

num1 = Entry(
    root,
    font=("Arial", 14),
    width=20,
    justify="center"
)
num1.pack()

# ---------------- Second Number ----------------

Label(
    root,
    text="Enter Second Number",
    font=("Arial", 12),
    bg="#D6EAF8"
).pack(pady=10)

num2 = Entry(
    root,
    font=("Arial", 14),
    width=20,
    justify="center"
)
num2.pack()

# ---------------- Buttons ----------------

Frame1 = Frame(root, bg="#D6EAF8")
Frame1.pack(pady=20)

Button(
    Frame1,
    text="Add",
    width=12,
    bg="#2ECC71",
    fg="white",
    font=("Arial", 11, "bold"),
    command=add
).grid(row=0, column=0, padx=10, pady=10)

Button(
    Frame1,
    text="Subtract",
    width=12,
    bg="#F39C12",
    fg="white",
    font=("Arial", 11, "bold"),
    command=subtract
).grid(row=0, column=1, padx=10, pady=10)

Button(
    Frame1,
    text="Multiply",
    width=12,
    bg="#3498DB",
    fg="white",
    font=("Arial", 11, "bold"),
    command=multiply
).grid(row=1, column=0, padx=10, pady=10)


Button(
    root,
    text="Clear",
    width=15,
    bg="#E74C3C",
    fg="white",
    font=("Arial", 11, "bold"),
    command=clear
).pack(pady=10)

Button(
    root,
    text="Exit",
    width=15,
    bg="black",
    fg="white",
    font=("Arial", 11, "bold"),
    command=root.destroy
).pack()

# ---------------- Result ----------------

output = Label(
    root,
    text="Result: ",
    font=("Arial", 16, "bold"),
    bg="#D6EAF8",
    fg="blue"
)
output.pack(pady=30)

# ---------------- Run Window ----------------

root.mainloop()
