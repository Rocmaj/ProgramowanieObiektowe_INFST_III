## I. Dokumentacja do projektu nr. 2 - "System rezerwacji wizyt"
## II. Roch Majkowski - grupa 1, semestr III
## III. Przedmiot - "Programowanie obiektowe"

## IV. Opis Zagadnień do projektu

1.	Zdefiniowanie struktury pakietów; takich jak (booking.domain, booking.service, booking.app, booking.util) oraz przygotowanie oddzielnej klasy Main w której program zostanie wywołany, czyli przepływ od wolnego terminu do rezerwacji. Klasa Main będzie w pakiecie booking.app.
    <br></br>
2.  Model osób i hierarchia dziedziczenia. W booking.domain utworzenie abstrakcyjnej klasy Person, która będzie miała przykładowo dane (id, firstName, lastName, email). Zostanie też utworzona klasa Client i Specialist, które będą dziedziczyły po Person, dodając dla nich atrybuty, które są ekskluzywne dla danej klasy.
    <br></br>
3.  Modelowanie czasu i walidacja. Zaimplementowanie klasy TimeSlot w booking.domain z polami start (LocalDateTime), end (LocalDateTime) oraz occupied (Boolean). W konstruktorze zostanie wymuszona reguła niezmiennika: end będzie późniejsze niż start; inaczej będzie IllegalArgumentException. Dodatkowo do projektu można dodać metodę pomocniczą overlapsWith(Timeslot other), która sprawdzi czy nakładają się przedziały czasowe.
    <br></br>
4.  Dodanie kontraktu rezerwacyjnego. Zdefiniowanie interfejsu Schedulable w booking.domain, który określa metody getAvailableSlots() oraz bookSlot(TimeSlot slot) oraz zaimplementowanie interfejsu w klasie Specialist.
    <br></br>
5.  Zaimplementowanie logiki biznesowej, czyli serwisy. Utworzenie klasę wartości Reservation, która łączy Client, Specialist oraz TimeSlot. W booking.service zaimplementowanie BookingService, który weryfikuje dostępność terminu oraz sprawdza ewentualne kolizje i rejestruje nową rezerwację.
    <br></br>
6.  Zadbanie o kapsułkowanie i ochronę stanu. Zabezpieczenie wewnętrzne kolekcje, czyli listy slotów w Specialist, listy rezerwacji w BookingService. Zwrócenie kolekcji jako niemodyfikowalne widoki. Ograniczenie widoczności pól i metod pomocniczyc (private, modyfikator pakietowy).
    <br></br>
7.  Przygotowanie eksportu danych i raportu. Zdefiniowanie interfejsu Exportable z metodami do generowania tekstu oraz CSV. W pakiecie booking.util przygotowanie mechanizmu, który formatuje dane do tabeli tekstowej oraz formatu CSV.
    <br></br>
8.  Rozszerzenie projektu o dodatkowy wariant. Klasa Specialist stanie się abstrakcyjna z metodą getDefaultAppointmentDuration(). Utworzenie co najmniej dwie Konkretne podklasy, przykładowo podklasa Doctor, która trwa 20 minut oraz Surgeon, która trwa 60 minut. Dostosowanie ScheduleService, żeby podczas generowania grafiku pobierał czas trwania wizyty polimorficznie z obiektu specjalisty (bez if/instanceof).


## V. Technologie wykorzystane w projekcie
  - Java

