# Dispozitive electronice: materiale interactive

Aplicații interactive care însoțesc cursul universitar „Dispozitive electronice” de Gabriel Bonteanu (Editura Performantica, Iași, 2026). În carte, ele sunt semnalate prin casetele „Material interactiv”, cu coduri QR.

Site: <https://gabrielbonteanu.github.io/de/>

| Prelegerea | Material | Adresă |
|---|---|---|
| 2 | TEC-MOS: laborator virtual | <https://gabrielbonteanu.github.io/de/p02-laborator-virtual/> |
| 2 și 13 | TEC-MOS cu canal n indus: canalul și punctul de funcționare | <https://gabrielbonteanu.github.io/de/p02-canal-psf/> |
| 2 și 3 | Amplificatorul elementar cu TEC-MOS: semnal pe caracteristica de transfer | <https://gabrielbonteanu.github.io/de/p02-amplificator-semnal/> |
| 4 și 11 | Dioda semiconductoare: joncțiunea p-n polarizată | <https://gabrielbonteanu.github.io/de/p04-jonctiunea-pn/> |
| 5 | Redresorul cu filtru capacitiv | <https://gabrielbonteanu.github.io/de/p05-redresor-filtru-capacitiv/> |
| 6 și 12 | Tranzistorul bipolar npn: funcționarea fizică | <https://gabrielbonteanu.github.io/de/p06-tbj-fizic/> |

## Organizare

- Fiecare aplicație este o singură pagină HTML, `index.html`, în folderul ei. Nu are alte fișiere și nu trimite date nicăieri; fontul IBM Plex Sans se încarcă de la Google Fonts.
- `index.html` din rădăcină este pagina principală, cu lista aplicațiilor.
- `404.html` este pagina afișată pentru o adresă greșită.
- `.nojekyll` cere ca GitHub Pages să publice fișierele așa cum sunt.

## Adresele sunt tipărite în carte

Adresele din tabel apar în carte, ca text și sub formă de coduri QR. De aceea, numele contului, numele depozitului (`de`) și numele folderelor nu trebuie schimbate: după o redenumire, GitHub Pages nu redirecționează vechile adrese.

O aplicație nouă se adaugă într-un folder nou, cu numele `pNN-nume-scurt` (NN este numărul prelegerii), care conține un fișier `index.html`, apoi se trece în lista din pagina principală și în tabelul de mai sus. Conținutul unei aplicații existente poate fi actualizat oricând, cât timp folderul își păstrează numele.
