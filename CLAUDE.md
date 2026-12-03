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

**La final:** deschide un pull request cu un titlu clar și scrie în descriere, pe scurt, ce s-a schimbat și cum se poate verifica.
