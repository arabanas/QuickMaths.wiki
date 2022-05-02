# Содержание
* [Пространства имён](#Пространства-имён)
* [Фигурные скобки](#Фигурные-скобки)
* [Правила именования](#Правила-именования)
* [Правила форматирования](#Правила-форматирования)
* [Pattern-matching](#Pattern-matching)
* [Лямбда-выражения](#Лямбда-выражения)
* [Правила написания тестов](#Правила-написания-тестов)


# <a id = "Пространства-имён"> Пространства имён </a>
* TODO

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
* ### Все имена, исключая переменные в _лямбда-выражениях_ должны иметь осмысленное название.
* Использовать PaskalCase в именование `class`, `record`, `struct`, `interface`, `enum`, `event`, `delegate`,
а также в названиях свойств и методов.
  ```cs
  public struct SomeStruct() { }
  public record SomeRecord() { }
  public class SomeClass() { }
  public interface ISomeClass { }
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
* Интерфейсы начинаются и `I`.
  ```cs
  public interface IFunction { }
  ```
* Асинхронные методы с приставкой `Async` в конце имени.
  ```cs
  public async Task<int> MethodNameAsync() { }
  ```
***


# <a id = "Правила-форматирования"> Правила форматирования </a>
* Избегать `this`, где это не необходимо.
* Пробелы в логических блоках.
  ```cs
  if () { }
  for (int i = 0; i < 5; i++) { }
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
  public Node(IFunction data)
  {
      Data = data ?? throw new ArgumentNullException(nameof(data));
  }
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
* TODO (if ?, ??, is, && instead of &. 

***

# <a id = "Лямбда-выражения"> Лямбда-выражения </a>
* TODO
* Использование лямбда выражений вместо фигурных скобок, если тело метода/свойства занимает одну строку.
  ```cs
  public Person(string name) => Name = name ?? throw new ArgumentNullException(nameof(name));
  public int NameLenght => _name.Length;
  public override string ToString() => _name;
  ```
***


# <a id = "Правила-написания-тестов"> Правила написания тестов </a>
* TODO

***