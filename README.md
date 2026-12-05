# CulinaryCraft — Mobile Recipe Management System

<img width="1335" height="874" alt="CulinaryCraft" src="https://github.com/user-attachments/assets/4afa8718-6c12-41d9-9203-3363b065cef0" />

## Despre Proiect

**CulinaryCraft** este o soluție software mobilă destinată pasionaților de gastronomie, proiectată pentru a simplifica descoperirea, organizarea și distribuirea rețetelor culinare. Aplicația conectează utilizatorii într-o comunitate culinară activă, integrând un flux complet de la căutarea rapidă a preparatelor până la propunerea și moderarea conținutului nou.

Proiectul a fost elaborat în cadrul disciplinei *Planificarea și Proiectarea Aplicațiilor Software* (Varianta 6), respectând standardele de analiză a cerințelor (SRS), modelare UML și proiectare UI/UX la fidelitate înaltă.

---

## Funcționalități Principale (Key Features)

### 1\. Căutare și Filtrare Avansată

* Căutare în timp real după titlul preparatului sau ingrediente disponibile.
* Filtrare rapidă pe categorii gastronomice (*Mic Dejun, Prânz, Desert, Vegetarian*).
* Afișarea metadatelor esențiale: timp de preparare, porții și nivel de dificultate.

### 2\. Managementul și Adăugarea Rețetelor

* Formular dedicat pentru trimiterea rețetelor proprii (titlu, listă structurată de ingrediente, pași secvențiali și fotografie).
* Validarea datelor la nivel de interfață înainte de procesare.
* Salvarea automată în stare de moderare (*Pending Approval*).

### 3\. Modul de Moderare și Control al Calității

* Interfață dedicată pentru moderatori în vederea examinării conținutului propus.
* Sistem de aprobare/respingere cu notificarea autorului pentru menținerea standardelor comunității.

### 4\. Arhitectură Responsive și Mobile-First

* Interfață optimizată nativ pentru interacțiune tactilă (touch-friendly targets).
* Stil minimalist cu ierarhie vizuală clară și lizibilitate sporită pe ecrane smartphone.

---

## Especificații Tehnice și Modelare Systemic (UML &amp; SRS)

### Specificații de Sistem (SRS)

* **Cerințe Funcționale**: Implenentarea modulelor de *Search*, *Recipe Creation*, *Recipe Viewing* și *Content Moderation*.
* **Cerințe Nefuncționale**: Timp de răspuns &lt; 2s la căutare, disponibilitate 99.5%, securitate bazată pe roluri (User / Moderator) și arhitectură optimizată pentru dispozitive mobile.

### Modelare UML

Arhitectura funcțională a fost proiectată prin intermediul diagramelor UML:

1. **Diagrama Use Case**: Stabilește granițele sistemului și interacțiunea actorilor (*Utilizator* și *Moderator*) cu cazurile de utilizare principale. <img width="930" height="769" alt="Screenshot_2026-12-05_12-07-37" src="https://github.com/user-attachments/assets/16384c46-9760-4a41-a374-09e365e1be9f" />
<img width="882" height="494" alt="Screenshot_2026-12-05_12-08-06" src="https://github.com/user-attachments/assets/4d655973-260d-4681-98cf-485d9363ec9e" />

2. **Diagrama Activity**: Modelează fluxul logic al procesului de adăugare a unei rețete, de la completarea formularului, validare, salvare în baza de date până la verificarea și publicarea de către Moderator. ![Uploading Screenshot_2026-12-05_12-07-37.png…]()


---

## Prototipul UI/UX (Figma Specifications)

Designul aplicației este implementat în Figma la nivel **High-Fidelity**, utilizând un sistem de design centrat pe utilizator:

* **Ecranul 1 — Home &amp; Discovery**: Header cu avatar de profil, bară de căutare integrată, selector orizontal de categorii și feed de carduri interactive cu opțiune de salvare la favorite.
* **Ecranul 2 — Recipe Detail**: Hero image de mare rezoluție, panou cu metadate (*Timp, Porții, Dificultate*), listă interactivă de ingrediente cu casete de bifat și parcurgere pas-cu-pas a instrucțiunilor.
* **Ecranul 3 — Add Recipe Modal**: Interfață modală curată pentru introducerea rapidă a rețetelor noi de către utilizatori.

---

## Tehnologii și Instrumente Utilizate

* **UI/UX Design**: Figma (Mobile Prototyping &amp; Style Guide)
* **Modelare UML**: PlantUML / Diagrams.net
* **Version Control**: Git &amp; GitHub
* **Documentație**: Markdown / Standard IEEE SRS
