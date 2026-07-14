# [Tworzenie trójwarstwowej aplikacji internetowej z wykorzystaniem ASP.NET 2.0, C#, Spring.Net i NHibernate (2010)](https://stahe.github.io/pl-pam-aspnet-juin-2010/)

Niniejszy dokument opisuje krok po kroku proces tworzenia **SimuPaie**, aplikacji .NET przeznaczonej do symulacji obliczania wynagrodzeń pracowników placówek opieki nad dziećmi. Główny wątek jest dwojaki: **stworzenie przejrzystej architektury oprogramowania** oraz **wdrożenie rozwiązania przy użyciu ówczesnych technologii .NET**. Dokument opisuje w szczególności **architekturę trójwarstwową**, składającą się z warstwy danych (DAO), warstwy biznesowej i warstwy prezentacji, z których wszystkie są zintegrowane za pomocą **Spring IoC**.

## Cele kursu

Celem studium przypadku jest pokazanie, w jaki sposób można zaprojektować łatwą w utrzymaniu aplikację internetową poprzez wyraźny podział obowiązków:

- **Warstwa 1 – DAO**: dostęp do danych przechowywanych w bazie danych.
- **Warstwa 2 – Logika biznesowa**: obliczenia wynagrodzeń i reguły funkcjonalne.
- **Warstwa 3 – Interfejs użytkownika (UI)**: interakcja z użytkownikiem i wyświetlanie wyników.
- **Integracja** warstw za pomocą **interfejsów .NET** oraz **wstrzykiwania zależności za pomocą Spring IoC**.

Dokument opisuje również cykl przetwarzania żądania użytkownika: żądanie jest odbierane przez aplikację, w razie potrzeby przekazywane do warstwy logiki biznesowej, a następnie do warstwy danych, po czym odpowiednia odpowiedź jest wysyłana z powrotem do klienta.

## Kolejne wersje aplikacji

Wsparcie nie ogranicza się do jednej implementacji. Oferowane są różne warianty SimuPaie, aby zilustrować różne podejścia architektoniczne i interfejsowe:

1. **wersja ASP.NET z jednym formularzem** w architekturze jednowarstwowej;
2. analogiczna wersja, rozszerzona o **Ajax**;
3. **wersja ASP.NET z trzema warstwami** z wykorzystaniem **NHibernate** do dostępu do danych;
4. **wersja z wieloma widokami i jedną stroną**;
5. wersja po stronie serwera ukierunkowana na **usługi internetowe**;
6. wersja kliencka ASP.NET korzystająca z tej usługi;
7. **wersja z wieloma widokami i wieloma stronami**;
8. wersja kliencka usługi internetowej;
9. wariant trójwarstwowy, który w większym stopniu wykorzystuje klasy Spring, co ułatwia korzystanie z NHibernate;
10. wersja kliencka **FLEX**.

## Wymagania

Niniejszy dokument jest przeznaczony przede wszystkim dla osób o **średnim** poziomie zaawansowania. Zakłada on podstawową znajomość:

- **ASP.NET**
- **C# 2008**: klasy, interfejsy, dziedziczenie, polimorfizm
- **Spring IoC / wstrzykiwanie zależności**
- **trójwarstwowej architektury internetowej** oraz modelu **MVC**.

## Omówione narzędzia i technologie

Studium przypadku opiera się na spójnym zestawie narzędzi i frameworków:

- **Visual C# 2008**
- **Visual Web Developer Express 2008**
- **SQL Server Express 2005**
- **Spring.Net / Spring IoC**
- **NHibernate**
- **NUnit** do testów jednostkowych.

## Co oferuje to repozytorium

Materiał ten jest szczególnie interesujący dla czytelników, którzy:

- chcą zapoznać się z implementacją **architektury n-warstwowej** w środowisku .NET;
- chcą zobaczyć, jak można **oddzielić** od siebie warstwę prezentacji, logikę biznesową i dostęp do danych;
- chcą poznać wykorzystanie **Spring.Net** do kompozycji komponentów;
- chcą zapoznać się z integracją **NHibernate** w aplikacji internetowej ASP.NET;
- chcą przejść ścieżkę nauki, która prowadzi od prostej wersji do bardziej zaawansowanych wariantów.

## Treść materiałów szkoleniowych

Dokument opisuje ogólną architekturę aplikacji i już na pierwszej stronie, na podstawie schematu, ilustruje rolę użytkownika, aplikacji, trzech warstw oraz Spring IoC w koordynacji całości. Służy zatem zarówno jako **kurs architektury**, **przewodnik projektowy**, jak i **podstawa do praktycznej implementacji**.

