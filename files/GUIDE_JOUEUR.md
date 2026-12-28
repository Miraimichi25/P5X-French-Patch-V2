# 🎭 Guide complet : P5X (version TW) en français



Ce guide couvre **tout** : ce qu'il faut préparer et télécharger, comment tout installer et configurer,
comment lancer le jeu, et que faire ensuite (mises à jour, pannes, retour en arrière).

⏱️ **Compte 30 à 60 minutes**, hors téléchargement du jeu.
💾 **Prévois beaucoup de place disque** : chez un testeur, les ressources du jeu dépassent 75 Go.

> ⚠️ \*\*Mod non officiel\*\* sur un jeu en ligne : il peut présenter un \*\*risque pour ton compte\*\*. Tu joues à tes risques.
> Projet de fans, gratuit, sans affiliation avec les éditeurs (voir \[`LEGAL.md`](../LEGAL.md)).

**Dans ce guide, `<JEU>` désigne le dossier où le jeu est installé** : celui qui contient le dossier `client`.

\---

## 🧭 Comment ça marche (30 secondes)

```
 Le jeu ──► BepInEx + AutoTranslator ──► cherche d'abord dans le PACK (47 000 textes déjà traduits, instantané)
                                   └──► sinon demande à ton SERVEUR local ──► IA ──► traduction mémorisée
```

Tu installes donc **deux choses** : le **pack** (les textes déjà traduits) et le **serveur** (qui traduit le reste en direct,
une seule fois par texte).

\---

# 📋 PARTIE 0 — Avant de commencer

### ✅ Check-list de ce qu'il te faut

* ☐ Un PC **Windows 10 ou 11** (64 bits)
* ☐ Beaucoup d'espace disque libre
* ☐ Une connexion Internet
* ☐ Un compte **Google ou e-mail** pour créer ton compte de jeu
* ☐ Un moyen de paiement (carte, Apple Pay ou Google Pay) pour un **petit crédit API** (5 $ suffisent pour démarrer), *ou* un PC assez puissant pour un modèle local gratuit
* ☐ Un compte **Discord** (pour récupérer les fichiers du mod)

### 🔑 Les 3 comptes à créer

|Compte|Pour quoi|Où|
|-|-|-|
|🎮 Compte du jeu|Jouer|Créé depuis le launcher, à l'installation|
|💬 Compte Discord|Télécharger le mod|[discord.com](https://discord.com)|
|🤖 Compte API Claude|La « voix » du serveur de traduction|[platform.claude.com](https://platform.claude.com)|

\---

# 📥 PARTIE A — Tout ce qu'il faut télécharger

Télécharge tout **avant** de commencer, c'est plus simple. Range les fichiers dans un dossier `Téléchargements`.

|#|Quoi|Où|Taille / remarque|
|-|-|-|-|
|1|🎮 **Le jeu version TW** (installateur)|[p5x.com.tw/events/pcdl](https://www.p5x.com.tw/events/pcdl/) → bouton **rouge avec le logo Windows**|Très gros, plusieurs dizaines de Go|
|2|🧩 **Le zip AutoTranslator**|P5X Worldwide https://discord.gg/wVw7k9VN8d → *mod-download → **TW Mod Updates*** (prends **le plus récent**)|Petit|
|3|🐍 **Python 3.9 ou plus récent**|[python.org/downloads](https://www.python.org/downloads/)|**Coche « Add Python to PATH »** à l'installation|
|4|📦 **Notre release : 2 zips**|Onglet **Releases** de ce dépôt|`P5X-FR-pack-v….zip` (les traductions) et `P5X-FR-serveur-v….zip` (le serveur)|

> ⛔ \*\*Piège n°1 — le BepInEx.\*\* N'installe \*\*jamais\*\* un BepInEx nommé `…Unity.Mono…` trouvé ailleurs :
> ce jeu est en \*\*IL2CPP\*\* et ce chargeur ne marchera pas. Utilise uniquement celui du Discord du patch.

\---

# 🛠️ PARTIE B — Préparer ton PC



### B1. Installer Python

1. Lance l'installateur Python et **coche « Add Python to PATH »** (en bas de la première fenêtre).
2. Clique sur *Install Now*.
3. **Vérifie** : ouvre PowerShell (voir l'encadré ci-dessous) et tape `python --version`. Tu dois voir un numéro (3.9 ou plus).
Si Windows dit que `python` est inconnu, essaie `py --version`.

> 🪟 \*\*Ouvrir PowerShell dans un dossier\*\* : ouvre le dossier dans l'Explorateur, clique dans la \*\*barre d'adresse\*\*,
> tape `powershell`, appuie sur \*\*Entrée\*\*. Une fenêtre s'ouvre, déjà placée dans ce dossier.



### B2. Créer ta clé API Claude

1. Va sur [platform.claude.com](https://platform.claude.com) et crée un compte.
2. Achète un **petit crédit** (la page propose 5 $ « pour débuter »). Évite la recharge automatique pour garder un budget plafonné.
3. Crée une **clé API** (menu *Clés API*, option « Ailleurs » si la console te demande où ton code s'exécute).
4. **Copie la clé tout de suite** : elle ne s'affiche qu'une fois. Garde-la dans un endroit privé.

> 🔒 \*\*Ta clé est un mot de passe.\*\* Ne la montre à personne : ni capture d'écran, ni Discord, ni GitHub.
> Si elle fuit, supprime-la dans la console et crée-en une autre.



# 🎮 PARTIE C — Installer le jeu et le mod



### C1. Installer le jeu

1. Lance l'installateur téléchargé à l'étape A1 et installe le jeu dans un dossier **sans espaces ni dossiers protégés**
(évite `C:\\Program Files`). Exemple : `C:\\Documents\\Jeux\\P5X`.
2. Lance le jeu **par le launcher du patch (raccourci bureau)**, crée ton compte (Google ou e-mail) et laisse faire la **première grosse mise à jour**.
3. Attends que le jeu **se lance une fois**.
4. **Ferme le jeu et le launcher**, y compris dans la barre des tâches (flèche en bas à droite de l'écran).

> 💡 \*\*Joue toujours par `P5XGATLauncher.exe`\*\*, celui sur ton bureau, jamais par `P5X.exe` directement.



### C2. Installer le mod (AutoTranslator)

1. Ouvre `Ton dossier\\P5X\\client\\pc\\BepInEx\\config`. Tu y vois déjà `AutoTranslatorConfig.ini` si le mod a été installé par le launcher.
2. **Décompresse le zip AutoTranslator** (étape A3) et copie son contenu dans ce dossier en **remplaçant** le fichier existant.
3. 

### C3. Vérifier que le chargeur est le bon

Ouvre `Ton dossier\\P5X\\client\\pc\\doorstop\_config.ini` (Bloc-notes). Cherche la ligne `target\_assembly` :

* ✅ `BepInEx\\core\\BepInEx.Unity.IL2CPP.dll` → **c'est bon**.

Vérifie aussi que le dossier `Ton dossier\\P5X\\client\\pc\\dotnet` existe : il est indispensable au chargeur.



# 🇫🇷 PARTIE D — Installer la traduction



### D1. Décompresser le pack dans le dossier du jeu

1. Ouvre `P5X-FR-pack-v….zip` (étape A5).
2. **Décompresse-le directement dans `Ton dossier\\P5X\\`**, le dossier qui contient `client` et `P5XGATLauncher.exe`
(clic droit → *Extraire tout…*, et choisis `<JEU>` comme destination). Accepte de **fusionner les dossiers** et de **remplacer** les fichiers.

Les fichiers arrivent tout seuls au bon endroit, sans rien créer ni copier à la main :

```
<JEU>\\client\\pc\\BepInEx\\Translation\\fr\\Text\\      ← 19 fichiers (Dialogue.txt, Weapons.txt…)
```

> 🚫 Ne touche pas au dossier `Translation\\en` : c'est la base du patch US, et ne le renomme pas.



### D2. Régler la configuration automatiquement

Ouvre PowerShell **dans le dossier `server`** (voir l'encadré en B1) et tape, en remplaçant le chemin :

```
python configurer\_config.py "<JEU>\\client\\pc\\BepInEx\\config\\AutoTranslatorConfig.ini"
```

Le script **sauvegarde** ton fichier (`.bak-…`), puis règle seul : la langue `fr`, l'endpoint, les chemins, l'adresse du serveur
et le réglage compatible avec ce jeu. Tu n'as rien à éditer à la main.

\---

# 🖥️ PARTIE E — Installer le serveur



### E1. Décompresser le serveur

Décompresse `P5X-FR-serveur-v….zip` **où tu veux** (par exemple dans `Documents\\P5X-serveur`). Tu obtiens un dossier `server` :

```
server\\
├─ p5x\_server.py            le serveur
├─ lancer\_serveur.bat       le lanceur en double-clic
├─ configurer\_config.py     (déjà utilisé en D2)
├─ glossary.txt             les termes validés (Palais, Voleurs Fantômes…)
└─ cle\_api.exemple.txt      modèle pour ta clé
```

### E2. Mettre ta clé API

1. Copie `cle\_api.exemple.txt` en **`cle\_api.txt`** (dans le même dossier).
2. Ouvre-le et remplace tout le texte par **ta clé, seule sur une ligne** (sans guillemets, sans espace).
3. Enregistre.

\---

# 🚀 PARTIE F — Premier lancement et vérifications



### F1. Lancer, dans cet ordre

1. **Double-clique sur `lancer\_serveur.bat`.** Une fenêtre s'ouvre. Laisse-la **ouverte** pendant que tu joues.
2. Ouvre **`P5XGATLauncher.exe`** et lance le jeu. Le launcher met du temps à apparaître : agrandis-le depuis la barre des tâches.
3. **Patience** : le premier démarrage est long (le mod charge \~50 000 traductions, tu auras une fenêtre avec un chargement qui s'ouvre). 



### F2. Vérifier que ça marche ✔️

* 🇫🇷 Ouvre un menu, une compétence, un dialogue : les textes du pack sont **en français tout de suite**.
* ⚡ Pour les textes non couverts, des lignes `\[200] … -> …` défilent dans la fenêtre du serveur, puis le texte passe en français.
* 📁 Le fichier `cache.jsonl` grossit dans le dossier du serveur : ce sont **tes** traductions, réutilisées gratuitement.



# 🔁 PARTIE G — Au quotidien et après une mise à jour

### 🎯 Ton rituel avant de jouer

1. `lancer\_serveur.bat` ✔️
2. `P5XGATLauncher.exe` → jeu ✔️
3. Quand tu as fini : ferme la fenêtre du serveur ✔️



### 💰 Et le coût ?

Le pack couvre déjà l'essentiel : le serveur ne traduit que les nouveautés, donc le coût par session reste **très faible, tu as de la marge avant de dépasser les 5$ de base**.
Vérifie ta consommation réelle dans la console de l'API (web). Si le crédit s'épuise, le serveur s'arrête, avec un message clair et le jeu retombe sur Google Traduction. Il faudra donc recharger.

\---

# 🆘 PARTIE H — Dépannage

**Tout est resté en chinois**

Ouvre le journal (commande F3). S'il n'a pas changé de date après avoir joué, le chargeur ne démarre pas :
vérifie C3 (`target\_assembly` doit viser `IL2CPP`) et que tu lances bien le jeu par `P5XGATLauncher.exe`.



**Le serveur dit « Le port 8080 est déjà utilisé »**

Un autre serveur tourne déjà. Ferme toutes les fenêtres du serveur et n'en relance qu'**une**.



**Le serveur s'arrête : « crédit épuisé ou clé invalide »**

Recharge du crédit, ou vérifie `cle\_api.txt` (une seule ligne, sans espace ni guillemets), puis relance.



**Il n'y a pas de dossier fr dans BepInEx\\Translation**

Les chemins du `.ini` ont perdu leurs `\\`. Relance `configurer\_config.py` (D2).



**Erreur « EnableIMGUI is not supported in IL2CPP »**

Relance `configurer\_config.py` : il règle `EnableIMGUI=False`.



**Python « n'est pas reconnu »**

Réinstalle Python en cochant **Add Python to PATH**, ou utilise `py` à la place de `python`.



**Certains textes restent en chinois**

Ils sont traduits au premier affichage si le serveur tourne. Regarde sa fenêtre : `\[500]` ou `!` signalent une erreur (clé, crédit, réseau).



\---

# 🗂️ Récapitulatif : à quoi ressemble ton dossier à la fin

```
<JEU>\\
├─ P5XGATLauncher.exe
└─ client\\pc\\
   ├─ winhttp.dll  doorstop\_config.ini  dotnet\\
   └─ BepInEx\\
      ├─ config\\AutoTranslatorConfig.ini      réglé par le script
      └─ Translation\\
         ├─ en\\                               ne pas toucher
         └─ fr\\Text\\                          nos 19 fichiers (+ \_AutoGeneratedTranslations.txt, créé tout seul)

Documents\\P5X-serveur\\
├─ p5x\_server.py   lancer\_serveur.bat   configurer\_config.py   glossary.txt
├─ cle\_api.txt                          ta clé (à ne jamais partager)
└─ cache.jsonl                          tes traductions (créé tout seul)
```



*Merci, Voleur·se ! 🃏 — Projet de fans, gratuit et non commercial. Voir* [*`LEGAL.md`*](../LEGAL.md)*.*



*MiraiMichi, tweaker/moddeur débutant.*

