# Importarea repository-ului în Eclipse

`Import > Projects from Git > Clone URI > copiat URL (https://github.com/mcdobr/itp) la repo > toate branch-urile relevante (pot fi adăugate și mai târziu) > ... > Import existing eclipse projects > toate proiectele selectate > Finish`


Acum ar trebui să ai 4 proiecte importante. `Selectează GreasyPopcorn, click dreapta > Maven > Update project > Check pe Force update of snapshots/releases > așteaptă`.

# Structura proiectelor

Proiectul GreasyPopcorn e doar de fațadă și e rădăcina. Restul sunt module Maven ale proiectului.

Proiectul Core e o librărie comună pentru toate restul proiectelor ca să nu ne repetăm în cod. Nu va putea fi rulată efectiv fiindcă nu va avea `main()`.

Proiectul WebServer depinde de Core și de Jersey Core Client.

Proiectul WebServicesServer depinde de Core și de Jersey Core Server.