W poniższym tutorialu spróbujemy wykorzystać akcelerometr do stworzenia aplikacji liczącej kroki użytkownika idącego z telefonem w kieszeni. Akcelerometr to urządzenie znajdujące się w większości telefonów z systemem Android, które mierzy przyspieszenie osiągane przez telefon w danej chwili. Mówiąc prościej akcelerometr jest w stanie wykryć kiedy telefon się rusza oraz powiedzieć, w którym kierunku i z jakim przyspieszeniem. Nasz projektowany krokomierz działa według bardzo prostej zasady - w momencie gdy akcelerometr wykryje wstrząs traktujemy to jako krok.

### 1. Układ ekranu

Na początek w panelu _Designer_ zaprojektuj wygląd ekranu, tak żeby odpowiadał poniższemu rysunkowi:

![Ekran krokomierza](https://github.com/ypawlak/AppInventorTt/blob/master/WikiImages/krokomierz/krokomierz_layout.PNG)

  <details>
   <summary>Podpowiedź</summary>
   Potrzebne będą 3 przyciski i jedna etykieta (<i>Label</i>). Przyciski START i STOP trzeba umieścić w elemencie 
   <i>HorizontalArrangement</i> (poziome ułożenie) z menu <i>Layout</i> (układ), żeby zapewnić ich położenie w tej samej 
   linii poziomej.
  </details>


Następnie dodaj do komponentów ekranu akcelerometr - przeciągnij _AccelerometerSensor_ z menu czujników (_Sensors_) na ekran. Po przeciągnięciu akcelerometr będzie widoczny w dolnym panelu niewidocznych komponentów (_Non-visible components_) oraz w ogólnym panelu _Components_ po prawej stronie.
![Dodanie komponentu akcelerometru](https://github.com/ypawlak/AppInventorTt/blob/master/WikiImages/krokomierz/krokomierz_accelerometer.PNG)

### 2. Zaprogramowanie licznika

Po zaprojektowaniu ekranu w panelu _Designer_ możemy przejść do programowania działania aplikacji w panelu _Blocks_. Zgodnie z założeniami, chcemy powiększać o 1 (w informatyce mądrze mówi się na tę operację _inkrementacja_) nasz licznik kroków, w momencie, gdy akcelerometr wykryje wstrząs. W jaki sposób będziemy jednak przechowywać ten licznik? Będziemy musieli użyć do tego _zmiennej_.
#### Zmienna
> to element programu, któremu nadajemy nazwę, służący do przechowywania różnych wartości. Przed użyciem należy wprowadzić zmienną do programu - zadeklarować że będzie istniała zmienna o takiej nazwie oraz przypisać jej początkową wartość (inicjalizacja). Po zadeklarowaniu możemy odczytywać i zapisywać zmienną - odczyt to pobranie aktualnie przechowywanej przez nią wartości, zapis to przypisanie zmiennej nowej wartości.

W przypadku licznika kroków tego właśnie potrzebujemy - elementu programu, który będziemy odczytywać (w momencie wyświetlania na ekranie) oraz odczytywać i zapisywać (w momencie dodawania 1 po wykryciu wstrząsu).

W środowisku _App Inventor_ istnieją dwa rodzaje zmiennych globalne i lokalne. Na razie zajmiemy się tylko globalnymi. Zmienną globalną jednocześnie deklaruje się i inicjalizuje blokiem _initialize global [nazwa zmiennej] to_ do którego należy doczepić wartość początkową, którą chcemy przypisać do zmiennej. Blok ten możemy znaleźć w blokach wbudowanych (ang. _Built-in_), pod kategorią _Variables_ (ang. _zmienne_):

![Bloki pod kategorią Variables](https://github.com/ypawlak/AppInventorTt/blob/master/WikiImages/krokomierz/zmienne.PNG)

Poza blokiem inicjalizującym zmienną globalną w kategorii _Variables_ mamy też bloki _get_ i _set_, które służą do wspomnianego odczytu i zapisu zmiennej.

Dodajemy więc blok z nową zmienną, którą nazywamy _licznikKrokow_ (dobrym zwyczajem jest brak spacji oraz polskich znaków w nazwach zmiennych; dobrym zwyczajem jest też nazywanie zmiennych zgodnie z ich przeznaczeniem). Zgodnie z planem chcemy zwiększać licznik o 1, w momencie gdy akcelerometr wykryje wstrząs oraz wyświetlić ten wynik na ekranie. Dokładnie w tym momencie jest wywoływane zdarzenie _Shaking_ akcelerometra. Oprogramuj zdarzenie _Shaking_ używając operacji _get_ i _set_ na zmiennej _licznikKrokow_ oraz wyświetlając aktualną (po zwiększeniu) wartość licznika na ekran.


<details>
   <summary>Kod programu na tym etapie</summary>
   <img src="https://github.com/ypawlak/AppInventorTt/blob/master/WikiImages/krokomierz/shaking_prog1.PNG"/>
</details>


### 3. Oprogramowanie działania przycisków
