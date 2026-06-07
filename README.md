# Lab 13 : Objection - Runtime Mobile Exploration & Root Bypass

Ce dépôt contient le guide de TP, l'arborescence de rendu et les templates nécessaires pour réaliser le **Lab 13 - Instrumentation Android avec Objection**.

---

## 🎯 Objectifs Pédagogiques

* **Installer** et configurer la console interactive **Objection** (basée sur Frida).
* **Déployer** et connecter l'environnement à l'appareil via `frida-server`.
* **Automatiser** le contournement de la détection de root Java avec la commande native `android root disable`.
* **Analyser** le comportement en direct des hooks Objection (Build.TAGS, File.exists, Runtime.exec).
* **Contourner** les vérifications natives complexes à l'aide de surcharges de méthodes Java (watch/set return) ou de scripts d'injection Frida natifs.

---

## 📂 Structure du Workspace

```text
lab13-objection/
├── scripts/
│   └── bypass_native.js   # Script Frida local pour bypass natif (Step 7 Option B)
├── livrables/
│   ├── preuve_installation.md     # Versions, installation d'Objection, adb status
│   ├── preuve_deploiement.md       # Commande frida-server et prompt Objection
│   ├── preuve_bypass_objection.md  # Logs Objection de bypass et captures d'écran
│   └── preuve_natif_bonus.md       # Logs frida-trace et hooks natifs d'adaptation
├── .gitignore
└── README.md              # Ce guide
```

---

## 🚀 Étape par Étape : Guide Objection

### Étape 1 : Installer Objection
Objection est un package Python. Vous pouvez l'installer de deux manières :
1. **Méthode recommandée (pipx pour isoler l'environnement)** :
   ```bash
   pip install --user pipx
   pipx ensurepath
   pipx install objection
   ```
2. **Méthode classique (pip global)** :
   ```bash
   pip install --upgrade objection
   ```
3. Vérifiez la bonne installation : `objection --version` et `objection --help`.

### Étape 2 : Lancement du serveur Frida sur l'appareil
Poussez et démarrez le binaire `frida-server` (adapté à l'architecture de votre CPU) dans `/data/local/tmp/` et lancez-le en tâche de fond comme décrit dans les labs précédents.

### Étape 3 : Lancer Objection sur l'application cible
Pour injecter les hooks directement dès le démarrage de la cible :
```bash
objection -g com.example.rootcheck explore --startup-command "android root disable"
```
Ou si l'application est déjà lancée en tâche de fond, attachez-vous à la session et lancez la commande interactivement dans la console d'Objection :
```text
$ objection -g com.example.rootcheck explore
com.example.rootcheck on (…):/ # android root disable
```

---

## 🛡️ Gestion des Vérifications Natives (C/C++)

Objection se concentre sur les hooks Java. Si l'application utilise du code C/C++ (JNI) pour vérifier les partitions ou chercher le binaire `su`, vous avez trois options :

* **Option A (Watch Java Gateway)** : Recherchez le composant Java faisant le pont avec le natif et surchargez sa valeur de retour :
  ```text
  com.example.rootcheck on (…):/ # android hooking watch class com.example.RootCheck
  com.example.rootcheck on (…):/ # android hooking set return_value com.example.RootCheck isRooted false
  ```
* **Option B (Script natif externe)** : Utilisez notre script local [`scripts/bypass_native.js`](./scripts/bypass_native.js) dans une console Frida parallèle :
  ```bash
  frida -U -n "NomDuProcessus" -l scripts/bypass_native.js
  ```
* **Option C (Tracer les appels)** : Utilisez `frida-trace` pour identifier les points d'entrée natifs :
  ```bash
  frida-trace -U -i open -i access -i stat -i openat com.example.rootcheck
  ```

---

## 🛠️ Dépannage (Troubleshooting)

### "objection: command not found"
* **Windows** : Assurez-vous que le dossier de scripts Python (ex: `%USERPROFILE%\AppData\Roaming\Python\Python311\Scripts` ou le chemin de pipx) est inclus dans les variables d'environnement `PATH` de votre système.

### L'application détecte Objection ou se ferme instantanément
* Attachez-vous au processus après son démarrage (`attach` manuel) plutôt que de le démarrer au démarrage (`spawn` / `-g`).
* Évitez de lancer de multiples commandes de débogage gourmandes au démarrage (`--startup-command`).

---

## 🏆 Rendu des Livrables

Complétez les fichiers du dossier `/livrables/` pour valider votre TP :
1. **[`livrables/preuve_installation.md`](./livrables/preuve_installation.md)** (20 pts)
2. **[`livrables/preuve_deploiement.md`](./livrables/preuve_deploiement.md)** (20 pts)
3. **[`livrables/preuve_bypass_objection.md`](./livrables/preuve_bypass_objection.md)** (40 pts)
4. **[`livrables/preuve_natif_bonus.md`](./livrables/preuve_natif_bonus.md)** (20 pts)
