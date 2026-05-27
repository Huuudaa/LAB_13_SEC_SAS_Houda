# LAB 13 — Bypass de la Detection de Root Android avec Objection

**Module :** Securite Mobile — Analyse Dynamique  
**Niveau :** Intermediaire  
**Duree estimee :** 2 a 3 heures  
**Package cible utilise dans ce lab :** `com.example.rootcheck`

---

## Table des matieres

1. [Prerequis](#prerequis)
2. [Etape 1 — Installer Objection](#etape-1--installer-objection)
3. [Etape 2 — Preparer l'appareil et demarrer frida-server](#etape-2--preparer-lappareil-et-demarrer-frida-server)
4. [Etape 3 — Demarrer Objection sur l'app cible](#etape-3--demarrer-objection-sur-lapp-cible)
5. [Etape 4 — Comprendre android root disable](#etape-4--comprendre-android-root-disable)
6. [Etape 5 — Valider le bypass](#etape-5--valider-le-bypass)
7. [Etape 6 — Automatiser l'injection au demarrage](#etape-6--automatiser-linjection-au-demarrage)
8. [Etape 7 — Checks natifs C/C++](#etape-7--checks-natifs-cc)
9. [Depannage](#depannage)
10. [Livrables a rendre](#livrables-a-rendre)
11. [References](#references)

---

## Prerequis

Avant de commencer, verifiez que les elements suivants sont en place :

| Prerequis | Description |
|---|---|
| Systeme | PC Windows, macOS ou Linux avec droits administrateur / sudo |
| Python | Version 3.8 ou superieure avec pip |
| ADB | Android Platform Tools installes et dans le PATH |
| Appareil Android | Version 8.0 minimum, Options developpeur activees, Debogage USB active |
| Frida | Frida cote PC et frida-server cote Android avec des versions strictement identiques |
| APK cible | Application effectuant une detection de root (RootBeer Sample, DevAdvance RootChecker, ou toute app interne) |

### Verifications rapides avant de commencer

```bash
python --version
pip --version
adb devices
frida --version
```

Chaque commande doit retourner une sortie valide sans erreur. Si `adb devices` n'affiche pas votre appareil en statut `device`, resolvez le probleme de connexion USB avant de continuer.

---

## Etape 1 — Installer Objection

Objection est un outil en ligne de commande ecrit en Python qui s'appuie sur Frida pour instrumenter dynamiquement des applications mobiles sans modification de l'APK.

### Methode recommandee — via pipx (environnement isole)

```bash
pip install --user pipx
pipx ensurepath
pipx install objection
```

### Methode alternative — via pip classique

```bash
pip install --upgrade objection
```

### Verification de l'installation

```bash
objection --version
objection --help
```

> **Note Windows :** Si la commande `objection` n'est pas reconnue dans PowerShell, ajoutez manuellement le dossier `Scripts` de Python au PATH systeme. Ce chemin ressemble generalement a :
> `%USERPROFILE%\AppData\Roaming\Python\Python311\Scripts`
> Adaptez le numero de version Python (`Python311`) a votre installation reelle.

---

## Etape 2 — Preparer l'appareil et demarrer frida-server

### 2.1 Identifier l'architecture du processeur

```bash
adb shell getprop ro.product.cpu.abi
```

La valeur retournee sera par exemple `arm64-v8a`, `armeabi-v7a` ou `x86_64`. Notez-la pour telecharger le bon binaire frida-server.

### 2.2 Telecharger frida-server

Rendez-vous sur la page des releases Frida :  
https://github.com/frida/frida/releases

Telechargez le fichier correspondant a votre version et votre architecture :  
`frida-server-<version>-android-<arch>.xz`

Decompressez l'archive pour obtenir le binaire `frida-server`.

### 2.3 Pousser et demarrer frida-server sur l'appareil

```bash
adb push frida-server /data/local/tmp/
adb shell chmod 755 /data/local/tmp/frida-server
adb shell "/data/local/tmp/frida-server -l 0.0.0.0"
```

### 2.4 Redirection de ports (si necessaire selon l'appareil)

```bash
adb forward tcp:27042 tcp:27042
adb forward tcp:27043 tcp:27043
```

### 2.5 Verifier que frida-server est visible

```bash
frida-ps -Uai
```

La liste des applications installees sur l'appareil doit s'afficher. Si la commande echoue, consultez la section Depannage.

---

## Etape 3 — Demarrer Objection sur l'app cible

Deux strategies sont disponibles selon le comportement de l'application.

### Strategie A — Spawn (recommandee)

Lance l'application directement depuis Objection. Les hooks sont installes avant le demarrage du code applicatif, ce qui est preferable pour les apps qui effectuent la detection de root tres tot dans leur cycle de vie.

```bash
objection -g com.example.rootcheck explore --startup-command "android root disable"
```

### Strategie B — Attach (si l'app refuse d'etre hookee au spawn)

Lancez l'application normalement sur l'appareil, puis attachez Objection a son processus.

```bash
objection -g com.example.rootcheck explore
```

Une fois la console Objection ouverte, tapez :

```
android root disable
```

### Verification de la console Objection

Une fois connecte, l'invite de commande doit ressembler a :

```
com.example.rootcheck on (Android: X.X) [usb] # 
```

Pour lister les commandes disponibles liees a la detection de root sur votre version d'Objection :

```
help android root
```

---

## Etape 4 — Comprendre android root disable

La commande `android root disable` installe automatiquement plusieurs hooks Java via Frida. Ces hooks modifient le comportement de l'application au moment de l'execution sans toucher au binaire.

### Mecanismes couverts

| Cible hookee | Effet du hook |
|---|---|
| `android.os.Build.TAGS` | Force le retour de la valeur `release-keys` au lieu de `test-keys` |
| `java.io.File.exists()` | Retourne `false` pour les chemins suspects (`/system/xbin/su`, `busybox`, etc.) |
| `Runtime.getRuntime().exec()` | Neutralise les executions de commandes `su` et `which su` |
| Methodes de RootBeer (`isRooted()`, etc.) | Desactivees si Objection contient un patch pour la version presente |

### Limites de cette approche

Ces hooks couvrent uniquement le code Java/Kotlin. Des verifications implementees directement en C ou C++ (code natif) ne sont pas interceptees par cette commande et necessitent des techniques supplementaires decrites a l'Etape 7.

---

## Etape 5 — Valider le bypass

### 5.1 Comportement sans instrumentation (avant)

Ouvrez l'application normalement sur l'appareil, sans lancer Objection ni Frida. Observez et documentez le comportement :
- Message "Root detected" affiche a l'ecran
- Blocage de l'interface ou redirection vers un ecran d'erreur
- Fermeture forcee de l'application

Capturez une capture d'ecran ou un enregistrement de ce comportement.

### 5.2 Comportement avec Objection actif (apres)

Lancez Objection avec `android root disable` comme decrit a l'Etape 3. Observez :
- L'application affiche "Not rooted" ou un resultat equivalent
- L'interface n'est plus bloquee
- La console Objection affiche des logs confirmant que les hooks ont ete installes et appeles

### 5.3 Commandes d'exploration supplementaires dans la console Objection

```
android hooking search classes root
android hooking search methods isRoot
android intent launch_activity <NomDeLActivite>
```

---

## Etape 6 — Automatiser l'injection au demarrage

Plusieurs commandes peuvent etre enchainees automatiquement au demarrage de la session Objection via l'option `--startup-command`.

```bash
objection -g com.example.rootcheck explore \
  --startup-command "android root disable" \
  --startup-command "android sslpinning disable" \
  --startup-command "android hooking search classes root"
```

Chaque `--startup-command` est executee dans l'ordre indique des que la session Objection est ouverte. Cela permet de reproduire rapidement un scenario de test sans retaper les commandes manuellement.

---

## Etape 7 — Checks natifs C/C++

### Contexte

Certaines applications implementent leur detection de root directement en code natif (bibliotheques `.so`). Ces verifications font generalement appel aux fonctions systeme `open`, `openat`, `access` ou `stat` pour detecter la presence de fichiers comme `/system/xbin/su` ou de points de montage suspects dans `/proc/mounts`.

Objection ne couvre pas nativement ces cas. Trois options sont disponibles.

### Option A — Hooker la methode Java passerelle

Si le code natif est declenche par une methode Java identifiable, il est possible de hooker cette methode Java et de forcer son retour a une valeur inoffensive depuis la console Objection.

```
android hooking watch class com.example.RootCheck
android hooking set return_value com.example.RootCheck isRooted false
```

Tapez `help android hooking` dans la console pour verifier la syntaxe exacte sur votre version.

### Option B — Script Frida natif dedie

Creez un script `bypass_native.js` qui intercepte les appels systeme `open`, `openat`, `access` et `stat` sur les chemins suspects et retourne `-1` (echec) pour simuler l'absence de fichiers root.

```bash
frida -U -n "NomDuProcessus" -l bypass_native.js
```

### Option C — Decouverte avec frida-trace

Utilisez frida-trace pour identifier les appels natifs effectues par l'application en temps reel :

```bash
frida-trace -U -i open -i access -i stat -i openat com.example.rootcheck
```

Analysez les sorties pour identifier les chemins cibles, puis concevez vos hooks en consequence.

---

## Depannage

### `objection: command not found`

- Sous Windows, verifiez que le dossier `Scripts` de Python est present dans la variable d'environnement `PATH`.
- Essayez : `python -m pip install --upgrade objection` ou `pipx install objection`.
- Relancez votre terminal apres modification du PATH.

### `unable to connect to remote frida-server` ou liste USB vide

- Verifiez `adb devices` : l'appareil doit etre en statut `device`, pas `unauthorized`.
- Verifiez que frida-server est actif : `adb shell ps | grep frida`
- Alignez strictement les versions : `frida --version` (PC) doit correspondre a la version du binaire `frida-server` pousse sur l'appareil.
- Appliquez la redirection de ports : `adb forward tcp:27042 tcp:27042`

### L'application detecte encore le root apres le bypass

- Verifiez dans la console Objection que `android root disable` a bien ete execute. Rejouez la commande et observez les logs.
- Essayez la strategie Attach : demarrez l'app d'abord, puis attachez Objection.
- Utilisez `android hooking search methods isRoot` pour identifier les methodes specifiques et les hooker manuellement.
- Si des checks natifs sont presents, completez avec les techniques de l'Etape 7.

### L'application detecte Frida ou Objection (anti-instrumentation)

- Evitez d'exposer frida-server sur le reseau : restez en connexion USB via ADB forward.
- Preferez la strategie Attach a la strategie Spawn.
- Reduisez le nombre de hooks actifs et desactivez les logs verbeux.
- Envisagez des scripts Frida specifiques anti-detection si necessaire.

---

## Livrables a rendre

### Livrable 1 — Preuve d'installation et de connexion (20 points)

Fournissez une capture d'ecran ou un copier-coller de terminal montrant les sorties des commandes suivantes executees sur votre machine :

```bash
objection --version
frida --version
adb devices
```

**Criteres d'evaluation :**
- Les trois commandes retournent une sortie valide sans erreur.
- La version d'Objection et la version de Frida sont coherentes.
- L'appareil est affiche en statut `device` dans la sortie d'`adb devices`.

---

### Livrable 2 — Demarrage et visibilite (20 points)

Fournissez une capture d'ecran ou un copier-coller montrant que vous avez :

1. Demarre frida-server sur l'appareil (`adb shell "/data/local/tmp/frida-server -l 0.0.0.0"`).
2. Lance Objection en mode `explore` sur votre package cible.
3. Atteint l'invite de commande Objection de la forme :

```
com.example.rootcheck on (Android: X.X) [usb] # 
```

**Criteres d'evaluation :**
- frida-server est confirme en cours d'execution.
- La session Objection est ouverte et l'invite affiche correctement le nom du package cible.

---

### Livrable 3 — Bypass Java avec Objection (40 points)

Fournissez les elements suivants :

#### Avant le bypass

- Capture d'ecran de l'application affichant le message de detection de root ("Root detected", blocage d'acces, ou comportement equivalent) sans aucune instrumentation active.

#### Execution du bypass

- Copier-coller ou capture de la console Objection montrant l'execution de la commande `android root disable` et les logs d'installation des hooks.

#### Apres le bypass

- Capture d'ecran de l'application affichant "Not rooted" ou un comportement normal indiquant que la detection a ete contournee.

**Criteres d'evaluation :**
- L'avant et l'apres sont clairement documentes et comparables.
- Les logs Objection confirment que les hooks ont ete installes et potentiellement appeles.
- La difference de comportement de l'application est visible et non ambigue.

---

### Livrable 4 — Bonus natif (20 points)

Fournissez les elements suivants :

#### Identification d'un appel natif

Executez frida-trace sur au moins une fonction native (`open`, `access`, `stat`, `openat`) et capturez la sortie montrant un appel sur un chemin lie a la detection de root :

```bash
frida-trace -U -i open -i access -i stat -i openat com.example.rootcheck
```

#### Hook de neutralisation

Montrez l'une des deux approches suivantes :

**Approche A — Retour force au niveau Java :**

```
android hooking set return_value com.example.RootCheck isRooted false
```

Fournissez la capture montrant la commande et le resultat dans la console Objection.

**Approche B — Script Frida natif :**

Fournissez le code source de votre script `bypass_native.js` et la commande d'injection utilisee.

**Criteres d'evaluation :**
- Au moins un appel natif lie a la detection de root est identifie avec frida-trace.
- Un hook est mis en place et son effet sur le comportement de l'application est documente.

---

## Rapport synthetique a inclure dans les livrables

En complement des captures, redigez un court rapport (une page maximum) incluant :

| Section | Contenu attendu |
|---|---|
| Environnement | Versions d'Objection, Frida, ADB, Android, package cible |
| Checks identifies | Liste des verifications de root detectees dans l'app (Java et/ou natif) |
| Bypass applique | Commandes utilisees, strategie choisie (spawn ou attach) et justification |
| Resultat | Comportement observe avant et apres le bypass |
| Limites | Ce que le bypass ne couvre pas dans votre cas (checks natifs residuels, anti-instrumentation, etc.) |
| Conclusion | Evaluation de l'efficacite de l'approche Objection pour ce scenario |

---

## References

| Ressource | Lien |
|---|---|
| Objection — depot et documentation | https://github.com/sensepost/objection |
| Frida — documentation officielle | https://frida.re/ |
| RootBeer — bibliotheque de detection de root | https://github.com/scottyab/rootbeer |
| Android Platform Tools (ADB) | https://developer.android.com/tools/releases/platform-tools |
| Frida Releases (frida-server) | https://github.com/frida/frida/releases |
