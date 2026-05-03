class Student:
    def __init__(self, name, age, height):  # додано height
        self.name = name
        self.age = age
        self.height = height  # новий атрибут

    def get_info(self):
        return f"Имя: {self.name}, Возраст: {self.age}, Рост: {self.height} см"  # виправлено "Бик" на "Возраст" та додано ріст

    def birthday(self):  # новий метод - день народження
        self.age += 1
        print(f"{self.name} відсвяткував день народження! Тепер йому {self.age} років.")

    def grow(self, cm):  # новий метод - зміна росту
        self.height += cm
        print(f"{self.name} виріс на {cm} см. Тепер його зріст {self.height} см.")

# Створення об'єктів (виправлено - додано height)
student1 = Student(name="Иван", age=20, height=175)
student2 = Student(name="Марія", age=19, height=165)

# Використання методів
print(student1.get_info())
print(student2.get_info())

student1.birthday()
student1.grow(3)

student2.birthday()
student2.grow(2)

print(student1.get_info())
print(student2.get_info())# R
