# My Simple Webpage

## 1. Descrierea proiectului

**My Simple Webpage** este un proiect web de prezentare personală, realizat folosind tehnologii fundamentale de dezvoltare Front-End: HTML5 și CSS3.

Pagina web are rolul de a prezenta informații generale despre autor, de a organiza conținutul în mai multe secțiuni și de a afișa o galerie de imagini.

Proiectul urmărește dezvoltarea competențelor de bază în:
- Structurarea semantică a documentelor HTML.
- Organizarea și prezentarea conținutului web.
- Utilizarea elementelor de navigare între secțiuni.
- Aplicarea stilurilor CSS pentru îmbunătățirea aspectului vizual.
- Organizarea imaginilor într-o galerie.

Pagina poate reprezenta un punct de plecare pentru dezvoltarea unui portofoliu personal online.

---

## 2. Tehnologii utilizate

Proiectul utilizează următoarele tehnologii:

### HTML5
HTML5 este utilizat pentru definirea structurii și organizarea conținutului paginii web.

Principalele elemente HTML utilizate sunt:
- `<header>` – definește zona de antet a paginii.
- `<nav>` – conține meniul de navigare.
- `<main>` – delimitează conținutul principal.
- `<section>` – organizează conținutul în secțiuni tematice.
- `<h1>` și `<h2>` – definesc titlurile și subtitlurile.
- `<p>` – permite afișarea paragrafelor de text.
- `<div>` – grupează elementele galeriei.
- `<img>` – permite afișarea imaginilor.
- `<footer>` – definește subsolul paginii.
- `<a>` – creează legături către secțiunile paginii.

### CSS3
CSS3 este utilizat prin intermediul fișierului extern `styles.css`.

Acesta are rolul de a controla aspectul vizual al paginii, inclusiv:
- Culorile elementelor.
- Fonturile și dimensiunile textului.
- Spațierea dintre elemente.
- Alinierea și poziționarea conținutului.
- Aspectul meniului de navigare.
- Organizarea vizuală a galeriei de imagini.
- Adaptarea interfeței la diferite dimensiuni ale ecranului, dacă sunt definite reguli responsive.

Separarea codului CSS de structura HTML permite o organizare mai clară și facilitează modificarea designului.

---

## 3. Structura și funcționalitățile paginii web

Pagina este organizată în trei zone principale:
1. Antetul (`header`).
2. Conținutul principal (`main`).
3. Subsolul (`footer`).

### 3.1. Header – Antetul paginii

Antetul conține titlul principal:

**Welcome to My Page**

De asemenea, include un meniu de navigare realizat cu elementele HTML `<nav>`, `<ul>`, `<li>` și `<a>`.

Meniul conține trei legături interne:
- Home – direcționează utilizatorul către secțiunea cu identificatorul `home`.
- About – direcționează utilizatorul către secțiunea cu identificatorul `about`.
- Contact – direcționează utilizatorul către secțiunea cu identificatorul `contact`.

Navigarea se realizează prin intermediul identificatorilor HTML (`id`), fără a necesita pagini web separate.

### 3.2. Secțiunea „Despre Mine”

Această secțiune are identificatorul `despre` și prezintă informații personale și academice despre autor.

Conținutul include:
- Statutul de student la Facultatea de Inginerie Electrică și Știința Calculatoarelor.
- Interesul pentru programare și tehnologie.
- Pasiunea pentru dezvoltarea software.
- Dorința de aprofundare a cunoștințelor în domeniul IT.
- Interesul pentru participarea la proiecte de dezvoltare web.

Secțiunea este formată dintr-un titlu și două paragrafe descriptive.

### 3.3. Secțiunea „Home”

Secțiunea Home este identificată prin atributul `id="home"`.

Aceasta reprezintă o introducere generală în proiect și conține un mesaj care descrie pagina drept un exemplu simplu de site web realizat cu HTML și CSS.

Este una dintre destinațiile disponibile în meniul de navigare.

### 3.4. Secțiunea „About”

Secțiunea About are identificatorul `about`.

Aceasta conține un titlu și un paragraf scurt:

"Learn more about what we do."

Rolul acestei secțiuni este de a oferi un spațiu suplimentar pentru prezentarea informațiilor despre activitatea autorului sau despre proiect.

În versiunea actuală, conținutul este unul introductiv și poate fi extins ulterior.

### 3.5. Secțiunea „Contact”

Secțiunea Contact este identificată prin `id="contact"`.

Aceasta conține un titlu și un mesaj introductiv:

"Get in touch with us!"

Secțiunea este destinată prezentării informațiilor de contact.

**Limitare actuală:** În codul furnizat nu există un formular de contact, o adresă de e-mail sau un sistem de trimitere a mesajelor. Secțiunea are momentan doar rol informativ.

### 3.6. Secțiunea „Galerie”

Galeria este identificată prin `id="galerie"` și reprezintă o secțiune dedicată afișării imaginilor.

Structura acesteia conține:
- Un titlu: Galerie.
- Un container `<div>` cu clasa CSS `galerie-grid`.
- Trei elemente `<img>`, fiecare având propria sursă și propriul atribut `alt`.

Imaginile sunt încărcate prin intermediul unor adrese URL externe.

Containerul `galerie-grid` permite organizarea imaginilor folosind proprietăți CSS dedicate aranjării elementelor.

Atributul `alt` oferă o descriere textuală alternativă pentru fiecare imagine, contribuind la accesibilitatea paginii.

**Comportamentul responsive al galeriei:**

Structura HTML permite aplicarea unui sistem de aranjare flexibil prin CSS. Containerul `galerie-grid` poate fi stilizat utilizând CSS Grid sau Flexbox pentru organizarea imaginilor.

Pentru o galerie responsive, pot fi utilizate:
- `display: grid` pentru organizarea imaginilor într-o grilă.
- `grid-template-columns` pentru controlul numărului de coloane.
- `gap` pentru stabilirea distanței dintre imagini.
- `@media` pentru adaptarea numărului de coloane la dimensiunea ecranului.
- `width: 100%` și `height: auto` pentru păstrarea proporțiilor imaginilor.

În codul HTML furnizat este definit doar containerul galeriei. Comportamentul responsive efectiv depinde de regulile existente în `styles.css` și nu poate fi confirmat fără examinarea acelui fișier.

### 3.7. Footer – Subsolul paginii

Subsolul paginii este definit prin elementul `<footer>`.

Acesta conține un mesaj privind drepturile de autor:

© 2025 My Simple Webpage. All rights reserved.

Footer-ul este destinat afișării informațiilor suplimentare despre pagina web.

---

## 4. Design și stilizare CSS

Aspectul vizual al paginii este controlat prin fișierul extern `styles.css`, conectat în secțiunea `<head>` a documentului HTML.

Legătura dintre cele două fișiere este realizată prin:

```html
<link rel="stylesheet" href="styles.css">
```

Utilizarea unui fișier CSS separat oferă mai multe avantaje:
- Separarea structurii HTML de prezentarea vizuală.
- Modificarea designului fără intervenții asupra structurii paginii.
- Reutilizarea regulilor de stilizare.
- Întreținerea mai ușoară a proiectului.

Stilizarea poate viza următoarele componente:
- Antetul și titlul principal.
- Meniul de navigare.
- Secțiunile de conținut.
- Paragrafele și titlurile.
- Galeria de imagini.
- Subsolul paginii.

Pentru îmbunătățirea experienței utilizatorului, designul poate include o paletă de culori unitară, spațiere echilibrată, fonturi lizibile și imagini adaptate dimensiunii containerului.

---

## 5. Structura fișierelor proiectului

Proiectul are o structură simplă, fiind alcătuit din două fișiere principale:

```text
My-Simple-Webpage/
│
├── index.html
├── styles.css
└── README.md
```

### Descrierea fișierelor

| Fișier | Descriere |
|---|---|
| `index.html` | Conține structura HTML și toate secțiunile paginii web. |
| `styles.css` | Conține regulile CSS responsabile de aspectul vizual. |
| `README.md` | Conține documentația proiectului și instrucțiunile de utilizare. |

Imaginile galeriei nu sunt stocate local în structura prezentată, ci sunt accesate prin intermediul unor URL-uri externe.

---

## 6. Instalare și rulare locală

Proiectul nu necesită instalarea unor framework-uri, biblioteci externe sau servere speciale pentru a putea fi vizualizat.

### Cerințe preliminare

Pentru utilizarea proiectului sunt necesare:
- Un sistem de operare Windows, Linux sau macOS.
- Un browser web modern (Google Chrome, Microsoft Edge, Mozilla Firefox etc.).
- Un editor de cod, precum Visual Studio Code (opțional).

### Pasul 1 – Obținerea proiectului

Descarcă proiectul sau clonează repository-ul Git, dacă acesta este disponibil:

```bash
git clone URL_REPOSITORY
```

Intră în directorul proiectului:

```bash
cd My-Simple-Webpage
```

### Pasul 2 – Verificarea fișierelor

Asigură-te că directorul proiectului conține:

```text
index.html
styles.css
README.md
```

Este important ca fișierul `styles.css` să se afle în același director cu `index.html`, deoarece acesta este calea specificată în documentul HTML.

### Pasul 3 – Deschiderea paginii web

Există două modalități simple de rulare.

**Metoda 1 – Deschiderea directă**

1. Accesează directorul proiectului.
2. Identifică fișierul `index.html`.
3. Deschide fișierul cu un browser web.
4. Pagina va fi afișată local.

**Metoda 2 – Utilizarea Visual Studio Code**

1. Deschide proiectul în Visual Studio Code.
2. Instalează extensia Live Server, dacă nu este deja instalată.
3. Deschide fișierul `index.html`.
4. Apasă pe opțiunea „Go Live”.
5. Pagina va fi deschisă în browser prin intermediul unui server local.

### Pasul 4 – Testarea paginii

După deschiderea proiectului, verifică:
- Afișarea titlului principal.
- Funcționarea legăturilor Home, About și Contact.
- Afișarea secțiunii Despre Mine.
- Afișarea secțiunii Galerie.
- Încărcarea celor trei imagini.
- Aplicarea stilurilor definite în `styles.css`.

---

## 7. Limitări cunoscute

Versiunea actuală a proiectului are câteva limitări:

1. Secțiunea Contact nu include un formular funcțional.
2. Secțiunea About conține doar un paragraf introductiv.
3. Galeria conține doar trei imagini.
4. Imaginile sunt încărcate de pe servere externe, astfel încât afișarea lor depinde de disponibilitatea acelor resurse și de conexiunea la internet.
5. Codul HTML nu include funcționalități JavaScript.
6. Nu există un sistem de administrare sau actualizare dinamică a conținutului.
7. Nu este implementat un sistem de navigare între pagini distincte.

Aceste limitări sunt specifice versiunii actuale și pot constitui puncte de plecare pentru dezvoltări ulterioare.

---

## 8. Posibile îmbunătățiri viitoare

Proiectul poate fi extins prin introducerea unor funcționalități și tehnologii suplimentare.

### 8.1. Îmbunătățirea designului
- Dezvoltarea unei identități vizuale unitare.
- Introducerea unor animații CSS discrete.
- Adăugarea efectelor de hover pentru elementele meniului.
- Îmbunătățirea aspectului secțiunilor.
- Optimizarea afișării pe dispozitive mobile.

### 8.2. Extinderea galeriei
- Adăugarea unor imagini suplimentare.
- Implementarea unui sistem responsive folosind CSS Grid.
- Introducerea unor efecte vizuale la trecerea cursorului peste imagini.
- Implementarea unui lightbox pentru vizualizarea imaginilor la dimensiuni mai mari.
- Optimizarea dimensiunilor imaginilor pentru încărcare rapidă.

### 8.3. Dezvoltarea secțiunii Contact
- Adăugarea unui formular de contact.
- Introducerea câmpurilor pentru nume, adresă de e-mail și mesaj.
- Validarea datelor introduse.
- Integrarea unui serviciu pentru transmiterea mesajelor.

### 8.4. Îmbunătățirea conținutului
- Dezvoltarea unei prezentări personale mai detaliate.
- Adăugarea unei secțiuni dedicate competențelor tehnice.
- Prezentarea proiectelor realizate.
- Adăugarea unui CV sau a unui link către acesta.
- Introducerea unor linkuri către platforme profesionale și repository-uri GitHub.

### 8.5. Introducerea unor tehnologii suplimentare
În funcție de complexitatea dorită, proiectul ar putea utiliza:
- **JavaScript** – pentru interactivitate și manipularea dinamică a elementelor.
- **Bootstrap** – pentru dezvoltarea rapidă a interfețelor responsive.
- **Git și GitHub** – pentru versionarea și gestionarea codului sursă.
- **Un framework Front-End** – precum React, pentru dezvoltarea unei aplicații web mai complexe.

---

## 9. Concluzie

My Simple Webpage reprezintă un proiect introductiv de dezvoltare web, realizat cu ajutorul HTML5 și CSS3.

Prin intermediul acestuia sunt exersate concepte fundamentale precum structura semantică HTML, organizarea conținutului în secțiuni, navigarea internă și utilizarea CSS pentru prezentarea vizuală.

Proiectul constituie o bază pentru dezvoltarea unui portofoliu personal și pentru aprofundarea competențelor în domeniul dezvoltării Front-End.

Dezvoltările viitoare pot transforma această pagină simplă într-un portofoliu profesional, care să prezinte competențele tehnice, proiectele realizate și evoluția profesională a autorului.

---

**Tehnologii:** HTML5 | CSS3

**Tip proiect:** Pagină web statică / Portofoliu personal introductiv

**Versiune:** 1.0

**An:** 2026