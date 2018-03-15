# Pagina de wiki pt it-p

### Referințe generale
[Cursurile de IP](http://florinleon.byethost24.com/curs_ip.htm)

### Reguli generale pentru toate limbajele
Comentariile și numele variabilelor/funcțiilor/claselor/interfețelor/etc vor fi în engleză fiindcă altfel ar degenera într-o romgleză foarte mișto.

Wiki-ul și commit-urile vor fi în română.

Vom folosi **camelCase**. Evitați să puneți underscore în codul vostru (constantele sunt excepția). Evident, dacă funcția din librărie îl folosește, aia e, nu e nicio problemă.

### Unelte de folosit (va urma)
* Eclipse
* Git
* Maven

### Git
În branch-ul master MEREU va fi cod care este funcțional. Fiecare va clona codul și va crea un branch separat astfel

~~~
git clone github.com/mcdobr/itp
git branch nume_branch_nou_pe_care_vei_lucra
~~~

Apoi verifici pe ce branch ești cu una dintre comenzile:
~~~
git status // îți arată pe ce branch ești în momentul ăsta
git branch // îți arată pe ce branch ești dar și ce branch-uri mai sunt
~~~

Apoi setezi branch-ul current pe unul din ele
~~~
git checkout nume_branch_nou_pe_care_vei_lucra
~~~

### Java

Voi seta proiectul (sau proiectele) astfel încât atunci când se dă save, codul să fie auto formatat după un anumit stil ca să fie codul consecvent cât de cât la toată lumea. Cel mai ok cred că ar fi cu 4 spații în loc de tab și unindent cu shift-tab.

[Reguli de numire a variabilelor](http://www.oracle.com/technetwork/java/javase/documentation/codeconventions-135099.html)

### Documentație

Vom folosi LibreOffice 6.0.1 ca la SM-P pentru consecvență și template-ul dat la materia aia. Am să setez în `.gitattributes` să îl vadă ca fișier binar ca să nu facă chestii ciudate cu Line-Endings.

### Diagrame

[Vezi aici.](https://github.com/mcdobr/itp/wiki/Diagrame)

## VA URMA