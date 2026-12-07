# Jeu IDE — Serious game infirmier (prototype)

Mini-jeu de gestion de service infirmier (médecine interne), vu du dessus, DA Game Boy gris-vert.
Créé par @un_homme_en_blanc (UHEB). Prototype en développement.

**Jouer en ligne :** https://silver-lokum-708d0b.netlify.app/

Le jeu est **un seul fichier autonome** : `index.html` (code + styles + graphismes inclus).
Aucun serveur ni installation : il suffit de l'ouvrir dans un navigateur.
Seule dépendance externe : les polices, chargées depuis Google Fonts (des polices de remplacement s'affichent hors ligne).

---

## 1. Tester en local
Double-clique sur `index.html`, ou glisse-le dans un navigateur (Chrome/Edge/Firefox).
Contrôles : flèches ou ZQSD (déplacement), E (interagir), flèches + Entrée/Espace (choisir/valider), Échap (fermer).

---

## 2. Versionner avec Git

> Remarque : ce dossier est dans OneDrive. Git fonctionne, mais OneDrive qui synchronise le dossier `.git`
> peut provoquer des lenteurs/conflits. Pour un vrai confort, tu peux cloner le dépôt ailleurs
> (un dossier hors OneDrive) une fois qu'il est sur GitHub. Sinon, on reste ici, c'est OK.

Dans un terminal (PowerShell), depuis ce dossier :

```powershell
cd "chemin/vers/le/dossier"
git init
git add index.html README.md
git commit -m "Initial commit - prototype jeu infirmier"
```

Créer le dépôt GitHub et pousser (nécessite le CLI `gh` connecté : `gh auth login`) :

```powershell
gh repo create jeu-ide --public --source=. --remote=origin --push
```

(ou, sans `gh`, crée un dépôt vide sur github.com puis :)
```powershell
git remote add origin https://github.com/<ton-compte>/jeu-ide.git
git branch -M main
git push -u origin main
```

Pour publier une mise à jour par la suite :
```powershell
git add -A
git commit -m "Description de la modif"
git push
```

---

## 3. Mettre en ligne

### Option A — Netlify (recommandé)

**Le plus simple (sans ligne de commande)** : va sur https://app.netlify.com/drop et glisse `index.html`.
Tu obtiens aussitôt une URL publique `xxxx.netlify.app`.

**En ligne de commande (déploiement reproductible)** :
```powershell
npm install -g netlify-cli
netlify login
netlify deploy --dir "." --prod
```
La première fois, Netlify propose de créer/lier un site : laisse le dossier de publication sur `.` (ce dossier).

**Déploiement automatique à chaque `git push`** : sur app.netlify.com → "Add new site" → "Import from Git" → choisis le dépôt GitHub `jeu-ide`. Build command : vide. Publish directory : `.`.
À partir de là, chaque `git push` redéploie tout seul.

### Option B — GitHub Pages (alternative gratuite)
Après avoir poussé sur GitHub : repo → Settings → Pages → Source : branche `main`, dossier `/root` → Save.
L'URL sera `https://<ton-compte>.github.io/jeu-ide/`.

---

## 4. Nom de domaine
Sur Netlify : Site settings → Domain management → tu peux renommer le site ou brancher un sous-domaine
à toi (ex. `jeu.exemple.fr`) en ajoutant un enregistrement CNAME chez ton registrar.

---

## 5. À anticiper (pas nécessaire pour diffuser)
- **Mobile** : le jeu est pour l'instant clavier/ordinateur uniquement. Pour le grand public sur téléphone,
  il faudra ajouter des contrôles tactiles.
- **Scores / comptes / stats** : rien n'est enregistré côté serveur. Pour un suivi des étudiants ou un
  classement, il faudra un backend (ex. Supabase).
