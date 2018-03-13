[Laborator TIP relevant](http://studenti.h23.ro/discipline/ti-p/proiect/04)

Pornești un git bash și **DOAR PRIMA OARĂ**:

~~~
git clone https://github.com/mcdobr/itp
~~~

De fiecare dată când vrei să lucrezi:
~~~
git pull // face sync între upstream(server github) și repo-ul local
~~~

Să zicem că modifici niște fișiere:
~~~
git status //îți arată ce fișiere s-au modificat
~~~

Perfect ar fi fiecare să lucreze pe un branch propriu

~~~
git branch nume_branch
git checkout nume_branch
~~~

~~~
git add _nume_fisiere_de_adaugat_la_commit // setezi ce modificări vrei să fie adăugate la commit
git commit -m "mesaj scurt și explicativ pt ce ai făcut" // efectiv creezi commit-ul (gândește-te la commit ca la un patch?)
git push origin nume_branch // cum ai numit branch-ul ăla... pe master mereu o SĂ FIE UN PROGRAM FUNCȚIONAL
~~~