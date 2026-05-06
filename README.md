# 67676767
password_generator/
├── password_generator.py   # Главный файл приложения
├── password_history.json   # Файл с историей (создаётся автоматически)
├── .gitignore
└── README.md

import tkinter as tk
from tkinter import ttk, messagebox
import random
import string
import json
import os
from datetime import datetime

HISTORY_FILE = "password_history.json"


class PasswordGenerator:
    def __init__(self, root):
        self.root = root
        self.root.title("Random Password Generator - Генератор паролей")
        self.root.geometry("750x600")
        self.root.resizable(True, True)

        # История паролей
        self.history = []
        self.load_history()

        # Создание интерфейса
        self.create_widgets()
        self.update_history_table()

    def create_widgets(self):
        # Главная рамка
        main_frame = ttk.Frame(self.root, padding="10")
        main_frame.pack(fill="both", expand=True)

        # ===== Рамка настроек =====
        settings_frame = ttk.LabelFrame(main_frame, text="Настройки пароля", padding="10")
        settings_frame.pack(fill="x", pady=(0, 10))

        # Ползунок длины пароля
        ttk.Label(settings_frame, text="Длина пароля:").grid(row=0, column=0, sticky="w", pady=5)
        self.length_var = tk.IntVar(value=12)
        self.length_slider = ttk.Scale(settings_frame, from_=4, to=32, orient="horizontal",
                                       variable=self.length_var, command=self.update_length_label)
        self.length_slider.grid(row=0, column=1, sticky="ew", padx=(10, 10), pady=5)
        self.length_label = ttk.Label(settings_frame, text="12")
        self.length_label.grid(row=0, column=2, padx=(0, 10))

        # Чекбоксы для выбора символов
        self.use_lowercase = tk.BooleanVar(value=True)
        self.use_uppercase = tk.BooleanVar(value=True)
        self.use_digits = tk.BooleanVar(value=True)
        self.use_special = tk.BooleanVar(value=False)

        ttk.Checkbutton(settings_frame, text="Строчные буквы (a-z)", variable=self.use_lowercase).grid(row=1, column=0, sticky="w", pady=3)
        ttk.Checkbutton(settings_frame, text="Заглавные буквы (A-Z)", variable=self.use_uppercase).grid(row=2, column=0, sticky="w", pady=3)
        ttk.Checkbutton(settings_frame, text="Цифры (0-9)", variable=self.use_digits).grid(row=1, column=1, sticky="w", pady=3)
        ttk.Checkbutton(settings_frame, text="Спецсимволы (!@#$%^&*)", variable=self.use_special).grid(row=2, column=1, sticky="w", pady=3)

        # Рамка для отображения сгенерированного пароля
        password_frame = ttk.LabelFrame(main_frame, text="Сгенерированный пароль", padding="10")
        password_frame.pack(fill="x", pady=(0, 10))

        self.password_var = tk.StringVar()
        self.password_entry = ttk.Entry(password_frame, textvariable=self.password_var, font=("Courier", 12, "bold"),
                                        state="readonly", justify="center")
        self.password_entry.pack(fill="x", padx=5, pady=5)

        # Кнопка генерации
        self.generate_btn = ttk.Button(password_frame, text="🔐 Сгенерировать пароль",
                                       command=self.generate_password, style="Accent.TButton")
        self.generate_btn.pack(pady=5)

        # Кнопка копирования
        self.copy_btn = ttk.Button(password_frame, text="📋 Скопировать в буфер обмена",
                                   command=self.copy_to_clipboard)
        self.copy_btn.pack(pady=5)

        # Рамка с индикатором надёжности
        strength_frame = ttk.Frame(password_frame)
        strength_frame.pack(fill="x", pady=5)
        ttk.Label(strength_frame, text="Надёжность:").pack(side="left", padx=5)
        self.strength_label = ttk.Label(strength_frame, text="", font=("Arial", 10, "bold"))
        self.strength_label.pack(side="left", padx=5)

        # ===== Рамка истории =====
        history_frame = ttk.LabelFrame(main_frame, text="История паролей", padding="10")
        history_frame.pack(fill="both", expand=True)

        # Таблица истории
        columns = ("ID", "Пароль", "Длина", "Символы", "Дата создания")
        self.tree = ttk.Treeview(history_frame, columns=columns, show="headings", height=8)

        self.tree.heading("ID", text="№")
        self.tree.heading("Пароль", text="Пароль")
        self.tree.heading("Длина", text="Длина")
        self.tree.heading("Символы", text="Использованные символы")
        self.tree.heading("Дата создания", text="Дата создания")

        self.tree.column("ID", width=40, anchor="center")
        self.tree.column("Пароль", width=200, anchor="w")
        self.tree.column("Длина", width=60, anchor="center")
        self.tree.column("Символы", width=200, anchor="w")
        self.tree.column("Дата создания", width=150, anchor="center")

        scrollbar = ttk.Scrollbar(history_frame, orient="vertical", command=self.tree.yview)
        self.tree.configure(yscrollcommand=scrollbar.set)
        self.tree.pack(side="left", fill="both", expand=True)
        scrollbar.pack(side="right", fill="y")

        # Кнопки управления историей
        history_buttons_frame = ttk.Frame(history_frame)
        history_buttons_frame.pack(fill="x", pady=(10, 0))

        self.clear_history_btn = ttk.Button(history_buttons_frame, text="🗑 Очистить историю",
                                            command=self.clear_history)
        self.clear_history_btn.pack(side="left", padx=5)

        self.save_history_btn = ttk.Button(history_buttons_frame, text="💾 Сохранить историю",
                                           command=self.save_history)
        self.save_history_btn.pack(side="left", padx=5)

        # Генерация первого пароля
        self.generate_password()

    def update_length_label(self, *args):
        """Обновление отображения длины пароля"""
        self.length_label.config(text=str(int(self.length_var.get())))

    def get_character_set(self):
        """Получение набора символов на основе выбранных опций"""
        chars = ""
        if self.use_lowercase.get():
            chars += string.ascii_lowercase
        if self.use_uppercase.get():
            chars += string.ascii_uppercase
        if self.use_digits.get():
            chars += string.digits
        if self.use_special.get():
            chars += "!@#$%^&*()_+-=[]{}|;:,.<>?"

        return chars

    def check_password_strength(self, password):
        """Оценка надёжности пароля"""
        length = len(password)
        has_lower = any(c.islower() for c in password)
        has_upper = any(c.isupper() for c in password)
        has_digit = any(c.isdigit() for c in password)
        has_special = any(c in "!@#$%^&*()_+-=[]{}|;:,.<>?" for c in password)

        score = 0
        if length >= 8:
            score += 1
        if length >= 12:
            score += 1
        if has_lower:
            score += 1
        if has_upper:
            score += 1
        if has_digit:
            score += 1
        if has_special:
            score += 2

        if score <= 3:
            return ("Слабый 🔴", "red")
        elif score <= 5:
            return ("Средний 🟡", "orange")
        else:
            return ("Сильный 🟢", "green")

    def generate_password(self):
        """Генерация случайного пароля"""
        length = int(self.length_var.get())
        chars = self.get_character_set()

        # Проверка: выбран ли хотя бы один тип символов
        if not chars:
            messagebox.showerror("Ошибка", "Выберите хотя бы один тип символов для генерации пароля!")
            return

        # Проверка: длина не должна быть меньше количества типов символов
        if length < 4:
            messagebox.showerror("Ошибка", "Минимальная длина пароля - 4 символа!")
            return

        # Генерация пароля с гарантией использования всех выбранных типов
        password = []
        selected_types = []

        if self.use_lowercase.get():
            selected_types.append(string.ascii_lowercase)
            password.append(random.choice(string.ascii_lowercase))
        if self.use_uppercase.get():
            selected_types.append(string.ascii_uppercase)
            password.append(random.choice(string.ascii_uppercase))
        if self.use_digits.get():
            selected_types.append(string.digits)
            password.append(random.choice(string.digits))
        if self.use_special.get():
            selected_types.append("!@#$%^&*()_+-=[]{}|;:,.<>?")
            password.append(random.choice("!@#$%^&*()_+-=[]{}|;:,.<>?"))

        # Заполняем остальную длину случайными символами
        remaining_length = length - len(password)
        for _ in range(remaining_length):
            password.append(random.choice(chars))

        # Перемешиваем пароль
        random.shuffle(password)
        final_password = ''.join(password)

        # Обновляем отображение
        self.password_var.set(final_password)

        # Проверка надёжности
        strength, color = self.check_password_strength(final_password)
        self.strength_label.config(text=strength, foreground=color)

        # Добавляем в историю
        self.add_to_history(final_password)

    def add_to_history(self, password):
        """Добавление пароля в историю"""
        # Определяем использованные символы для отображения
        used_types = []
        if self.use_lowercase.get():
            used_types.append("a-z")
        if self.use_uppercase.get():
            used_types.append("A-Z")
        if self.use_digits.get():
            used_types.append("0-9")
        if self.use_special.get():
            used_types.append("!@#$")

        history_entry = {
            "id": len(self.history) + 1,
            "password": password,
            "length": len(password),
            "char_types": ", ".join(used_types),
            "date": datetime.now().strftime("%Y-%m-%d %H:%M:%S")
        }
        self.history.append(history_entry)
        self.save_history()
        self.update_history_table()

    def update_history_table(self):
        """Обновление таблицы истории"""
        # Очищаем таблицу
        for row in self.tree.get_children():
            self.tree.delete(row)

        # Добавляем записи из истории
        for entry in self.history:
            self.tree.insert("", "end", values=(
                entry["id"],
                entry["password"],
                entry["length"],
                entry["char_types"],
                entry["date"]
            ))

    def copy_to_clipboard(self):
        """Копирование пароля в буфер обмена"""
        password = self.password_var.get()
        if password:
            self.root.clipboard_clear()
            self.root.clipboard_append(password)
            self.root.update()
            messagebox.showinfo("Успех", "Пароль скопирован в буфер обмена!")
        else:
            messagebox.showwarning("Предупреждение", "Нет пароля для копирования!")

    def clear_history(self):
        """Очистка истории"""
        if messagebox.askyesno("Подтверждение", "Вы уверены, что хотите очистить всю историю?"):
            self.history = []
            self.save_history()
            self.update_history_table()
            messagebox.showinfo("Успех", "История очищена!")

    def save_history(self):
        """Сохранение истории в JSON"""
        try:
            with open(HISTORY_FILE, "w", encoding="utf-8") as f:
                json.dump(self.history, f, ensure_ascii=False, indent=4)
        except Exception as e:
            messagebox.showerror("Ошибка", f"Не удалось сохранить историю: {str(e)}")

    def load_history(self):
        """Загрузка истории из JSON"""
        if os.path.exists(HISTORY_FILE):
            try:
                with open(HISTORY_FILE, "r", encoding="utf-8") as f:
                    self.history = json.load(f)
            except (json.JSONDecodeError, FileNotFoundError):
                self.history = []
        else:
            self.history = []


if __name__ == "__main__":
    root = tk.Tk()
    app = PasswordGenerator(root)
    root.mainloop()

    # Python
__pycache__/
*.py[cod]
*.so
.Python
*.pyc

# Virtual environments
venv/
env/
ENV/
virtualenv/

# IDE
.vscode/
.idea/
*.swp
*.swo
*~

# Project specific
password_history.json
*.log
.DS_Store

# Windows
Thumbs.db
desktop.ini

# macOS
.DS_Store
.AppleDouble
.LSOverride

# Инициализация репозитория
git init

# Добавление всех файлов
git add .

# Первый коммит
git commit -m "Initial commit: Password Generator with history"

# Добавление удалённого репозитория (пример)
git remote add origin https://github.com/yourusername/password-generator.git

# Отправка на GitHub
git push -u origin main

