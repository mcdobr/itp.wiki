[Laborator TIP relevant](http://studenti.h23.ro/discipline/ti-p/proiect/04)

# Clonarea unui repository

~~~
git clone https://github.com/mcdobr/itp
~~~

# Workflow

## Fiecare va lucra pe un branch diferit de master și apoi va face un PULL REQUEST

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

Acum dacă dai un `git status` vei putea verifica că te afli pe branch-ul local `nume_branch`.

~~~
git add _nume_fisiere_de_adaugat_la_commit // setezi ce modificări vrei să fie adăugate la commit
git commit -m "mesaj scurt și explicativ pt ce ai făcut" // efectiv creezi commit-ul (gândește-te la commit ca la un patch?)
git push origin nume_branch // cum ai numit branch-ul ăla... pe master mereu o SĂ FIE UN PROGRAM FUNCȚIONAL
~~~

În momentul ăsta, ai terminat cu git bash. Dacă crezi că ai ajuns într-un punct în care codul e destul de bun cât să facă parte din branch-ul master te duci pe branch-ul respectiv pe GitHub și dai `New pull request` și aștepți decizia liderului.

## GitHub

Fiecare membru poate și ar trebui să creeze issues. Dacă observi un bug => issue. Ai o întrebare? => issue. Pune-l în milestone-ul corespunzător etapei în care se află proiectul și pune un label care se potrivește. În cazul bug-urilor, oricine își poate asigna task-ul.

