---
marp: true
theme: gaia
paginate: true
footer: "UE4 — Travail collaboratif Git — CFPT — 02.12.2026"
---

<!-- _class: lead -->

# Travail collaboratif Git en binôme

## Projet : Région de Genève

Josué Voeffray (propriétaire) · Kerian Avanchet (contributeur)

02.12.2026

---

## Plan

1. Introduction
2. Démonstration du site
3. Vue GitHub
4. Processus Git
5. Difficultés et solutions
6. Conclusion

---

## 1. Introduction — le binôme

| Membre | GitHub | Rôle sur ce projet |
|---|---|---|
| Josué Voeffray | 7jok | Propriétaire du dépôt |
| Kerian Avanchet | kerianAvanchet | Contributeur |

- Lieu touristique : Genève, au bord du lac Léman
- Ville connue pour la diplomatie, la finance et le Jet d'eau


---

![bg right:40%](Img/Index/Jet-deau.jpg)

## 2. Démonstration — le site en ligne

https://7jok.github.io/region-geneve/

Pages créées par le propriétaire (Josué) :

- Accueil (index.html)
- Monuments (Monument.html)
- Mythes (Mythe.html)
- Climat (Climat.html)


---

## Nouvelle page 1 : Comment venir (Voyage Kosovo)

![w:700](Img/image-de-présentation/page-comment-venir.jpeg)

Avion 2 h 10 · Voiture 16 h 40 · Bus 20 à 29 h · Train 29 h

---

## Nouvelle page 2 : Hébergements

![w:700](Img/image-de-présentation/page-heberge,ments.jpeg)

Swiss Diamond Hotel (5 étoiles, dès ~143 €) · Emerald Hotel (5 étoiles, dès ~135 €)


---

## 3. Vue GitHub — les auteurs

Onglet Commits du dépôt region-geneve

| Auteur | Commits | Travail |
|---|---|---|
| 7jok + Josué Voeffray (propriétaire) | 19 | Création du site + validations |
| kerian (contributeur) | 27 | Pages comment venir et hébergements |



---

## 3. Vue GitHub — 3 commits significatifs

1. 7d1d13d — kerian : ajout de 2 pages html et ajout de 2 bouton dans index.html
2. 44e1f8b — kerian : correction de la page comment venir.html
3. bd01574 — 7jok : APPROUVE ajout de 2 pages html et ajout de 2 bouton dans index.html

→ Chaque ajout du contributeur est suivi d'un commit « APPROUVE » du propriétaire.

---

## 4. Processus Git — cloner

1. Josué invite Kerian : Settings → Collaborators → Add people
2. Kerian accepte l'invitation (e-mail GitHub)
3. Kerian récupère le projet :

```bash
git clone https://github.com/7jok/region-geneve.git
```

---

## 4. Processus Git — synchroniser et valider

Contributeur (Kerian)

```bash
git pull
git add .
git commit -m "ajout de 2 pages html et ajout de 2 bouton dans index.html"
git push
```

Propriétaire (Josué)
- git pull → vérifie les pages dans le navigateur
- commit « APPROUVE … » → git push

---

## 5. Difficulté 1 : git pull refusé

![w:900](Img/image-de-présentation/probleme-git-pull.png)

- Cause : un fichier PROGRESSION.md local, non suivi par Git, portait le même nom qu'un fichier du dépôt
- Solution : renommer le fichier local (PROGRESSION copy.md), puis relancer git pull

---

## 5. Difficulté 2 : respecter le CSS existant

- Problème : les 4 images de comment-venir.html n'avaient pas le style des autres pages
- Solution : ajouter la classe CSS déjà définie dans style.css (commit 44e1f8b)

```html
<img class="img" src="../Img/comment-aller/De Genève à Pristina en vol direct.png" alt="avion">
```

---

## 5. Difficulté 3 : git push et site en ligne

- git push refusé : « Password authentication is not supported »
  → GitHub n'accepte plus le mot de passe : connexion par le navigateur (ou token)
- Site en ligne pas à jour après le push
  → le navigateur affichait l'ancienne version en cache : Ctrl + F5

<!-- Dire : "Le code était bon sur GitHub, c'était seulement mon navigateur qui gardait l'ancienne page en mémoire." -->

---

## 6. Conclusion

Ce que nous avons appris
- Jouer les deux rôles : propriétaire et contributeur
- Toujours faire git pull avant de commencer

Avantages du travail collaboratif avec Git
- Chacun travaille sur le même projet sans s'envoyer de fichiers
- L'historique montre qui a fait quoi, et quand
- On peut revenir à une version précédente en cas d'erreur

---

<!-- _class: lead -->

# Merci !

Questions ?

https://github.com/7jok/region-geneve