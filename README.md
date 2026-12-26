# Dispozitive electronice: materiale interactive

Aplicații interactive care însoțesc cursul universitar „Dispozitive electronice” și volumul „Dispozitive electronice. Aplicații și probleme” de Gabriel Bonteanu (Editura Performantica, Iași, 2026). În cărți, ele sunt semnalate prin casetele „Material interactiv”, cu coduri QR.

Site: <https://gabrielbonteanu.github.io/de/>

| Prelegerea | Material | Adresă |
|---|---|---|
| 2 și 8 | TEC-MOS: laborator virtual | <https://gabrielbonteanu.github.io/de/p02-laborator-virtual/> |
| 2 și 13 | TEC-MOS cu canal n indus: canalul și punctul de funcționare | <https://gabrielbonteanu.github.io/de/p02-canal-psf/> |
| 2 și 3 | Amplificatorul elementar cu TEC-MOS: semnal pe caracteristica de transfer | <https://gabrielbonteanu.github.io/de/p02-amplificator-semnal/> |
| 3 | Amplificatorul ca diport: generatorul și sarcina | <https://gabrielbonteanu.github.io/de/p03-amplificator-diport/> |
| 4 și 11 | Dioda semiconductoare: joncțiunea p-n polarizată | <https://gabrielbonteanu.github.io/de/p04-jonctiunea-pn/> |
| 4 | Circuite cu diode: limitatorul și atenuatorul | <https://gabrielbonteanu.github.io/de/p04-limitator-atenuator/> |
| 5 | Redresorul cu filtru capacitiv | <https://gabrielbonteanu.github.io/de/p05-redresor-filtru-capacitiv/> |
| 6 și 12 | Tranzistorul bipolar npn: funcționarea fizică | <https://gabrielbonteanu.github.io/de/p06-tbj-fizic/> |
| 6 | Tranzistorul bipolar npn: regiunile de funcționare | <https://gabrielbonteanu.github.io/de/p06-tbj-regiuni/> |
| 7 | TBJ la semnal mic: modelul π-hibrid | <https://gabrielbonteanu.github.io/de/p07-tbj-semnal-mic/> |
| 8 | TEC-J cu canal n: canalul și caracteristicile | <https://gabrielbonteanu.github.io/de/p08-tec-j/> |
| 9 | Polarizarea TBJ: gama dinamică și stabilitatea PSF | <https://gabrielbonteanu.github.io/de/p09-polarizare-tbj/> |
| 10 | Etajele elementare de amplificare cu TBJ | <https://gabrielbonteanu.github.io/de/p10-etaje-elementare/> |
| 11 | Transportul purtătorilor: câmp electric și difuzie | <https://gabrielbonteanu.github.io/de/p11-transport-purtatori/> |
| 14 | Fotodioda și celula solară | <https://gabrielbonteanu.github.io/de/p14-fotodioda-celula-solara/> |
| 14 | Senzorul de culoare: de la lumină la codul RGB | <https://gabrielbonteanu.github.io/de/p14-senzor-rgb/> |
| Seminar | Simulator de circuite pentru seminar | <https://gabrielbonteanu.github.io/de/seminar-simulator/> |
| Laborator | Simulator de laborator: placa de prototipare și Analog Discovery 2 | <https://gabrielbonteanu.github.io/de/laborator-simulator/> |

## Organizare

- Fiecare aplicație este o singură pagină HTML, `index.html`, în folderul ei. Nu are alte fișiere și nu trimite date nicăieri; fontul IBM Plex Sans se încarcă de la Google Fonts.
- `index.html` din rădăcină este pagina principală, cu lista aplicațiilor.
- `404.html` este pagina afișată pentru o adresă greșită.
- `.nojekyll` cere ca GitHub Pages să publice fișierele așa cum sunt.

## Adresele sunt tipărite în carte

Adresele din tabel apar în carte, ca text și sub formă de coduri QR. De aceea, numele contului, numele depozitului (`de`) și numele folderelor nu trebuie schimbate: după o redenumire, GitHub Pages nu redirecționează vechile adrese.

O aplicație nouă se adaugă într-un folder nou, cu numele `pNN-nume-scurt` (NN este numărul prelegerii), care conține un fișier `index.html`, apoi se trece în lista din pagina principală și în tabelul de mai sus. Simulatorul seminarului, prezentat în Anexa B a volumului de aplicații și probleme, nu ține de o prelegere anume și are folderul `seminar-simulator`. Simulatorul de laborator, prezentat în anexa îndrumarului de laborator, are folderul `laborator-simulator`; adresa lui urmată de `#L2` … `#L12` deschide direct montajul lucrării respective, iar aceste adrese sunt tipărite în carte sub formă de coduri QR. Conținutul unei aplicații existente poate fi actualizat oricând, cât timp folderul își păstrează numele.
