import tkinter as tk
from tkinter import messagebox

class CalculatorApp:
    def __init__(self, root):
        self.root = root
        self.root.title("Colorful Calculator")
        self.last_operation = None  # Track last operation for Enter key

        # Center the window
        window_width = 350
        window_height = 350
        screen_width = root.winfo_screenwidth()
        screen_height = root.winfo_screenheight()
        x = (screen_width - window_width) // 2
        y = (screen_height - window_height) // 2
        root.geometry(f"{window_width}x{window_height}+{x}+{y}")
        root.resizable(False, False)
        root.configure(bg="#f0f0f0")  # Light gray background

        # Font settings
        self.label_font = ("Arial", 12)
        self.result_font = ("Arial", 12, "bold")
        self.button_font = ("Arial", 10)

        # Input fields
        tk.Label(root, text="Enter first number:", font=self.label_font, bg="#f0f0f0").pack(pady=10)
        self.entry1 = tk.Entry(root, font=self.label_font, justify="center")
        self.entry1.pack(pady=5, padx=20)
        self.entry1.bind("<KeyRelease>", self.clear_result_on_input)

        tk.Label(root, text="Enter second number:", font=self.label_font, bg="#f0f0f0").pack(pady=10)
        self.entry2 = tk.Entry(root, font=self.label_font, justify="center")
        self.entry2.pack(pady=5, padx=20)
        self.entry2.bind("<KeyRelease>", self.clear_result_on_input)

        # Bind Enter key to perform last operation
        self.root.bind("<Return>", self.perform_last_operation)

        # Buttons frame
        button_frame = tk.Frame(root, bg="#f0f0f0")
        button_frame.pack(pady=15)

        # Operation buttons
        self.multiply_btn = tk.Button(button_frame, text="Multiply", bg="#ff9800", fg="white", font=self.button_font, width=10, command=self.multiply)
        self.multiply_btn.grid(row=0, column=0, padx=10, pady=5)

        self.divide_btn = tk.Button(button_frame, text="Divide", bg="#2196f3", fg="white", font=self.button_font, width=10, command=self.divide)
        self.divide_btn.grid(row=0, column=1, padx=10, pady=5)

        self.add_btn = tk.Button(button_frame, text="Add", bg="#9c27b0", fg="white", font=self.button_font, width=10, command=self.add)
        self.add_btn.grid(row=1, column=0, padx=10, pady=5)

        self.subtract_btn = tk.Button(button_frame, text="Subtract", bg="#f44336", fg="white", font=self.button_font, width=10, command=self.subtract)
        self.subtract_btn.grid(row=1, column=1, padx=10, pady=5)

        # Clear button
        self.clear_btn = tk.Button(button_frame, text="Clear", bg="#757575", fg="white", font=self.button_font, width=22, command=self.clear)
        self.clear_btn.grid(row=2, column=0, columnspan=2, pady=10)

        # Result label
        self.result_label = tk.Label(root, text="Result:", font=self.result_font, bg="#f0f0f0")
        self.result_label.pack(pady=15)

    def get_numbers(self):
        try:
            num1 = float(self.entry1.get())
            num2 = float(self.entry2.get())
            return num1, num2
        except ValueError:
            messagebox.showerror("Error", "Please enter valid numbers.")
            return None, None

    def multiply(self):
        self.last_operation = self.multiply
        num1, num2 = self.get_numbers()
        if num1 is not None and num2 is not None:
            result = num1 * num2
            self.result_label.config(text=f"Result: {result:.4f}", fg="green")

    def divide(self):
        self.last_operation = self.divide
        num1, num2 = self.get_numbers()
        if num1 is not None and num2 is not None:
            if num2 == 0:
                messagebox.showerror("Error", "Cannot divide by zero.")
                return
            result = num1 / num2
            self.result_label.config(text=f"Result: {result:.4f}", fg="blue")

    def add(self):
        self.last_operation = self.add
        num1, num2 = self.get_numbers()
        if num1 is not None and num2 is not None:
            result = num1 + num2
            self.result_label.config(text=f"Result: {result:.4f}", fg="purple")

    def subtract(self):
        self.last_operation = self.subtract
        num1, num2 = self.get_numbers()
        if num1 is not None and num2 is not None:
            result = num1 - num2
            self.result_label.config(text=f"Result: {result:.4f}", fg="red")

    def clear(self):
        self.entry1.delete(0, tk.END)
        self.entry2.delete(0, tk.END)
        self.result_label.config(text="Result:", fg="black")
        self.last_operation = None

    def clear_result_on_input(self, event):
        self.result_label.config(text="Result:", fg="black")

    def perform_last_operation(self, event):
        if self.last_operation:
            self.last_operation()

# Create and run the application
window = tk.Tk()
app = CalculatorApp(window)
window.mainloop()
