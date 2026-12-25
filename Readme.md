# Экзаменационный набор задач по C++
# C++ Exam Task Set

## Примечания к адекватности / Adequacy notes

Набор в целом адекватен для базового экзамена по C++: покрыты переменные, `const`, консольный ввод-вывод, преобразования типов, условия, циклы, статические и динамические массивы, указатели и арифметика указателей.

В этой версии:
- задачи 2.2, 13.1 и 13.2 заменены: в них больше не требуется специально получать ошибку компиляции; запреты объясняются в комментариях;
- уточнены потенциально спорные формулировки: присваивание вместо «переинициализации», текущий год, форматирование вывода, `std::round` для копеек, положительные стороны треугольника, ограничение факториала, поведение `do-while` при `N = 0`, сравнение адресов стека/кучи, `n >= 1`, явная последовательность операций с указателем.

---

## 1. Переменные, инициализация, `int`, `bool`
## 1. Variables, initialization, `int`, `bool`

### Задача 1.1. «Калькулятор чаевых»
### Task 1.1. “Tip Calculator”

**RU.** Объявите переменные: `int bill` (сумма счёта), `int tipPercent` (процент чаевых), инициализируйте их значениями `1250` и `15`. Вычислите сумму чаевых и итоговую сумму. Выведите все три значения. Затем присвойте `bill` новое значение (например, `2000`) и пересчитайте.

**EN.** Declare variables: `int bill` (the bill amount), `int tipPercent` (tip percentage), and initialize them with `1250` and `15`. Compute the tip amount and the total amount. Print all three values. Then assign `bill` a new value (for example, `2000`) and recompute.

**Проверяется (RU):** объявление с инициализацией, присваивание, арифметика.  
**What is checked (EN):** declaration with initialization, assignment, arithmetic.

---

### Задача 1.2. «Проверка диапазона»
### Task 1.2. “Range Check”

**RU.** Пользователь вводит целое число. Создайте логические переменные:
- `inRange` — истина, если число от `10` до `20` включительно;
- `isOdd` — истина, если число нечётное;
- `isMultipleOfThree` — истина, если число делится на `3` без остатка.

Выведите все три флага.

**EN.** The user enters an integer. Create Boolean variables:
- `inRange` — true if the number is from `10` to `20` inclusive;
- `isOdd` — true if the number is odd;
- `isMultipleOfThree` — true if the number is divisible by `3` without a remainder.

Print all three flags.

**Проверяется (RU):** составные условия в `bool`, `%`, `&&`.  
**What is checked (EN):** compound conditions in `bool`, `%`, `&&`.

---

## 2. Константы
## 2. Constants

### Задача 2.1. «Курс валюты»
### Task 2.1. “Currency Exchange Rate”

**RU.** Объявите константу `const double USD_RATE = 92.5`. Запросите у пользователя сумму в долларах, выведите эквивалент в рублях. В комментарии укажите, почему курс логично сделать константой.

**EN.** Declare the constant `const double USD_RATE = 92.5`. Ask the user for an amount in dollars and print the equivalent in rubles. In a comment, explain why it is reasonable to make the exchange rate a constant.

**Проверяется (RU):** `const double`, использование в вычислениях.  
**What is checked (EN):** `const double`, use in calculations.

---

### Задача 2.2. «Фиксированная скорость света»
### Task 2.2. “Fixed Speed of Light”

**RU.** Объявите константу `const double SPEED_OF_LIGHT = 299792458.0` (м/с). Запросите расстояние в метрах, вычислите время прохождения света и выведите результат. В комментариях объясните:
- почему значение скорости света логично хранить в `const`;
- почему попытка присвоить новое значение `SPEED_OF_LIGHT` была бы ошибкой компиляции;
- почему объявление второй переменной с тем же именем в той же области видимости было бы ошибкой переопределения.

Не включайте в итоговую программу заведомо ошибочные строки — объяснение должно быть только в комментариях.

**EN.** Declare the constant `const double SPEED_OF_LIGHT = 299792458.0` (m/s). Ask for a distance in meters, compute the time it takes light to travel that distance, and print the result. In comments, explain:
- why it is reasonable to store the speed of light in a `const`;
- why assigning a new value to `SPEED_OF_LIGHT` would be a compilation error;
- why declaring a second variable with the same name in the same scope would be a redefinition error.

Do not include intentionally erroneous statements in the final program — the explanation must be in comments only.

**Проверяется (RU):** `const double`, использование в вычислениях, понимание запрета изменения константы и переопределения имени.  
**What is checked (EN):** `const double`, use in calculations, understanding that a constant cannot be modified and a name cannot be redefined in the same scope.

---

## 3. Работа с консолью
## 3. Console I/O

### Задача 3.1. «Анкета»
### Task 3.1. “Questionnaire”

**RU.** Запросите у пользователя: фамилию (строка без пробелов), год рождения и рост в метрах (вещественное число). Выведите: `Фамилия: <...>, возраст: <текущий год - год рождения>, рост: <...> м`. В качестве текущего года можно использовать `2025`.

**EN.** Ask the user for: a surname (a string without spaces), a birth year, and height in meters (a floating-point number). Print: `Surname: <...>, age: <current year - birth year>, height: <...> m`. The current year may be taken as `2025`.

**Проверяется (RU):** ввод разных типов, вычисление на основе ввода.  
**What is checked (EN):** input of different types, computation based on input.

---

### Задача 3.2. «Перевод единиц»
### Task 3.2. “Unit Conversion”

**RU.** Пользователь вводит температуру в градусах Цельсия (`double`). Выведите её в Фаренгейтах (`C * 9.0 / 5.0 + 32`) и Кельвинах (`C + 273.15`) с точностью до двух знаков после запятой. Используйте `std::fixed` и `std::setprecision(2)` из `<iomanip>`.

**EN.** The user enters a temperature in degrees Celsius (`double`). Print it in Fahrenheit (`C * 9.0 / 5.0 + 32`) and Kelvin (`C + 273.15`) with two digits after the decimal point. Use `std::fixed` and `std::setprecision(2)` from `<iomanip>`.

**Проверяется (RU):** ввод `double`, форматирование вывода.  
**What is checked (EN):** `double` input, output formatting.

---

## 4. Преобразование типов
## 4. Type Conversion

### Задача 4.1. «Округление вниз»
### Task 4.1. “Rounding Down”

**RU.** Дано `double price = 199.99`. Получите целое число рублей и копейки как целое. Для копеек используйте `std::round(price * 100)`, затем приведите результат к `int` и возьмите остаток от `100`. Выведите обе части. В комментарии объясните, почему без `std::round` возможна ошибка из-за погрешности представления `double`.

**EN.** Given `double price = 199.99`, obtain the integer number of rubles and the kopecks as an integer. For kopecks, use `std::round(price * 100)`, then cast the result to `int` and take the remainder modulo `100`. Print both parts. In a comment, explain why omitting `std::round` may cause an error due to `double` representation error.

**Проверяется (RU):** `static_cast`, работа с дробной частью через масштабирование, понимание погрешности `double`.  
**What is checked (EN):** `static_cast`, handling the fractional part by scaling, understanding `double` representation error.

---

### Задача 4.2. «Опасное деление»
### Task 4.2. “Dangerous Division”

**RU.** Объявите `int total = 7`, `int count = 2`. Выведите `total / count` и `static_cast<double>(total) / count`. Затем выведите `total / 2.0`. Объясните в комментариях, в каких случаях теряется точность.

**EN.** Declare `int total = 7`, `int count = 2`. Print `total / count` and `static_cast<double>(total) / count`. Then print `total / 2.0`. Explain in comments when precision is lost.

**Проверяется (RU):** разница между целочисленным и вещественным делением, явное приведение.  
**What is checked (EN):** the difference between integer and floating-point division, explicit casting.

---

## 5. Условный оператор
## 5. Conditional Statements

### Задача 5.1. «Классификация треугольника»
### Task 5.1. “Triangle Classification”

**RU.** Введите три положительные целые стороны треугольника. Проверьте, существует ли такой треугольник: сумма любых двух сторон должна быть больше третьей. Если да — определите, равносторонний, равнобедренный или разносторонний. Если нет — выведите сообщение.

**EN.** Enter three positive integer sides of a triangle. Check whether such a triangle exists: the sum of any two sides must be greater than the third. If yes, determine whether it is equilateral, isosceles, or scalene. If not, print a message.

**Проверяется (RU):** вложенные `if`, комбинированные условия.  
**What is checked (EN):** nested `if`, compound conditions.

---

### Задача 5.2. «Сезон по номеру месяца»
### Task 5.2. “Season by Month Number”

**RU.** Введите номер месяца (`1–12`). С помощью `switch` (или `if-else`) выведите название сезона: зима, весна, лето, осень. Для некорректного номера — сообщение об ошибке.

**EN.** Enter a month number (`1–12`). Using `switch` (or `if-else`), print the season name: winter, spring, summer, autumn. For an invalid number, print an error message.

**Проверяется (RU):** множественное ветвление, группировка `case`.  
**What is checked (EN):** multiple branching, grouping `case` labels.

---

## 6. Циклы
## 6. Loops

### Задача 6.1. «Факториал»
### Task 6.1. “Factorial”

**RU.** Вычислите факториал числа `n` с помощью цикла. `n` вводится, `0 ≤ n ≤ 12` (чтобы результат помещался в `int`). Выведите результат. Реализуйте через `for` и проверьте на `n = 0` — факториал равен `1`.

**EN.** Compute the factorial of `n` using a loop. `n` is entered by the user, `0 ≤ n ≤ 12` (so the result fits in `int`). Print the result. Implement it with `for` and test `n = 0` — the factorial is `1`.

**Проверяется (RU):** накопление произведения, граничный случай.  
**What is checked (EN):** accumulating a product, boundary case.

---

### Задача 6.2. «Обратный отсчёт»
### Task 6.2. “Countdown”

**RU.** Выведите числа от `N` до `1` через `do-while`. После окончания выведите «Поехали!». Сравните поведение с `while` при `N = 0`: цикл `do-while` выполнится хотя бы раз. Объясните, как избежать вывода `0` при `N = 0`.

**EN.** Print the numbers from `N` down to `1` using `do-while`. After the loop, print “Let’s go!”. Compare the behavior with `while` when `N = 0`: the `do-while` loop executes at least once. Explain how to avoid printing `0` when `N = 0`.

**Проверяется (RU):** `do-while`, отличие от `while`, порядок выполнения.  
**What is checked (EN):** `do-while`, difference from `while`, execution order.

---

## 7. Статические массивы
## 7. Static Arrays

### Задача 7.1. «Подсчёт чётных»
### Task 7.1. “Counting Even Numbers”

**RU.** Создайте массив из `12` целых чисел, заполните его значениями от `1` до `12`. Подсчитайте количество чётных элементов и их сумму. Выведите массив, количество и сумму.

**EN.** Create an array of `12` integers and fill it with values from `1` to `12`. Count the number of even elements and their sum. Print the array, the count, and the sum.

**Проверяется (RU):** обход массива, условие, счётчик и аккумулятор.  
**What is checked (EN):** array traversal, condition, counter and accumulator.

---

### Задача 7.2. «Поиск элемента»
### Task 7.2. “Element Search”

**RU.** Дан массив `int arr[8] = {3, 7, 1, 9, 7, 4, 2, 8}`. Пользователь вводит число `x`. Найдите, есть ли `x` в массиве, и если да — выведите его индекс (первое вхождение). Если нет — сообщение «не найдено».

**EN.** Given the array `int arr[8] = {3, 7, 1, 9, 7, 4, 2, 8}`. The user enters a number `x`. Determine whether `x` is in the array; if yes, print its index (the first occurrence). If not, print “not found”.

**Проверяется (RU):** линейный поиск, флаг или `break`.  
**What is checked (EN):** linear search, a flag or `break`.

---

## 8. Многомерные массивы
## 8. Multidimensional Arrays

### Задача 8.1. «Сумма по столбцам»
### Task 8.1. “Column Sums”

**RU.** Создайте матрицу `int grid[3][3]` и заполните её значениями на ваш выбор (например, числами от `1` до `9`). Вычислите и выведите сумму элементов каждого столбца отдельно от сумм по строкам.

**EN.** Create a matrix `int grid[3][3]` and fill it with values of your choice (for example, numbers from `1` to `9`). Compute and print the sum of the elements in each column separately from row sums.

**Проверяется (RU):** обход по столбцам (внешний цикл по `j`), индексация.  
**What is checked (EN):** column-wise traversal (outer loop over `j`), indexing.

---

### Задача 8.2. «Побочная диагональ»
### Task 8.2. “Anti-diagonal”

**RU.** Создайте матрицу `5×5` и заполните её небольшими целыми числами (например, от `1` до `3`). Выведите элементы побочной диагонали `mat[i][4 - i]` и найдите их произведение в переменной типа `long long`.

**EN.** Create a `5×5` matrix and fill it with small integers (for example, from `1` to `3`). Print the elements of the anti-diagonal `mat[i][4 - i]` and compute their product in a `long long` variable.

**Проверяется (RU):** связь индексов `i + j = n - 1`, работа с произведением.  
**What is checked (EN):** the index relation `i + j = n - 1`, working with a product.

---

## 9. Динамические объекты
## 9. Dynamic Objects

### Задача 9.1. «Динамический флаг»
### Task 9.1. “Dynamic Flag”

**RU.** Выделите в куче объект `bool* flag = new bool(true)`. Выведите значение. Инвертируйте его через `*flag = !(*flag)`. Снова выведите. Освободите память через `delete flag`.

**EN.** Allocate an object on the heap: `bool* flag = new bool(true)`. Print its value. Invert it via `*flag = !(*flag)`. Print it again. Free the memory with `delete flag`.

**Проверяется (RU):** `new` с инициализацией, разыменование, `delete`.  
**What is checked (EN):** `new` with initialization, dereferencing, `delete`.

---

### Задача 9.2. «Объект в куче, объект на стеке»
### Task 9.2. “Heap Object and Stack Object”

**RU.** Создайте `int stackVar = 10` и `int* heapVar = new int(20)`. Выведите оба значения и оба адреса (`&stackVar` и `heapVar`). Сравните адреса — обычно они различаются. Освободите кучу через `delete heapVar`.

**EN.** Create `int stackVar = 10` and `int* heapVar = new int(20)`. Print both values and both addresses (`&stackVar` and `heapVar`). Compare the addresses — they usually differ. Free the heap memory with `delete heapVar`.

**Проверяется (RU):** понимание областей памяти, стек vs куча.  
**What is checked (EN):** understanding of memory areas, stack vs heap.

---

## 10. Динамические массивы
## 10. Dynamic Arrays

### Задача 10.1. «Обратный порядок»
### Task 10.1. “Reverse Order”

**RU.** Запросите `n` (`n ≥ 1`), создайте динамический массив из `n` элементов. Заполните его числами от `1` до `n`. Выведите их в обратном порядке — от `n` до `1` — через индексацию. Освободите память через `delete[]`.

**EN.** Ask for `n` (`n ≥ 1`) and create a dynamic array of `n` elements. Fill it with numbers from `1` to `n`. Print them in reverse order — from `n` to `1` — using indexing. Free the memory with `delete[]`.

**Проверяется (RU):** `new[]`/`delete[]`, обратный обход.  
**What is checked (EN):** `new[]`/`delete[]`, reverse traversal.

---

### Задача 10.2. «Среднее динамического массива»
### Task 10.2. “Average of a Dynamic Array”

**RU.** Создайте динамический массив `double` из `n` элементов (`n > 0`, `n` вводится). Заполните его введёнными с клавиатуры значениями. Найдите среднее арифметическое. Освободите память через `delete[]`.

**EN.** Create a dynamic array of `double` with `n` elements (`n > 0`, `n` is entered by the user). Fill it with values entered from the keyboard. Compute the arithmetic mean. Free the memory with `delete[]`.

**Проверяется (RU):** ввод в динамический массив, работа с `double*`, освобождение.  
**What is checked (EN):** input into a dynamic array, working with `double*`, deallocation.

---

## 11. Операции с указателями
## 11. Pointer Operations

### Задача 11.1. «Два указателя на одну переменную»
### Task 11.1. “Two Pointers to One Variable”

**RU.** Объявите `int value = 7`. Создайте два указателя `p1` и `p2`, оба указывающие на `value`. Через `*p1` присвойте `10`, выведите `value` и `*p2`. Через `*p2` прибавьте `5`, снова выведите `value` и `*p1`. Сравните `p1 == p2`.

**EN.** Declare `int value = 7`. Create two pointers `p1` and `p2`, both pointing to `value`. Assign `10` through `*p1`, then print `value` and `*p2`. Add `5` through `*p2`, then print `value` and `*p1` again. Compare `p1 == p2`.

**Проверяется (RU):** понимание, что указатели могут ссылаться на одну область памяти.  
**What is checked (EN):** understanding that pointers can refer to the same memory location.

---

### Задача 11.2. «Запись через указатель»
### Task 11.2. “Write via Pointer”

**RU.** Объявите `int a = 1, b = 2`. Создайте указатели `p = &a`, `q = &b`. С помощью `*p` и `*q` вычислите их сумму и запишите обратно в `a` через `*p = *p + *q`. Выведите `a` и `b`.

**EN.** Declare `int a = 1, b = 2`. Create pointers `p = &a`, `q = &b`. Using `*p` and `*q`, compute their sum and write it back to `a` via `*p = *p + *q`. Print `a` and `b`.

**Проверяется (RU):** чтение и запись через разыменование.  
**What is checked (EN):** reading and writing through dereferencing.

---

## 12. Арифметика указателей
## 12. Pointer Arithmetic

### Задача 12.1. «Сумма через указатель»
### Task 12.1. “Sum via Pointer”

**RU.** Дан массив `int arr[6] = {1, 2, 3, 4, 5, 6}`. Создайте `int* p = arr`. С помощью цикла и выражения `*(p + i)` вычислите сумму элементов. Не используйте индексацию.

**EN.** Given the array `int arr[6] = {1, 2, 3, 4, 5, 6}`. Create `int* p = arr`. Using a loop and the expression `*(p + i)`, compute the sum of the elements. Do not use indexing.

**Проверяется (RU):** `p + i`, `*(p + i)`, обход без `[]`.  
**What is checked (EN):** `p + i`, `*(p + i)`, traversal without `[]`.

---

### Задача 12.2. «Сдвиг указателя»
### Task 12.2. “Pointer Shift”

**RU.** Создайте массив `int arr[5] = {5, 10, 15, 20, 25}`. Установите `int* p = arr`. Выведите `*p`. Затем три раза выполните: `p++` и выведите `*p`. В конце выведите `p - arr` — сколько элементов пройдено.

**EN.** Create an array `int arr[5] = {5, 10, 15, 20, 25}`. Set `int* p = arr`. Print `*p`. Then repeat three times: `p++` and print `*p`. At the end, print `p - arr` — how many elements have been passed.

**Проверяется (RU):** инкремент указателя, разность указателей.  
**What is checked (EN):** pointer increment, pointer difference.

---

## 13. Константы и указатели
## 13. Constants and Pointers

### Задача 13.1. «Указатель на константу и массив»
### Task 13.1. “Pointer to Constant and Array”

**RU.** Создайте `const int arr[3] = {1, 2, 3}`. Создайте `const int* p = arr`. Выведите элементы через `*(p + i)`. В комментариях объясните, почему запись `*(p + 1) = 10` была бы ошибкой компиляции: через `p` нельзя изменять элементы, потому что он указывает на константные данные. Не включайте ошибочное присваивание в компилируемый код — покажите его только в комментарии.

**EN.** Create `const int arr[3] = {1, 2, 3}`. Create `const int* p = arr`. Print the elements via `*(p + i)`. In comments, explain why `*(p + 1) = 10` would be a compilation error: the elements cannot be modified through `p` because it points to constant data. Do not include the erroneous assignment in compilable code — show it only in a comment.

**Проверяется (RU):** указатель на константу при работе с массивом, понимание запрета записи через `const int*`.  
**What is checked (EN):** pointer to constant when working with an array, understanding that writing through `const int*` is prohibited.

---

### Задача 13.2. «Двойная защита»
### Task 13.2. “Double Protection”

**RU.** Объявите `int value = 5`. Создайте `const int* const p = &value`. Выведите `*p`. В комментариях объясните оба ограничения:
- нельзя изменить значение через `*p`, потому что данные константны;
- нельзя перенаправить `p` на другой адрес, потому что сам указатель тоже константен.

Не включайте в компилируемый код попытки нарушить эти ограничения — опишите их только в комментариях.

**EN.** Declare `int value = 5`. Create `const int* const p = &value`. Print `*p`. In comments, explain both restrictions:
- the value cannot be changed through `*p` because the data is constant;
- `p` cannot be redirected to another address because the pointer itself is constant.

Do not include attempts to violate these restrictions in compilable code — describe them in comments only.

**Проверяется (RU):** `const int* const` — оба ограничения одновременно, понимание разницы между константным указателем и указателем на константу.  
**What is checked (EN):** `const int* const` — both restrictions at the same time, understanding the difference between a constant pointer and a pointer to constant data.

---

## 14. Указатели и массивы
## 14. Pointers and Arrays

### Задача 14.1. «Эквивалентность обращений»
### Task 14.1. “Equivalence of Access Forms”

**RU.** Дан массив `int arr[5] = {2, 4, 6, 8, 10}`. Выведите для каждого индекса `i` от `0` до `4` три значения: `arr[i]`, `*(arr + i)` и `*(&arr[0] + i)`. Убедитесь, что все три совпадают.

**EN.** Given the array `int arr[5] = {2, 4, 6, 8, 10}`. For each index `i` from `0` to `4`, print three values: `arr[i]`, `*(arr + i)`, and `*(&arr[0] + i)`. Verify that all three are equal.

**Проверяется (RU):** разные способы доступа через указатель, эквивалентность.  
**What is checked (EN):** different pointer-based access forms, equivalence.

---

### Задача 14.2. «Функция суммы массива»
### Task 14.2. “Array Sum Function”

**RU.** Напишите функцию `int sumArray(const int* arr, int size)`, которая возвращает сумму элементов. В `main` определите `int arr[5] = {2, 4, 6, 8, 10}` и вызовите функцию двумя способами: `sumArray(arr, 5)` и `sumArray(&arr[0], 5)`. Убедитесь, что результаты одинаковы.

**EN.** Write a function `int sumArray(const int* arr, int size)` that returns the sum of the elements. In `main`, define `int arr[5] = {2, 4, 6, 8, 10}` and call the function in two ways: `sumArray(arr, 5)` and `sumArray(&arr[0], 5)`. Verify that the results are the same.

**Проверяется (RU):** передача массива как указателя, `const int*` в параметре, эквивалентность вызовов.  
**What is checked (EN):** passing an array as a pointer, `const int*` in the parameter, equivalence of calls.