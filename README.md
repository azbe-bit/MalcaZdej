Navodila za lokalni zagon (Windows / CMD)

Lokalna baza podatkov (db.sqlite3) ni vključena v repozitorij, zato jo ob prvem zagonu ustvarimo z migracijami.

Kloniranje repozitorija in premik v mapo projekta:

D:
git clone https://github.com/azbe-bit/MalcaZdej.git
cd D:\MalcaZdej


Ustvarjanje in aktivacija virtualnega okolja (venv):

python -m venv venv
venv\Scripts\activate


Namestitev odvisnosti:

pip install -r requirements.txt


Priprava podatkovne baze (migracije):

python manage.py migrate


Ustvarjanje skrbniškega računa (Superuser):

python manage.py createsuperuser


Zagon razvojnega strežnika:

python manage.py runserver


Po zagonu odprite brskalnik na naslovu:

Aplikacija: http://127.0.0.1:8000/

Administracija: http://127.0.0.1:8000/admin/
