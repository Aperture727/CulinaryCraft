# Ghidul Comenzilor Git utilizate în Proiect

Acest document descrie detaliat comenzile Git utilizate pentru configurarea, gestiunea versiunilor și publicarea repository-ului aplicației **CulinaryCraft**.

---

### 1\. Inițializarea Depozitului Local

```
git init

```

* **Descriere**: Inițializează un nou depozit Git în directorul curent de lucru. Comanda creează directorul ascuns `.git` care conține întreaga structură de urmărire a versiunilor și istoricul proiectului.

---

### 2\. Verificarea Stării Fișierelor

```
git status

```

* **Descriere**: Afișează starea curentă a directorului de lucru și a zonei de staging. Oferă informații despre fișierele modificate, fișierele neurmărite (*untracked files*) și fișierele pregătite pentru commit.

---

### 3\. Pregătirea Fișierelor pentru Commit (Staging Area)

```
git add .

```

* **Descriere**: Adaugă toate fișierele noi și modificate din directorul curent în zona de staging (*Index*). Punctul (`.`) indică includerea tuturor fișierelor și subdirectoarelor din proiect.

---

### 4\. Salvarea Istorică a Versiunii (Commit)

```
git commit -m "Initial commit: Adaugare documentatie SRS, diagrame UML si prototip Figma"

```

* **Descriere**: Creează o nouă versiune (*snapshot*) a fișierelor aflate în staging. Opțiunea `-m` permite atașarea unui mesaj explicativ clar despre modificările efectuate în această versiune.

---

### 5\. Configurarea Ramurii Principale

```
git branch -M main

```

* **Descriere**: Redenumește ramura curentă în `main` (standardul actual recomandat pentru dezvoltare), asigurând compatibilitatea cu depozitele la distanță.

---

### 6\. Conectarea la Depozitul Remote (GitHub)

```
git remote add origin
