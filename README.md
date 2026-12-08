# MalcaZdej

## 1. Ime in namen aplikacije
**MalcaZdej** je preprosta spletna aplikacija v Djangou, namenjena pregledu dnevne ponudbe šolskih malic ter enostavnemu naročanju in upravljanju ponudbe za dijake in osebje.

## 2. Navodila za namestitev in zagon
1. Klonirajte repozitorij:
   ```bash
   git clone [https://github.com/azbe-bit/MalcaZdej]
   (https://github.com/azbe-bit/MalcaZdej)
  1. Klonirajte repozitorij:
   ```bash
   git clone [https://github.com/TVOJE_UPORABNISKO_IME/MalcaZdej.git](https://github.com/TVOJE_UPORABNISKO_IME/MalcaZdej.git)
   cd MalcaZdej
   
   python -m venv .venv
   .venv\Scripts\Activate.ps1

   pip install -r requirements.txt

   python manage.py makemigrations
   python manage.py migrate

   python manage.py createsuperuser

   python manage.py runserver

   ```
