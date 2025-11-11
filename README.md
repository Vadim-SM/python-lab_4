# python-lab_4
завдання 1 

# Користувач вводить кількість елементів
N = int(input("Введіть кількість елементів масиву: "))

# Введення масиву з клавіатури
array = []
for i in range(N):
    num = float(input(f"Введіть елемент {i+1}: "))
    array.append(num)

# Вибір лише ненульових елементів
non_zero = [x for x in array if x != 0]

# Виведення у зворотному порядку
print("Ненульові елементи у зворотному порядку:")
for x in reversed(non_zero):
    print(x)

Завдання 2 

# Створюємо порожній масив 7x7, заповнений одиницями
matrix = [[1 for _ in range(7)] for _ in range(7)]

# Замінюємо внутрішні елементи на нулі (позиції з 1 до 5, не включаючи межі)
for i in range(1, 6):
    for j in range(1, 6):
        matrix[i][j] = 0

# Але залишаємо внутрішню рамку нулями лише всередині, тобто створюємо «рамку» одиниць
# Верхній та нижній рядки — одиниці (вже є)
# Тепер робимо внутрішній прямокутник нулями, крім меж (1 і 5 рядки/стовпці усередині)

# Виправляємо всередині, щоб відповідало малюнку (лише центр 5x5 заповнений нулями)
for i in range(1, 6):
    for j in range(1, 6):
        if i == 1 or i == 5 or j == 1 or j == 5:
            matrix[i][j] = 0
        else:
            matrix[i][j] = 0

# Виводимо масив на екран
for row in matrix:
    print(*row)

Завдання 3 

def create_list():
    # користувач вводить елементи списку через пробіл
    elements = input("Введіть елементи списку через пробіл: ").split()
    return elements

def delete_by_value(lst, value):
    # якщо значення є у списку — видаляємо
    if value in lst:
        lst.remove(value)
        print(f"Елемент '{value}' видалено.")
    else:
        print(f"Елемент '{value}' не знайдено.")
    return lst

def print_list(lst):
    print("Поточний список:", lst)

def main():
    lst = create_list()
    print_list(lst)
    value = input("Введіть значення елемента, який потрібно видалити: ")
    lst = delete_by_value(lst, value)
    print_list(lst)

if __name__ == "__main__":
    main()


 Завдання 4 

 def create_list():
    # користувач вводить елементи через пробіл
    elements = input("Введіть елементи списку через пробіл: ").split()
    return elements

def every_third_element(lst):
    # беремо кожен третій елемент (з індексами 2, 5, 8, ...)
    new_list = lst[2::3]
    return new_list

def print_list(name, lst):
    print(f"{name}: {lst}")

def main():
    lst = create_list()
    print_list("Початковий список", lst)

    new_lst = every_third_element(lst)
    print_list("Новий список (кожен третій елемент)", new_lst)

if __name__ == "__main__":
    main()


Завдання 5 

def analyze_text(text):
    # множина голосних літер
    vowels = set('aeiouyAEIOUY')
    
    # фільтруємо лише літери
    letters = [ch for ch in text if ch.isalpha()]
    
    # множини для унікальних літер
    letter_set = set(letters)
    
    # перетин множин — які літери є голосними
    vowel_letters = letter_set & vowels
    consonant_letters = letter_set - vowels

    # підрахунок кількості (використовуємо список, бо літери можуть повторюватися)
    vowel_count = sum(ch in vowels for ch in letters)
    consonant_count = sum(ch.isalpha() and ch not in vowels for ch in letters)
    
    print("Множина усіх літер:", letter_set)
    print("Множина голосних:", vowel_letters)
    print("Множина приголосних:", consonant_letters)

    print(f"\nКількість голосних: {vowel_count}")
    print(f"Кількість приголосних: {consonant_count}")

    # якщо не вдалося порівняти напряму (наприклад, якщо це не літери) — переводимо у список
    if not letters:
        print("\nУ тексті немає літер. Перетворимо на список і назад у множину.")
        letter_list = list(text)
        print("Список:", letter_list)
        print("Множина після перетворення:", set(letter_list))
        return

    # результат
    if vowel_count > consonant_count:
        print("\nУ тексті більше голосних літер.")
    elif consonant_count > vowel_count:
        print("\nУ тексті більше приголосних літер.")
    else:
        print("\nГолосних і приголосних однакова кількість.")


# === Основна програма ===
text = input("Введіть текст (латинські літери та цифри): ")
analyze_text(text)



