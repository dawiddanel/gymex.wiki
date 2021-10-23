Model danych

Postanawiam utworzyć model danych na podstawie przypadków użycia v1 które sobie ustaliłem. Nie będzie to pokrywać całości potrzeb ale na start zdecydowanie wystarczy.

Tworze Domeny i tabele

"Słownikowa" tabela sprzętu siłownianego. 
Przez chwile myslalem czy nie zrobic tego jako single table z inheritance, ale zrezygnowałem biorac pod uwage przyszle problemy z ewentualnym rzutowaniem wyswietlaniem itd. Mysle ze podzial maszyny (w tym 
Robimy podział na maszyny oraz drugą na całą resztę, czyli od sztang/hantelek po gumy oporowe. Drążki też będą w equipment
machine, zawiera id, nazwę, opis, typ (kardio/strength) i partie ciała które są angażowane.
equipment zawiera id, nazwa, wagę, typ (barbell, dumbell, kettlebell, weight, other)

Następnie robię obiekt Assortment (asortyment) która zawiera powiązanie pomiędzy siłownią a sprzętem. 
Jedno assortment per siłownia. Zdecydowałem na połączenie sie One to one, razem z mapsId zeby to bylo scisle powiązane.

W obiekcie asortymentu łaczymy sie jedne od wielu z encja pod nazwa equipment, ktora zawiera definicje i ilosc dla danej maszynki.

Tworzę obiekt siłowni.
Dodaję mu ID
dodaje nazwe
dodaję adres
dodaję asortyment

DODAJE ZAJĘCIA
Przy dodawaniu zajęć sie musze zatrzymac, bo to jest bardzo wazna czesc systemu. 
Przyszlo mi do glowy ze do zajęć mógłby być przypisany trener. Teraz czy trener = pracownik? Niekoniecznie, wiec pytanie czy dodajemy taka dodatkowa role do systemu i mozliwosci dla niego zeby sobie przegladac tylko zajecia na ktore jest wpisany? czy moglby je odwolac? wedlug mnie nie, musi to zglosic pracownikowi. 
Narazie zrobie bez trenera a potem go rozważymy.
Zajęcia mają
ID
datę odbycia się
czas trwania w minutach
Ilość ludzi (która będzie potem w systemie zmieniana na podstawie reguł obostrzeniowych.

Dodaje tez tabelke słownikową do zajęć, tak żeby nie było trzeba za każdym razem wbijać od zera wszystkiego a korzystać z pełnej bazy.

Zeby nie laczyc listy zajęć bezpośrednio z obiektem silowni dodaje obiekt Timetable, czyli po prostu grafik. To jest przelotka taka sama jak assortment w zasadzie.

Teraz jeszcze jako dodatkowe elementy które wypadałoby dodać to:
Karnet.
Tabelka Limits, które będzie sprawdzała czy można się zapisać na siłownię.
Uznaje tez ze trzeba wykastrowac tabelke user do minimum, a potem zrobic rozroznienie na klienta/pracownika/trenera/wlasciciela.

Robie to
Klient bedzie miec dodatkowo: liste aktywnosci w ktorych bral udzial, informacje o karnecie
Pracownik ma dodatkowo: nic
Trener ma dodatkowo: liste aktywnosci w ktorych jest wpisany jako trener
Wlasciciel ma dodatkowo: nic
