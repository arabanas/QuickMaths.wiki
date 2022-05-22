# Содержание
* [Пространства имён](#Пространства-имён)
* [Создание проектов](#Создание-проектов)
* [Документация](#Документация)
* [Фигурные скобки](#Фигурные-скобки)
* [Правила именования](#Правила-именования)
* [Правила форматирования](#Правила-форматирования)
* [Pattern-matching](#Pattern-matching)
* [Лямбда-выражения](#Лямбда-выражения)
* [Исключения](#Исключения)
* [Тесты](#Тесты)


# <a id = "Пространства-имён"> Пространства имён </a>
* Мы используем новый стиль пространства имён без скобок.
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


# <a id = "Документация"> Документация </a>
* Мы пишем `xml-комментарии` _**ко всем публичным членам**_. О комментариях [тут](https://docs.microsoft.com/ru-ru/dotnet/csharp/language-reference/xmldoc/recommended-tags).
* Если метод уже был покрыт xml комметариями мы указываем тег `<inheritdoc />`.
  ```cs
  /// <inheritdoc />
  public override string ToString() { }
  ```
* Мы пишем документацию на _**русском**_ указывая атрибут `xml:lang = "ru"`.
  ```cs
  /// <summary xml:lang = "ru">
  /// Возвращает результат математической функции. 
  /// </summary>
  /// <returns xml:lang = "ru"> Результат типа <see cref="double"/>. </returns>
  public double Calculate();
  ```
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
      Engine = new Engine() {  },
      Transmission = new Transmission() {  },
      Wheels = new List<Wheel>() {  }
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
  public int SomeProp { get; set; }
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
* Использовать приставку `is` при именовании `bool` переменных/полей, когда это возможно.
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
* Использование `_`, когда метод возвращает значение, но оно нам не нужно.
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
* Явное указание модификаторов доступа у всех членов.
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
* Порядок элементов в классе (структуре, записи) определяется по типу.
  * Константы.
  * Поля.
  * Конструктор (в порядке увеличения аргументов).
  * Делегаты.
  * События.
  * Свойства.
  * Методы.
  * Индексаторы.
  * Операторы.
* В рамках типа элементы в классе (структуре, записи) располагаются по модификаторам доступа.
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
* В рамках модификаторов доступа также рекомендуется группировать члены по типу значений
  или по типу возвращаемого значения.<br/>
  Кроме случаев когда два элемента тесно связаны друг с другом по смыслу.
  ```cs
  private string _name;
  private string _lastName;
  private int _age;
  private int _height;


  private void M1() { }
  private void M2() { }
  private int M3() { }
  private int M4() { }
  ```
* Переопределенные базовые методы пишутся после всех остальных методов и находятся в следующем порядке.
  * `Equals` (cначала стандартный, потом кастомный).
  * `GetHashCode`.
  * `ToString`.
* Каждый блок элементов сгруппированный по типу разделять двумя пустыми строками от другого типа.
  ```cs
  private string _name;
  private int _age;


  public Person() { }
  public Person(strin name) { }


  public int MyProp { get; set; }
  public int MyProp { get; set; }
  ```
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
* Проверки на `null` в условиях выполнять с помощью опраторов `is` и `is not`.
  ```cs
  if (text is not null) return;
  ```
* Переходить на новую строку в сложных условиях.
  ```cs
  if (isCondition1 && isCondition2 ||
      isCondition3 && isCondition2 ) return;
  ```
* Грамотно расставлять порядок проверок для лучшей читабельности.
  ```cs
  //Например
  if (0 <= count && count <= 100) return;
  //А не
  if (count >= 0 && count <= 100)
  ```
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
* Всегда проверять объект на `null` с помощью `?`, если объект может иметь состояние `null`.
  ```cs
  tree?.Node?.ToString();
  ```
***


# <a id = "Тесты"> Тесты </a>
* Мы используем `xUnit` тесты.
* Мы используем `FluentAssertions`.
* Мы используем [Moq](https://github.com/Moq/moq4/wiki/Quickstart).
* Каждый публичный член класса должен быть покрыт Unit тестами.
* Каждый тестовый проект должен иметь приставку `Tests`.<br/>
  Например для `QuickMaths.MatrixBLL` -> `QuickMaths.MatrixBLL.Tests`.
* Каждый тестируемый класс должен иметь приставку `Tests`.<br/>
  Например для `Matrix.cs` -> `Matrix.Tests.cs`.
* На тесты распространяются [правила именования](#Правила-именования).
* Тесты пишем по принцу `ААА` (Arrange-Act-Assert) и явно указываем это комментариями.
  ```cs
   public void CanBeCreated()
   {
       // Arrange
       var size = 3;
       var table = new decimal[3, 3];

       // Act
       var exeption1 = Record.Exception(() => new Matrix(size, size));
       var exeption2 = Record.Exception(() => new Matrix(table));

       // Assert
       exeption1.Should().BeNull();
       exeption2.Should().BeNull();
    }
  ```
* `//Arrange` Можно упускать в тестах, когда это не нужно, например в тестировании конструкторов.
* В категориях желательно указывать тип тестируемого члена.
  Например: `[Trait("Category", "Constructors")]`, `[Trait("Category", "Properties")]` и т.п.
* Тесты элементов класса объединяются в регионы (`region`) по типу.
  ```cs
  #region Конструкторы

  [Fact(DisplayName = "Cannot be created when table is missing.")]
  [Trait("Category", "Constructors")]
  public void CanNotBeCreatedWhenTableIsMissing()
  {
      // Act
      
      // Assert
  }
  #endregion

  #region Свойства

  [Fact(DisplayName = "Can get rows count.")]
  [Trait("Category", "Properties")]
  public void CanGetRowsCount()
  {
      // Arrange 

      // Act

      // Assert
  }
  #endregion
  ```
* Открывающий регион должен быть отделен от тест-метода пустой строкой, закрывающий пишется без отступов.
  ```cs
  #region Свойства

  [Fact(DisplayName = "Can get rows count.")]
  [Trait("Category", "Properties")]
  public void CanGetRowsCount()
  {
      // Arrange 

      // Act

      // Assert
  }
  #endregion
  ```
* Теории с большим объемом данных создаются с помощью `TheoryData<>` и могут выноситься в 
  специальные классы, например `Matrix.Tests.Generator.cs`.<br/>
  Подробнее [здесь](https://andrewlock.net/creating-parameterised-tests-in-xunit-with-inlinedata-classdata-and-memberdata/) 
  и [здесь](https://andrewlock.net/creating-strongly-typed-xunit-theory-test-data-with-theorydata/).
  ```cs
  //Тест
  [Theory(DisplayName = "Can get row as matrix if index is valid.")]
  [Trait("Category", "Methods")]
  [MemberData(nameof(MatrixTestData.GetRowFromMatrixData), MemberType = typeof(MatrixTestData))]
  public void CanGetRowAsMatrix(Matrix matrix, long index, Matrix expectedMatrix)
  {
      // Arrange

      // Act

      // Assert
  }
  #endregion

  //Тестовые данные в `MatrixTestData`
  public static TheoryData<Matrix, long, Matrix> GetRowFromMatrixData
  {
      get
      {
          var data = new TheoryData<Matrix, long, Matrix>();

          data.Add(_matrix4, 0, new Matrix(new decimal[,] { { -5,  5,  5 } }));
          data.Add(_matrix4, 1, new Matrix(new decimal[,] { {  5, -5,  5 } }));
          data.Add(_matrix4, 2, new Matrix(new decimal[,] { {  5,  5, -5 } }));

          //Throws error data
          data.Add(_matrix4, -1, new Matrix(0,0));
          data.Add(_matrix4,  3, new Matrix(0,0));

          return data;
      }
  }
  ```
* Методы или свойства генераторов данных для тестов должны оканчиваться на `Data`.
***


# [Наверх](#Пространства-имён)

***