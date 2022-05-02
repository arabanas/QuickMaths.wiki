# Содержание
* [Фигурные скобки](#Фигурные-скобки)
* [Правила именования](#Правила-именования)
* [Правила форматирования](#Правила-форматирования)


# <a id = "Фигурные-скобки"> Фигурные скобки </a>
* Использовать стиль Олмана для фигурных скобок
  ```cs
  public void M1()
  {
     //Some works
  }
  ```
* Инициализировать объект на одной строке, если он простой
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
***