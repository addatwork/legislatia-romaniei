# Legislația României, versionată

Legislația României în Markdown, un fișier per articol. Fiecare modificare a unei legi este un
commit datat cu ziua intrării în vigoare, deci `git log` și `git diff` arată istoricul legii.

Textele de aici sunt documente de lucru. Autentic este doar textul din Monitorul Oficial.

- `acte/<act>/art-<n>.md`: articolele, în forma în vigoare
- `acte/<act>/act.json`: data intrării în vigoare, actul modificator, sursa și cuprinsul

## Constituția

| Formă | În vigoare din | Publicare |
|---|---|---|
| inițială, 152 de articole | 8 decembrie 1991 (referendum) | M.Of. 233/21.11.1991 |
| revizuită prin Legea 429/2003, 156 de articole | 29 octombrie 2003 | M.Of. 758/29.10.2003, republicată în M.Of. 767/31.10.2003 |

Textele vin de pe [Portalul Legislativ](https://legislatie.just.ro). Greșelile de transcriere ale
portalului au fost corectate după Monitorul Oficial 767/2003 și după cdep.ro (pentru 1991).
Forma din 1991 păstrează ortografia de atunci (`sînt`, `pînă`).

Articolele au fost renumerotate la republicarea din 2003: `art-41.md` din 1991 nu este același
articol cu `art-41.md` din 2003.

## Licență

Textele oficiale ale legilor nu sunt protejate de drepturi de autor (Legea nr. 8/1996, art. 9).
Structura, metadatele și istoricul din acest repo sunt sub licența [CC BY 4.0](LICENSE).
