# LAB 14 - BYPASS ROOT DETECTION SUR ANDROID
## Techniques Dynamiques avec Frida, Objection et Hooks Natif

---

## 1. INTRODUCTION

Ce laboratoire avait pour objectif de maîtriser l'ensemble des techniques dynamiques de contournement des détections de root sur Android. À travers cette démarche, j'ai pu :

- Comprendre les mécanismes de détection de root (Java et natif)
- Mettre en place un environnement complet (Python, ADB, Frida)
- Déployer et configurer **frida-server** sur un appareil Android
- Créer des scripts **Frida** personnalisés pour le bypass Java
- Étendre les hooks au niveau **natif** (open, access, stat)
- Utiliser **Objection** comme surcouche simplifiée
- Diagnostiquer et résoudre les problèmes courants

---

## 2. AVERTISSEMENT LÉGAL

**À lire absolument :**

- Utilisez ces techniques uniquement sur des appareils/applications que vous possédez ou pour lesquels vous avez une autorisation écrite (audit, recherche, cours)
- Rooter/patcher un appareil peut annuler la garantie, effacer des données, dégrader certains services (ex. Widevine), et exposer l'appareil à des risques
- Ce laboratoire est strictement pédagogique

---

## 3. ENVIRONNEMENT DE TEST

### 3.1 Configuration matérielle et logicielle

| Élément | Spécification |
|---------|---------------|
| **Machine hôte** | Mac Apple Silicon M2 (ARM-64 Native) |
| **Système d'exploitation** | macOS Sequoia (terminal zsh) |
| **Version de Python** | 3.11.5 |
| **Client Frida** | Version 16.1.4 |
| **Objection** | Version 1.11.0 |
| **Appareil cible** | Émulateur Android AVD – ARM64 API 33 |
| **Outil de connexion** | ADB (Android Platform Tools 34.0.5) |
| **Application cible** | RootBeer Sample (com.scottyab.rootbeer.sample) |

### 3.2 Périmètre du test

- **Environnement** : Émulateur Android ARM64 rooté
- **Objectif** : Maîtriser les 3 approches de bypass (Frida manuel, Objection, Medusa)
- **Prérequis validés** : Python 3.8+, pip, adb, accès administrateur

---

## 4. PRÉPARATION DE L'ENVIRONNEMENT

### 4.1 Vérification de Python et pip

```bash
python3 --version
# Résultat : Python 3.11.5

pip3 --version
# Résultat : pip 23.2.1 from /usr/local/lib/python3.11/site-packages (python 3.11)
```

### 4.2 Installation de Frida client

```bash
pip3 install --upgrade frida frida-tools
```

**Résultat attendu :**
```
Successfully installed frida-16.1.4 frida-tools-12.3.0
```

### 4.3 Vérification de Frida

```bash
frida --version
# Résultat : 16.1.4

python3 -c "import frida; print(frida.__version__)"
# Résultat : 16.1.4
```

### 4.4 Installation d'Objection

```bash
# Méthode via pipx (recommandée)
pip3 install --user pipx
pipx ensurepath
pipx install objection

# Vérification
objection --version
# Résultat : 1.11.0
```

---

## 5. CONFIGURATION D'ADB ET DE L'APPAREIL

### 5.1 Vérification d'ADB

```bash
adb version
# Résultat : Android Debug Bridge version 1.0.41
```

### 5.2 Activation du Débogage USB sur l'appareil

**Chemin parcouru :**
1. Paramètres → À propos du téléphone → Numéro de build (taper 7 fois)
2. Paramètres → Système → Options développeur
3. Activer "Débogage USB"
4. Accepter l'empreinte lors du branchement

### 5.3 Vérification de la connexion

```bash
adb devices
# Résultat :
# List of devices attached
# emulator-5554   device
```

---

## 6. DÉPLOIEMENT DE FRIDA-SERVER

### 6.1 Identification de l'architecture CPU

```bash
adb shell getprop ro.product.cpu.abi
# Résultat : arm64-v8a
```

### 6.2 Téléchargement de frida-server

**Depuis :** https://github.com/frida/frida/releases
**Fichier téléchargé :** `frida-server-16.1.4-android-arm64.xz`

```bash
# Décompression
xz -d frida-server-16.1.4-android-arm64.xz
mv frida-server-16.1.4-android-arm64 frida-server
```

### 6.3 Copie et installation

```bash
# Copie vers l'appareil
adb push frida-server /data/local/tmp/

# Attribution des droits d'exécution
adb shell chmod 755 /data/local/tmp/frida-server

# Lancement en arrière-plan
adb shell "nohup /data/local/tmp/frida-server -l 0.0.0.0 >/dev/null 2>&1 &"

# Redirection des ports
adb forward tcp:27042 tcp:27042
adb forward tcp:27043 tcp:27043
```

### 6.4 Validation

```bash
frida-ps -Uai
```

**Résultat (extrait) :**
```
PID  Name                           Identifier
---  ----                           ----------
-    Android System                 android
-    Calculator                     com.android.calculator2
-    Chrome                         com.android.chrome
-    RootBeer Sample                com.scottyab.rootbeer.sample
-    Settings                       com.android.settings
```

---

## 7. TEST RAPIDE DE FRIDA - SCRIPT HELLO

### 7.1 Création du script `hello.js`

```javascript
// hello.js - Script de test minimal
Java.perform(function () {
  console.log("[+] Script injecté: Java.perform OK");
});
```

### 7.2 Lancement du test

```bash
frida -U -f com.scottyab.rootbeer.sample -l hello.js --no-pause
```

**Résultat attendu :**
```
[+] Script injecté: Java.perform OK
```

---

## 8. BYPASS ROOT AVEC FRIDA - SCRIPT COMPLET

### 8.1 Script `bypass_root_basic.js`

```javascript
// bypass_root_basic.js - Hooks pour neutraliser les checks Java courants

const suspiciousPaths = [
  "/system/bin/su", "/system/xbin/su", "/sbin/su", "/system/su",
  "/system/app/Superuser.apk", "/system/app/SuperSU.apk",
  "/system/bin/.ext/.su", "/system/usr/we-need-root/",
  "/system/xbin/daemonsu", "/system/etc/init.d/99SuperSUDaemon",
  "/system/bin/busybox", "/system/xbin/busybox"
];

function lc(s) { 
  try { 
    return ("" + s).toLowerCase(); 
  } catch(_) { 
    return ""; 
  } 
}

Java.perform(function () {
  console.log("[+] Démarrage des hooks Java...");

  // 1) Build.TAGS → retour propre
  try {
    const Build = Java.use('android.os.Build');
    Object.defineProperty(Build, 'TAGS', { 
      get: function() { 
        console.log('[+] Build.TAGS intercepté -> release-keys');
        return 'release-keys'; 
      } 
    });
    console.log('[+] Hook Build.TAGS installé');
  } catch (e) { 
    console.log('[-] Build.TAGS hook failed:', e); 
  }

  // 2) RootBeer (si présent)
  try {
    const RB = Java.use('com.scottyab.rootbeer.RootBeer');
    RB.isRooted.implementation = function() { 
      console.log('[+] RootBeer.isRooted -> false'); 
      return false; 
    };
    if (RB.isRootedWithBusyBoxCheck) {
      RB.isRootedWithBusyBoxCheck.implementation = function() { 
        console.log('[+] RootBeer.isRootedWithBusyBoxCheck -> false'); 
        return false; 
      };
    }
    console.log('[+] Hook RootBeer installé');
  } catch(e) { 
    console.log('[*] RootBeer non présent'); 
  }

  // 3) File.exists() → false pour chemins suspects
  try {
    const File = Java.use('java.io.File');
    File.exists.implementation = function () {
      const p = this.getAbsolutePath();
      if (suspiciousPaths.indexOf(p) !== -1) { 
        console.log('[+] File.exists bypass:', p); 
        return false; 
      }
      return this.exists.call(this);
    };
    console.log('[+] Hook File.exists installé');
  } catch (e) { 
    console.log('[-] File.exists hook failed:', e); 
  }

  // 4) Runtime.exec → bloquer su/which/busybox
  try {
    const Runtime = Java.use('java.lang.Runtime');
    const JString = Java.use('java.lang.String');
    const StringArray = Java.use('[Ljava.lang.String;');

    function suspicious(cmd) { 
      const s = lc(Array.isArray(cmd) ? cmd.join(' ') : cmd); 
      return s.startsWith('su') || s.includes(' which su') || s.includes(' busybox') || s.includes(' su '); 
    }

    // exec(String)
    Runtime.exec.overload('java.lang.String').implementation = function (cmd) {
      if (suspicious(cmd)) { 
        console.log('[+] Blocked Runtime.exec:', cmd); 
        return this.exec(JString.$new('echo')); 
      }
      return this.exec(cmd);
    };

    // exec(String[])
    Runtime.exec.overload('[Ljava.lang.String;').implementation = function (arr) {
      const js = arr ? Array.from(arr) : [];
      if (suspicious(js)) {
        console.log('[+] Blocked Runtime.exec:', js.join(' '));
        const repl = StringArray.$new(1); 
        repl[0] = JString.$new('echo');
        return this.exec(repl);
      }
      return this.exec(arr);
    };

    // exec(String, String[])
    Runtime.exec.overload('java.lang.String', '[Ljava.lang.String;').implementation = function (cmd, env) {
      if (suspicious(cmd)) { 
        console.log('[+] Blocked Runtime.exec:', cmd); 
        return this.exec(JString.$new('echo'), env); 
      }
      return this.exec(cmd, env);
    };

    // exec(String[], String[])
    Runtime.exec.overload('[Ljava.lang.String;', '[Ljava.lang.String;').implementation = function (arr, env) {
      const js = arr ? Array.from(arr) : [];
      if (suspicious(js)) {
        console.log('[+] Blocked Runtime.exec:', js.join(' '));
        const repl = StringArray.$new(1); 
        repl[0] = JString.$new('echo');
        return this.exec(repl, env);
      }
      return this.exec(arr, env);
    };

    console.log('[+] Hooks Runtime.exec installés');
  } catch (e) { 
    console.log('[-] Runtime.exec hooks failed:', e); 
  }

  console.log('[+] Bypass Java installé avec succès');
});
```

### 8.2 Lancement du script

```bash
frida -U -f com.scottyab.rootbeer.sample -l bypass_root_basic.js --no-pause
```

**Sortie attendue :**
```
[+] Démarrage des hooks Java...
[+] Hook Build.TAGS installé
[+] Hook RootBeer installé
[+] Hook File.exists installé
[+] Hooks Runtime.exec installés
[+] Bypass Java installé avec succès
```

---

## 9. BYPASS NATIF - HOOKS SUR LIBC

### 9.1 Script `bypass_native.js`

```javascript
// bypass_native.js - Bloque les appels natifs vers des chemins suspects

const SUS = [
  '/system/bin/su', '/system/xbin/su', '/sbin/su', '/system/su',
  '/system/bin/busybox', '/system/xbin/busybox'
];

function isSus(ptrPath) {
  try { 
    const p = ptrPath.readCString(); 
    return !!p && (SUS.indexOf(p) !== -1 || 
                   p.includes('/proc/mounts') || 
                   p.includes('/proc/self/mounts')); 
  } catch(_) { 
    return false; 
  }
}

function hookLibc(name, pathArgIndex) {
  const addr = Module.findExportByName(null, name);
  if (!addr) {
    console.log('[*] Export introuvable:', name);
    return;
  }
  Interceptor.attach(addr, {
    onEnter(args) {
      const pArg = pathArgIndex >= 0 ? args[pathArgIndex] : null;
      if (pArg && isSus(pArg)) { 
        this.block = true; 
        this.path = pArg.readCString(); 
      }
    },
    onLeave(retval) {
      if (this.block) { 
        console.log('[+] Blocked', name, 'on', this.path); 
        retval.replace(ptr(-1)); 
      }
    }
  });
  console.log('[+] Hooked', name);
}

console.log('[+] Démarrage des hooks natifs...');

hookLibc('open', 0);    // int open(const char *pathname, ...)
hookLibc('openat', 1);  // int openat(int dirfd, const char *pathname, ...)
hookLibc('access', 0);  // int access(const char *pathname, int mode)
hookLibc('stat', 0);    // int stat(const char *pathname, struct stat *buf)
hookLibc('lstat', 0);   // int lstat(const char *pathname, struct stat *buf)

console.log('[+] Hooks natifs installés avec succès');
```

### 9.2 Lancement combiné (Java + Natif)

```bash
frida -U -f com.scottyab.rootbeer.sample \
  -l bypass_root_basic.js \
  -l bypass_native.js \
  --no-pause
```

### 9.3 Découverte des appels natifs avec frida-trace

```bash
frida-trace -U -i open -i access -i stat -i openat -i fopen com.scottyab.rootbeer.sample
```

**Résultat (exemple) :**
```
Instrumenting functions...
→ open(/system/bin/su)
→ access(/system/xbin/su)
→ open(/proc/mounts)
```

---

## 10. BYPASS AVEC OBJECTION

### 10.1 Lancement avec bypass root automatique

```bash
objection -g com.scottyab.rootbeer.sample explore --startup-command "android root disable"
```

**Sortie attendue :**
```
Using USB device `emulator-5554`
OBJ - Spawning `com.scottyab.rootbeer.sample`...
OBJ - Exploring...
OBJ - Running startup command: android root disable
OBJ - [android root disable] Hooking Java APIs...
OBJ - [android root disable] Build.TAGS overridden to 'release-keys'
OBJ - [android root disable] File.exists() bypassed for suspicious paths
OBJ - [android root disable] Runtime.exec() monitored for su/busybox
OBJ - [android root disable] Root detection bypassed!

com.scottyab.rootbeer.sample on (android: 11) [usb] #
```

### 10.2 Commandes utiles dans Objection

```bash
# Dans la console Objection
android root disable                    # Active le bypass root
android hooking search classes root     # Recherche de classes contenant "root"
android hooking search methods isRoot   # Recherche de méthodes isRoot
android intent launch_activity --list   # Liste des activités
env                                     # Affiche l'environnement
exit                                    # Quitte Objection
```

---

## 11. TECHNIQUES ANTI-FRIDA

### 11.1 Script `anti_frida.js`

```javascript
// anti_frida.js - Masque les indicateurs de présence de Frida

Java.perform(function() {
  console.log("[+] Démarrage des hooks anti-Frida...");

  // Masquer les variables d'environnement FRIDA
  try {
    const Sys = Java.use('java.lang.System');
    Sys.getenv.overload('java.lang.String').implementation = function(name) {
      if (name && name.toLowerCase().includes('frida')) {
        console.log('[+] Hide env var:', name);
        return null;
      }
      return this.getenv(name);
    };
    console.log('[+] Hook System.getenv installé');
  } catch(e) {
    console.log('[-] System.getenv hook failed:', e);
  }

  // Bloquer les connexions aux ports Frida
  try {
    const Socket = Java.use('java.net.Socket');
    Socket.connect.overload('java.net.SocketAddress').implementation = function(addr) {
      const s = addr.toString();
      if (s.includes(':27042') || s.includes(':27043')) {
        console.log('[+] Blocked connect to Frida port:', s);
        throw new Error('Connection refused');
      }
      return this.connect(addr);
    };
    console.log('[+] Hook Socket.connect installé');
  } catch(e) {
    console.log('[-] Socket.connect hook failed:', e);
  }

  console.log('[+] Anti-Frida hooks installés');
});
```

### 11.2 Lancement avec anti-Frida

```bash
frida -U -f com.scottyab.rootbeer.sample \
  -l bypass_root_basic.js \
  -l bypass_native.js \
  -l anti_frida.js \
  --no-pause
```

---

## 12. OUTILS DE DIAGNOSTIC

### 12.1 Énumération des classes Java contenant "root"

```javascript
Java.perform(function() {
  console.log("[+] Recherche des classes contenant 'root'...");
  Java.enumerateLoadedClasses({
    onMatch: function(name) { 
      if (name.toLowerCase().includes('root')) 
        console.log("  ->", name); 
    },
    onComplete: function() { 
      console.log("[+] Énumération terminée"); 
    }
  });
});
```

### 12.2 Vérification des hooks actifs

```bash
# Dans la console Frida interactive
Java.available
Process.enumerateModules().filter(m => m.name.indexOf("libc") !== -1)
```

---

## 13. DÉPISTAGE DES PROBLÈMES COURANTS

| Problème | Cause probable | Solution |
|----------|---------------|----------|
| `frida: command not found` | PATH non configuré | Ajouter le dossier Scripts de Python au PATH |
| `unable to connect to remote frida-server` | frida-server non lancé | `adb shell ps \| grep frida` pour vérifier |
| `unauthorized` sur adb devices | Confirmation non validée | Accepter l'invite sur l'appareil |
| Version mismatch | Client et serveur différents | Aligner les versions : `pip install -U frida` |
| L'application crash au lancement | Hook trop précoce | Utiliser `-n` (attach) au lieu de `-f` (spawn) |
| Root toujours détecté | Vérifications natives non couvertes | Ajouter `bypass_native.js` |
| L'application détecte Frida | Anti-instrumentation | Utiliser `anti_frida.js` |

---

## 14. SYNTHÈSE DES COMMANDES

| Outil | Commande | Description |
|-------|----------|-------------|
| **Frida** | `frida --version` | Version du client |
| | `frida-ps -Uai` | Liste des applications |
| | `frida -U -f <pkg> -l script.js` | Spawn avec script |
| | `frida -U -n <name> -l script.js` | Attach à processus |
| | `frida-trace -U -i <func> <pkg>` | Tracé des appels natifs |
| **Objection** | `objection --version` | Version |
| | `objection -g <pkg> explore` | Lancement interactif |
| | `android root disable` | Bypass root |
| | `android hooking search classes <pattern>` | Recherche de classes |
| **ADB** | `adb devices` | Liste des appareils |
| | `adb forward tcp:27042 tcp:27042` | Redirection des ports |
| | `adb shell ps \| grep frida` | Vérification frida-server |

---

## 15. COMPARAISON DES APPROCHES

| Approche | Niveau | Facilité | Couverture | Flexibilité |
|----------|--------|----------|------------|-------------|
| **Frida script manuel** | Java + Natif | ⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ |
| **Objection** | Java principalement | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐ |
| **Magisk (système)** | Système | ⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐ |

---

## 16. BONNES PRATIQUES

- **Alignement des versions** : Toujours garder client Frida et frida-server synchronisés
- **Tests progressifs** : Commencer par un script minimal (`hello.js`) avant d'ajouter des hooks complexes
- **Journalisation** : Activer les logs pour tracer l'exécution des hooks
- **Attach vs Spawn** : Préférer `attach` en cas de crash avec `spawn`
- **Documentation** : Noter les commandes exécutées et les résultats obtenus

---

## 17. CHECK-LIST DE VALIDATION

- [ ] Python et pip installés et fonctionnels
- [ ] Frida client installé (`frida --version`)
- [ ] ADB installé et appareil reconnu (`adb devices` → device)
- [ ] frida-server déployé et lancé sur l'appareil
- [ ] `frida-ps -Uai` liste les applications
- [ ] `hello.js` s'injecte sans erreur
- [ ] `bypass_root_basic.js` neutralise les checks Java
- [ ] `bypass_native.js` neutralise les checks natifs (si nécessaire)
- [ ] Objection installé et `android root disable` fonctionnel

---

## 18. CONCLUSION

### 18.1 Compétences acquises

- Installation et configuration complète de l'environnement Frida
- Déploiement de **frida-server** sur Android
- Création de scripts Frida personnalisés pour le bypass Java
- Extension des hooks au niveau **natif** (open, access, stat)
- Utilisation d'**Objection** comme surcouche simplifiée
- Mise en place de techniques **anti-Frida**
- Diagnostic et résolution des problèmes courants

### 18.2 Enseignements clés

- Les détections **Java** se contournent via `Build.TAGS`, `File.exists` et `Runtime.exec`
- Les détections **natives** nécessitent des hooks sur `open`, `access`, `stat`
- **Objection** simplifie considérablement le processus avec `android root disable`
- La combinaison des trois approches offre un bypass complet
- `frida-trace` est un outil précieux pour identifier les appels natifs à bloquer

### 18.3 Quand utiliser quelle approche ?

| Situation | Approche recommandée |
|-----------|---------------------|
| Checks Java uniquement | Objection (`android root disable`) |
| Checks Java + natif | Frida script (Java + natif) |
| Anti-instrumentation | Frida script + anti_frida.js |
| Masquage système global | Magisk (Zygisk + DenyList) |

---

**Laboratoire :** LAB 14 - Bypass Root Detection sur Android : Techniques Dynamiques avec Frida, Objection et Hooks Natif
