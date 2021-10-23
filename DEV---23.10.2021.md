Model danych

Postanawiam utworzyć model danych na podstawie przypadków użycia v1 które sobie ustaliłem. Nie będzie to pokrywać całości potrzeb ale na start zdecydowanie wystarczy.

Tworze Domeny i tabele

"Słownikowe" tabele sprzętu siłownianego. 
Robimy podział na maszyny oraz drugą na całą resztę, czyli od sztang/hantelek po gumy oporowe. Drążki też będą w equipment
machine, zawiera id, nazwę, opis i partie ciała które są angażowane.
equipment zawiera id, nazwa, wagę, typ (barbell, dumbell, kettlebell, weight, other)

Następnie robię obiekt Assortment (asortyment) która zawiera powiązanie pomiędzy siłownią a sprzętem. 
Jedno assortment per siłownia. Chyba wolałbym żeby to był embeddable, ale musze pomyślec jak to ma działać. Wrócę do tego jak napiszę obiekt siłowni.
