## I. Dokumentacja do lab. nr 8 - "Interfejsy i klasy abstrakcyjne"
## II. Roch Majkowski - grupa 1, semestr III
## III. Przedmiot - "Programowanie obiektowe"

## IV. Opis zadania do realizacji

Do zrealizowania były następujące zadania:

1. Zdefiniuj interfejs `Payable` z metodą `pay(double amount)` oraz przygotuj dwie implementacje: `CashPayment` i `CardPayment`.
2. Utwórz interfejs `Reportable` z metodą `generateReport()` i zaimplementuj go w dwóch różnych klasach domenowych.
3. Zbuduj abstrakcyjną klasę `Vehicle` z polami `brand`, `year` i abstrakcyjną metodą `start()`, a następnie klasy `Car` i `Bike`.
4. Pokaż w `main`, jak przechowywać obiekty różnych klas implementujących ten sam interfejs w jednej kolekcji.
5. Dodaj do interfejsu jedną metodę domyślną (`default`) i jedną statyczną, a następnie wykorzystaj je w przykładzie.
6. Napisz krótkie porównanie: kiedy w Twoim projekcie lepiej użyć interfejsu, a kiedy klasy abstrakcyjnej (minimum 5 zdań).

## V. Technologie wykorzystane w zadaniu
  - Java

## VI. Realizacja zadania
<br>

## 1. Zadanie - interfejs `Payable`

Kod wykorzystany do rozwiązania zadania (zadań):

### Interfejs `Payable`

```java
package Zadanie_1;

public interface Payable {
    void pay(double amount);
}
```

### Klasa `CashPayment`

```java
package Zadanie_1;

public class CashPayment implements Payable {
    @Override
    public void pay(double amount){
        System.out.println("Zapłaciłeś "+ amount + " zł w gotówce.");
    }
}
```

### Klasa `CardPayment`

```java
package Zadanie_1;

public class CardPayment implements Payable {
    @Override
    public void pay(double amount) {
        System.out.println("Zapłaciłeś " + amount + " zł za pomocą karty.");
    }
}
```

### Klasa `Main` (fragment)

```java
System.out.println("=== Zadanie 1 ===");

CashPayment cashPayment = new CashPayment();
cashPayment.pay(105.75);

CardPayment cardPayment = new CardPayment();
cardPayment.pay(999.99);
```

#### 1a. Zrzuty ekranu pokazujące wynik działania aplikacji/skryptu:
![wynik-zadania-1](images/dzialanie_zad1.png)

#### 1b. Struktura projektu/programu:
![struktura-projektu](images/struktura_zad1.png)

#### 1c. Wnioski:
- Interfejs `Payable` deklaruje tylko metodę `pay(double amount)` bez żadnej implementacji i bez pól.
- Klasy `CashPayment` i `CardPayment` implementują go słowem `implements`.

<br>

## 2. Zadanie - interfejs `Reportable`

Kod wykorzystany do rozwiązania zadania (zadań):

### Interfejs `Reportable`

```java
package Zadanie_2;

public interface Reportable {
    void generateReport();
}
```

### Klasa `Invoice`

```java
package Zadanie_2;

public class Invoice implements Reportable {
    private final String number;
    private final double netAmount;
    private final double vat;

    public Invoice(String number, double netAmount, double vat) {
        this.number = number;
        this.netAmount = netAmount;
        this.vat = vat;
    }

    @Override
    public void generateReport() {
        double gross = netAmount * (1 + vat);
        System.out.println("=== Faktura ===");
        System.out.println("Data: " + number);
        System.out.println("Brutto: " + gross + " zł");
    }
}

```

### Klasa `Employee`

```java
package Zadanie_2;

public class Employee implements Reportable {
    private final String name;
    private final String position;
    private final int workedHours;

    public Employee(String name, String position, int workedHours) {
        this.name = name;
        this.position = position;
        this.workedHours = workedHours;
    }

    @Override
    public void generateReport() {
        System.out.println("=== Raport pracownika ===");
        System.out.println("Imię: " + name);
        System.out.println("Stanowisko: " + position);
        System.out.println("Przepracowane godziny: " + workedHours);
    }
}

```

### Klasa `Main` (fragment)

```java
        System.out.println("\n=== Zadanie 2 ===");

Reportable invoice = new Invoice("2026-11-24", 1000.0, 0.23);
Reportable employee = new Employee("Jan Daciuk", "Wykładowca", 96);

        invoice.generateReport();
        employee.generateReport();
```

#### 2a. Zrzuty ekranu pokazujące wynik działania aplikacji/skryptu:
![wynik-zadania-2](images/dzialanie_zad2.png)

#### 2b. Struktura projektu/programu:
![struktura-projektu](images/struktura_zad2.png)

#### 2c. Wnioski:
- Obie klasy nie mają wspólnej klasy bazowej; laczy je tylko interfejs

<br>

## 3. Zadanie - klasa abstrakcyjna `Vehicle`

Kod wykorzystany do rozwiązania zadania (zadań):

### Klasa abstrakcyjna `Vehicle`

```java
package Zadanie_3;

public abstract class Vehicle {
    private final String brand;
    private final int year;

    public Vehicle(String brand, int year) {
        this.brand = brand;
        this.year = year;
    }

    public String getBrand() { return brand; }
    public int getYear() { return year; }

    public abstract void start();

    public abstract String getType();
    public abstract int getPassengerAmount();

    @Override
    public String toString() {
        return String.format("%s %s (%d), passengers: %d",
                getType(), brand, year, getPassengerAmount());
    }
}
```

### Klasa `Car`

```java
package Zadanie_3;

public class Car extends Vehicle {
    private final int doorAmount;

    public Car(String brand, int year, int doorAmount) {
        super(brand, year);
        this.doorAmount = doorAmount;
    }

    @Override
    public String getType() { return "Car"; }

    @Override
    public int getPassengerAmount() { return 5; }

    @Override
    public void start() {
        System.out.println("Vroom vroom vroom");
    }
}
```

### Klasa `Bike`

```java
package Zadanie_3;

public class Bike extends Vehicle {
    public Bike(String brand, int year) {
        super(brand, year);
    }

    @Override
    public String getType() { return "Bike"; }

    @Override
    public int getPassengerAmount() { return 1; }

    @Override
    public void start() {
        System.out.println("Huss huss huss");
    }
}
```

### Klasa `Main` (fragment)

```java
        System.out.println("\n=== Zadanie 3 ===");

Vehicle car = new Car("Toyota", 2023, 5);
Vehicle bike = new Bike("Trek", 2024);

        System.out.println(car);
        car.start();
        System.out.println(bike);
        bike.start();

// Próba utworzenia obiektu klasy abstrakcyjnej:
// Vehicle vehicle = new Vehicle("Test", 2000);
// Błąd kompilacji: java: Vehicle is abstract; cannot be instantiated
```

#### 3a. Zrzuty ekranu pokazujące wynik działania aplikacji/skryptu:
![wynik-zadania-3](images/dzialanie_zad3.png)

#### 3b. Struktura projektu/programu:
![struktura-projektu](images/struktura_zad3.png)

#### 3c. Wnioski:
- `Vehicle` jest klasą abstrakcyjną z polami `brand` i `year`
- Klasy `Car` i `Bike` dziedziczą po `Vehicle` i implementują metody abstrakcyjne (`Vroom vroom vroom` i `Huss huss huss`).
- Próba utworzenia obiektu klasy abstrakcyjnej `new Vehicle("Test", 2000)` daje błąd kompilacji: `java: Vehicle is abstract; cannot be instantiated`.

<br>

## 4. Zadanie - kolekcja obiektów o wspólnym interfejsie

Kod wykorzystany do rozwiązania zadania (zadań):

### Interfejs `Payable` i jego implementacje

```java
package Zadanie_1;

public interface Payable {
    void pay(double amount);
}
```

### Klasa `Main` (fragment)

```java
        System.out.println("\n=== Zadanie 4 ===");

List<Payable> payments = List.of(
        new CashPayment(),
        new CardPayment(),
        new CashPayment()
);

double[] amounts = {20.0, 350.5, 7.99};
        for (int i = 0; i < payments.size(); i++) {
        payments.get(i).pay(amounts[i]); // wywołanie metody interfejsu na każdym elemencie
        }
```

#### 4a. Zrzuty ekranu pokazujące wynik działania aplikacji/skryptu:
![wynik-zadania-4](images/dzialanie_zad4.png)

#### 4b. Wnioski:
- Kolekcja `List<Payable>` ma typ interfejsu, czyli przechowuje obiekty różnych klas `CashPayment` i `CardPayment`.
- W pętli na każdym elemencie wywoływana jest metoda `pay(...)`.
- Dodanie kolejnej klasy, która korzysta z `Payable` nie wymaga zmiany kodu.

<br>

## 5. Zadanie - metody `default` i `static` w interfejsie

Kod wykorzystany do rozwiązania zadania (zadań):

### Interfejs `Greeting`

```java
package Zadanie_5;

public interface Greeting {
    String name();

    default void greet() {
        print("Hello, " + name() + "!");
    }

    static boolean nameIsTrue(String name) {
        return name != null && !name.isBlank();
    }

    private void print(String text) {
        System.out.println("[Greeting] " + text);
    }
}
```

### Klasa `Student`

```java
package Zadanie_5;

public class Student implements Greeting{
    private final String name;
    public Student(String name) { this.name = name; }
    @Override
    public String name() { return name; }
}
```

### Klasa `Professor`

```java
package Zadanie_5;

public class Professor implements Greeting {
    private final String surname;
    public Professor(String surname) { this.surname = surname; }

    @Override
    public String name() { return "prof. " + surname; }

    @Override
    public void greet() {
        System.out.println("Good morning, " + name() + ".");
    }
}
```

### Klasa `Main` (fragment)

```java
        System.out.println("\n=== Zadanie 5 ===");

        System.out.println(Greeting.nameIsTrue("Adam"));
        System.out.println(Greeting.nameIsTrue(" "));

List<Greeting> people = List.of(new Professor("Brzęczyszczykiewicz"), new Student("Jan"));
        for (Greeting g : people){
        g.greet();
        }
```

#### 5a. Zrzuty ekranu pokazujące wynik działania aplikacji/skryptu:
![wynik-zadania-5](images/dzialanie_zad5.png)

#### 5b. Struktura projektu/programu:
![struktura-projektu](images/struktura_zad5.png)

#### 5c. Wnioski:
- W `Main` obie metody są użyte:
  * statyczna do sprawdzenia imienia.
  * domyślna na liście `List<Greeting>`.

  <br>

## 6. Zadanie - 5 Zdań, Interfejs lub klasa abstrakcyjna

W moim projekcie lepsze jest użycie interfejsu tam, gdzie tylko ma znaczenie to co obiekt potrafi, czyli dla `Payable`, `Reportable`, `Greeting`. Natomiast klasy `CashPayment` i `CardPayment` nie mają wspólnego stanu, dlatego wystarczył im tylko `pay(double amount)`. Dlatego w zadaniu 4 mozna było umieścic inne płatności w jednej liście, na których było wywołane `pay(...)`. W skrócie interfejs jest lepszy, gdy obiekt musi spełnić wiele ról.
Klasę abstrakcyjną wykorzystałem dla `Vehicle` z tego powodu, że `Car` i `Vehicle` dziedziczą i mają wspólny stan dla `brand` i `year`; wspólny konstruktor, różnią się tylko `start()`. Interfejs może mieć tylko stałe, więc nie można tam przechować danych.

#### 6a. Wnioski:

- Gdy potrzebny jest kontrakt lub wiele ról, to wtedy lepiej użyć interfejsu; Gdy klasy dzielą stan i implementację, to lepiej wtedy użyć klasy abstrakcyjnej. Implementacja interfejsu lub klasy abstrakcyjnej nie wyklucza ich współistnienia! Mogą wspólnie działać ze sobą.