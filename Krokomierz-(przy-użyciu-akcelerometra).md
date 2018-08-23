W poniższym tutorialu spróbujemy wykorzystać akcelerometr do stworzenia aplikacji liczącej kroki użytkownika idącego z telefonem w kieszeni.

1. Na początek w panelu _Designer_ zaprojektuj wygląd ekranu, tak żeby odpowiadał poniższemu rysunkowi:


  ![Ekran krokomierza](https://github.com/ypawlak/AppInventorTt/blob/master/WikiImages/krokomierz/krokomierz_layout.PNG)

  <details>
   <summary>Podpowiedź</summary>
   Potrzebne będą 3 przyciski i jedna etykieta (<i>Label</i>). Przyciski START i STOP trzeba umieścić w elemencie 
   <i>HorizontalArrangement</i> (poziome ułożenie) z menu <i>Layout</i> (układ), żeby zapewnić ich położenie w tej samej 
   linii poziomej.
  </details>


2. Następnie należy dodać do komponentów ekranu akcelerometr - przeciągnąć _AccelerometerSensor_ z menu czujników (_Sensors_). Po przeciągnięciu akcelerometr będzie widoczny w dolnym panelu niewidocznych komponentów (_Non-visible components_) oraz w ogólnym panelu _Components_ po prawej stronie.
![Dodanie komponentu akcelerometru](https://github.com/ypawlak/AppInventorTt/blob/master/WikiImages/krokomierz/krokomierz_accelerometer.PNG)