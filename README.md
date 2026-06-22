# Twesha Assignment 1


```python
print("Welcome to the Interactive Personal Data Collector")

name = input("Enter your name: ")
age = int(input("Enter your age: "))
height = float(input("Enter your height in meters: "))
favourite_number = int(input("Enter your favourite number: "))

birth_year = 2026 - int(age)

titles = ["Name", "Age", "Height", "Favourite Number"]
values = [name, age, height, favourite_number]

print("\nUser Information")

for i in range(4):
    print(titles[i], ":", values[i])
    print("Data Type:", type(values[i]))
    print("Memory Address:", id(values[i]))
    print()

print("Birth Year:", birth_year)
height_integer = int(height)
print("\nType Casting Example")
print("Height in float =", height)
print("Height converted to int =", height_integer)

print("\nThank you for using the Personal Data Collector!")
```
