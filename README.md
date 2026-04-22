# taller_pr

# FASE 3 — Pull Requests

> **Espera la indicació del professor/a. Farem servir el repositori `taller-pr`.**
>
> **Primer: clona el segon repositori en una carpeta separada.**

```bash
cd ..
git clone https://github.com/CE-Python/taller-pr.git
cd taller-pr
```

**Objectiu:** aprendre el flux complet de Pull Request — des de crear la branca fins a la revisió, l'aprovació i el merge a través de GitHub.

En aquest repositori, **la branca `main` està protegida**: ningú pot fer merge directament. Tot ha de passar per una PR aprovada.

### Pas 3.1 — Crear la branca i el contingut

```bash
git switch -c feature/recepta-el-teu-nom
```

Crea el fitxer `receptes/el-teu-nom.md` amb una recepta curta:

```markdown
# Recepta de el-teu-nom

## Ingredients
- ...

## Preparació
1. ...
2. ...
```

```bash
git add receptes/el-teu-nom.md
git commit -m "Afegida recepta de el-teu-nom"
git push origin feature/recepta-el-teu-nom
```

### Pas 3.2 — Obrir la Pull Request a GitHub

1. Ves a la pàgina del repositori `taller-pr` a GitHub.
2. Apareixerà un banner groc: **"Compare & pull request"** — clica'l.
3. Omple:
   - **Títol:** `Recepta de el-teu-nom`
   - **Descripció:** explica en 2–3 línies de què és la recepta i per què l'has triada.
4. A **Reviewers**, assigna el company/a que el professor/a t'indicarà.
5. Clica **"Create pull request"**.

### Pas 3.3 — Revisar la PR d'un company/a

1. Ves a la pestanya **Pull requests** del repositori.
2. Obre la PR que t'han assignat com a revisor/a.
3. Clica **"Files changed"** — veus exactament les línies afegides (en verd).
4. Clica el botó `+` al costat d'una línia per deixar un comentari (pot ser un suggeriment o una pregunta).
5. Clica **"Review changes"** → tria **"Request changes"** si cal modificar alguna cosa, o **"Approve"** si tot és correcte.

> **Espera que el professor/a indiqui quant de temps teniu per revisar.**

### Pas 3.4 — Respondre als comentaris (si n'hi ha)

Si el teu revisor/a ha demanat canvis:

1. Modifica el fitxer localment.
2. Fes un nou commit i `git push`.
3. La PR s'actualitza automàticament amb el nou commit.
4. Respon al comentari a GitHub marcant-lo com a resolt.

### Pas 3.5 — Fer el merge

Un cop la PR estigui aprovada:

1. Clica **"Merge pull request"** → **"Confirm merge"**.
2. (Opcional) Clica **"Delete branch"** per netejar.

Torna al terminal i comprova el resultat:

```bash
git switch main
git pull
ls receptes/
git lg
```

> **Moment "aha":** el codi ha entrat a `main` però a través d'un procés de revisió. L'historial de GitHub conserva tota la discussió: qui va aprovar, quins comentaris es van fer, quins commits van respondre els comentaris. Això és el que permet treballar en equip de forma ordenada.

## Resum de la progressió del taller

| Fase | Concepte practicat | El que has après |
|------|-------------------|-----------------|
| 1 | Clone, branch, switch, commit, push, pull | El cicle bàsic de Git en equip |
| 2 | Conflicte de merge + resolució | Per qué calen les normes de branques |
| 3 | Pull Request + revisió + merge protegit | Com s'integra codi en un projecte real |

## Comandes de referència ràpida

```bash
# Branques
git branch                        # llistar branques locals
git branch nom                    # crear branca (sense canviar-hi)
git switch nom                    # canviar a una branca
git switch -c nom                 # crear i canviar en un pas
git branch -d nom                 # eliminar branca local

# Cicle de treball
git status                        # veure l'estat actual
git add fitxer                    # preparar canvis
git commit -m "missatge"          # crear commit
git push origin nom-branca        # pujar branca al remot
git pull                          # baixar i integrar canvis del remot
git fetch --all                   # baixar totes les branques (sense integrar)

# Visualització
git lg                            # arbre de commits (àlies configurat)
git log --oneline                 # historial compacte
git branch -a                     # totes les branques (locals + remotes)
```

## Continua practicant — GitHub Skills

Un cop acabat el taller, la millor manera de seguir aprenent és **[GitHub Skills](https://learn.github.com/skills)**: la plataforma oficial de GitHub on els exercicis es fan directament dins del teu propi repositori, amb feedback automàtic en temps real.
