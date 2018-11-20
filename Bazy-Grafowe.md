Bazy Grafowe na przykładzie neo4j

zaczniemy od pobrania obrazu, przy okazji zamontujemy katalog host w kontenerze, wiec w miejsce [host_dir] wybierz jakiś katalog roboczy

sudo docker run -v [host_dir]:/home/ext/ -p 7474:7474 -p 7473:7473 -p7687:7687 -ti michalmeina/bdii:neo4j /bin/bash

zadania 
1. skonfigurujemy oraz uruchomimy (umozliwienie dostępu do serwera z adresów 0.0.0.0)
2. załaduj bazę movies do bazy danych
3. zadania...



