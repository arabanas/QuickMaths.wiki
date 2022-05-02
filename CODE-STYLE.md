# Содержание
* [Пространства имён](#Пространства-имён)
* [Создание проектов](#Создание-проектов)
* [Фигурные скобки](#Фигурные-скобки)
* [Правила именования](#Правила-именования)
* [Правила форматирования](#Правила-форматирования)
* [Pattern-matching](#Pattern-matching)
* [Лямбда-выражения](#Лямбда-выражения)
* [Исключения](#Исключения)
* [Правила написания тестов](#Правила-написания-тестов)


# <a id = "Пространства-имён"> Пространства имён </a>
* Мы используем новый стиль пространства имён без скобок
  ```cs
  namespace MatrixBLL;

  public class Matrix { }
  ```
* Порядок подключения using'ов и их группировка (группы разделяются пустой строкой).
  * Стандартные
  * Внешние
  * Внутренние
  ```cs
  using System;
  using System.Collections;

  using XUnit;
    
  using MatrixBLL;
  ```
***

# <a id = "Создание-проектов"> Создание проектов </a>
* Проекты должны начинаться с названия приложения `QuickMaths`, а модули должны разделяться `.`.<br/>
  Например `QuickMaths.MatrixBLL`, `QuickMaths.MatrixBLL.Tests`.

***


# <a id = "Фигурные-скобки"> Фигурные скобки </a>
* Использовать стиль Олмана для фигурных скобок.
  ```cs
  public void M1()
  {
     //Some works
  }
  ```
* Инициализировать объект на одной строке, если он простой.
  ```cs
  var person = new Person() { Age = 3, Name = "name" } 
  //но
  var car = new Car()
  {
      Engine = new Engine() { //... },
      Transmission = new Transmission() { //... }
      Wheels = new List<Wheel>() { //... }
  }
  ```
***


# <a id = "Правила-именования"> Правила именования </a>
* **Все имена, исключая переменные в _лямбда-выражениях_ должны иметь осмысленное название**.
* Использовать PaskalCase в именование `class`, `record`, `struct`, `interface`, `enum`, `event`, `delegate`,
а также в названиях свойств и методов.
  ```cs
  public struct SomeStruct() { }
  public record SomeRecord() { }
  public class SomeClass() { }
  public interface ISomeInterface { }
  public enum SomeEnum { }
  public event SomeHandler SomeEvent { }
  public void SomeMethod() { }
  public int SomeProp { }
  ```
* Использовать camelCase в именовании переменных.
  ```cs
  var person = new Person();
  var personAge = 4;
  ```
* Поля.
  | Ключевое слово | Пример                             |
  | -------------  |:------------------------:          |
  | private        | `private string _name;`            |
  | protected      | `protected string name;`           |
  | private static | `private string s_name;`           |
  | const          | `private const string SOME_CONST;` |
* Интерфейсы начинаются с `I`.
  ```cs
  public interface IFunction { }
  ```
* Использовать приставку `is` при именовании `bool` переменных/полей, когда это возможно
  ```cs
  bool isCalculated;
  ```
* Асинхронные методы с приставкой `Async` в конце имени.
  ```cs
  public async Task<int> MethodNameAsync() { }
  ```
***


# <a id = "Правила-форматирования"> Правила форматирования </a>
* Избегать `this`, где это не необходимо.
* Добавлять `?`, если элемент может быть `null` или если метод может возвращать `null`.
  ```cs
  public Node? plusWay {get; set; }
  public IFunction? Derivative() { } 
  ```
* Использование `_`, когда метод возвращает значение но оно нам не нужно.
  ```cs
  _ = int.TryParse(str, out int value)
  _ = Task.Run(() => action())
  ```
* В имена шаблонных классов добавлять {T} соответственно их шаблону.
  ```cs
  // Название файла для этого класса: MyTemplateClass{T1,T2}.cs
  public class MyTemplateClass<T1,T2> { }
  ```
* Пробелы в логических блоках.
  ```cs
  if () { }
  for (int i = 0; i < 5; i++) { }
  ```
* Каждое выражение в LINQ запросе с новой строки.
  ```cs
  var data = list.Where()
                 .Select()
                 .OrderBy();
  ```
* Входные параметры в методах/конструкторах с новой строки, если они сложные или длинные.
  ```cs
  public Car(Engine engine
             Transmission transmission
             List<Wheel> wheels)
  {
      //...
  }
  //------
  var car = new Car(new Engine(),
                    new Transmission()
                    new List<Wheel>());
  
  ```
* Явное указание модификаторов доступа.
  ```cs
  public void SomeMethod() { }
  internal void SomeMethod() { }
  protected void SomeMethod() { }
  private void SomeMethod() { }
  ```
* Использовать `var`, если очевидно какой тип находится в правой части выражения.
  ```cs
  var name = "Johan";
  var person = new Person();
  var person = GetPersonFromDB();
  //но
  Person person = SomeMethod();
  ```
* Использовать `nameof`, если это возможно.
  ```cs
  public Node(IFunction data) => Data = data ?? throw new ArgumentNullException(nameof(data));
  ```
* Порядок элементов в классе (структуре, записи) по модификатором доступа.
  * `private`
  * `protected`
  * `internal`
  * `public`
* В рамках модификаторов доступа члены группируются по ключевому слову `static` и находятся выше остальных.
  ```cs
  private static void M1() { }
  private void M1() { }

  public static void M1() { }
  public void M1() { }
  ```
* Порядок элементов в классе по типу.
  * Константы.
  * Поля.
  * Конструктор (в порядке увеличения аргументов).
  * Делегаты.
  * События.
  * Свойства.
  * Методы.
  * Индексаторы.
  * Операторы.
* Переопределенные базовые методы пишутся после всех методов и находятся в следующем порядке.
  * `Equals` (cначала стандартный, потом кастомный).
  * `GetHashCode`.
  * `ToString`.
* Использование свойств вместо публичных полей, использование автоматических свойств, где это возможно.
  ```cs
  public int MyProp { get; set; }
  ```
***

# <a id = "Pattern-matching"> Pattern matching </a>
* Использовать _тернарный опретор_, если логика условия простая.
  ```cs
  bool isLessThanZero = value < 0 ? true : false;
  ```
* Сравнение булевых условий без `==`.
  ```cs
  if (isLessThanZero) { }
  //or
  if (!isLessThanZero) { }
  ```
* Использовать `&&` и `||` вместо `&` и `|`.
* Использовать `??`, если это возможно.
* Использовать [Pattern matching](https://metanit.com/sharp/tutorial/3.34.php), где это возможно.

***

# <a id = "Лямбда-выражения"> Лямбда-выражения </a>
* Использование лямбда выражений вместо фигурных скобок, если тело метода/свойства занимает одну строку.
  ```cs
  public Person(string name) => Name = name ?? throw new ArgumentNullException(nameof(name));
  public int NameLenght => _name.Length;
  public override string ToString() => _name;
  ```
* Переменные в лябмдах.
  * Если запрос короткий и нет запутанной логики с множеством переменных, то достаточно `x` или любой другой буквы.
  * Если запрос имеет сложную логику то имена лучше давать со смысловой нагрузкой.
* Использование `_`, когда переменная не имеет значения.
  ```cs
  _ = task.ContinueWith(_ => myAction());
  //В отличие от 
  _ = task.ContinueWith(t => t.Result);
  ```
***


# <a id = "Исключения"> Исключения </a>
* Проверять все входные данные в публичных методах на валидность.
  ```cs
  public Matrix GetRow(long indexRow)
  {
      if (indexRow < 0 || indexRow >= RowsCount)
          throw new IndexOutOfRangeException($"Индекс {nameof(indexRow)} находится вне границ.");
      //
  }
  public Node(IFunction data) => Data = data ?? throw new ArgumentNullException(nameof(data));
  ```
* Всегда проверять объект на null с помощью ?, если объект может иметь состояние null.
  ```cs
  tree?.Node?.ToString();
  ```
***


# <a id = "Правила-написания-тестов"> Правила написания тестов </a>
* TODO

***