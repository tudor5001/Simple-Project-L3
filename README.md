# My Simple Webpage

O pagină web statică modernă, construită cu **HTML5** semantic și **CSS3** (utilizând **CSS Grid** și **Flexbox**), organizată pe un layout responsive cu două coloane.

---

## 📁 Structura Proiectului

```text
.
├── index.html      # Structura principală a paginii (Header, Main pe 2 coloane, Footer)
├── styles.css      # Stilurile vizuale, layout-ul CSS Grid și regulile responsive
└── README.md       # Documentația proiectului
```

> **Notă:** Dacă ai redenumit fișierele în `index_2.html` și `styles_2.css`, asigură-te că actualizezi eticheta `<link rel="stylesheet" href="styles_2.css">` din secțiunea `<head>` a fișierului HTML.

---

## ✨ Caracteristici Principale

* **Layout pe două coloane (`CSS Grid`):**
  * **Coloana stângă (`.content-left`):** Grupează secțiunile informative principale (`#home`, `#about`, `#contact`) aliniate vertical prin Flexbox.
  * **Coloana dreaptă (`#galerie`):** Prezintă o galerie foto organizată într-o grilă `2x2`, cu raport de aspect fix (`4:3`), încărcare optimizată (`loading="lazy"`) și efect discret de zoom la hover.
* **Navigație internă:** Meniu de navigare în `<header>` cu legături directe către fiecare secțiune a paginii.
* **Design Coerent & Responsive:**
  * Paletă cromatică unitară bazată pe tonuri de gri-albăstrui închis (`#35424a`), fundal deschis (`#f4f4f4`) și accent portocaliu (`#e8491d`).
  * Pe ecrane cu lățimea sub `768px` (tablete și telefoane), cele două coloane se reorganizează automat într-o singură coloană verticală.
* **Stiluri extinse pregătite în CSS:** Foaia de stil include deja clase dedicate pentru componente meteo viitoare (`.weather-container`, `.forecast-grid`, `.hourly-grid`).

---

## 🚀 Cum se rulează proiectul

Proiectul nu necesită dependințe externe sau un server de build pentru a fi vizualizat:

1. Descarcă sau clonează fișierele în același director.
2. Deschide fișierul `index.html` (sau `index_2.html`) direct în orice browser web modern (Chrome, Firefox, Edge, Safari).
3. *(Opțional)* Pentru dezvoltare, poți folosi extensia **Live Server** din Visual Studio Code pentru reîncărcare automată la salvarea modificărilor.

---

## 🛠️ Personalizare

* **Schimbarea imaginilor din galerie:** Înlocuiește atributele `src` ale etichetelor `<img>` din `<section id="galerie">` cu propriile tale imagini locale sau URL-uri.
* **Ajustarea proporțiilor coloanelor:** În `styles.css`, poți modifica proprietatea `grid-template-columns: 1fr 1fr;` din selectorul `main` (de exemplu, `2fr 1fr` pentru a face coloana din stânga de două ori mai lată decât galeria).