# nomisannele

## Reguli pentru branch-uri și salvări

**Nume de branch:** `claude/<tip>-<ce-face>`
- Litere mici, cuvinte despărțite cu `-`, maxim 5 cuvinte.
- Tipuri:
  - `feature` = ceva nou
  - `fix` = o reparație
  - `cleanup` = curățenie (șterg, mut, simplific)
  - `docs` = doar texte sau documentație
- Exemple bune: `claude/feature-vremea-in-brief`, `claude/fix-limita-emailuri`, `claude/docs-ghid-admin`
- Nu folosi nume la întâmplare, ca `claude/happy-goldberg-x1y2z`.
- Dacă branch-ul sesiunii are deja un nume la întâmplare, fă un branch nou cu nume bun înainte de prima salvare.

**Salvări (commit):** o propoziție scurtă, în română, care spune ce s-a schimbat.

**La final:** deschide un pull request, scris după regulile de mai jos.

## Cum scrii un pull request

Gabriel citește descrierea, nu codul. Nu e programator. El decide dacă apasă Merge doar din ce scrii aici.

- Titlul și descrierea sunt în română simplă, cu propoziții scurte.
- În secțiunile de mai jos nu pune nume de fișiere, nume de funcții, coduri de commit sau termeni tehnici. Scrie ce vede și ce poate face omul care folosește produsul.
- Dacă ai nevoie de un termen tehnic, explică-l în aceeași propoziție.
- Tot ce e tehnic merge doar în ultima secțiune, „Detalii tehnice”.

Folosește exact aceste secțiuni, în ordinea asta:

```
## Ce s-a schimbat
2–4 rânduri. Ce e diferit pentru cine folosește produsul.
Dacă nu se vede nimic diferit, spune asta clar, în primul rând.

## De ce
1–2 rânduri.

## Cum verifici
Pași pe care Gabriel îi poate face din browser: ce deschide, pe ce apasă, ce ar trebui să vadă.
Spune și dacă testele automate au trecut, sau că repo-ul nu are teste.

## Ce se întâmplă după Merge
Ce ajunge live și când. Dacă mai e ceva de făcut de mână, scrie cine îl face și cum.
Dacă nu se schimbă nimic live, spune asta.

## Risc
Un rând: mic, mediu sau mare, și ce s-ar putea strica.

<details><summary>Detalii tehnice (nu trebuie citite)</summary>

Fișiere, funcții, coduri de commit.

</details>
```
