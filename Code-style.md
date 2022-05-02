# **CODE STYLE**

## Содержание
* [Фигурные скобки](#Фигурные-скобки)
* [Правила именования](#Правила-именования)

## Фигурные скобки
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
## Правила именования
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
