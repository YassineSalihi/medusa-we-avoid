# MEDUSA — Bypass de Détection Root sur Android

> Guide complet pour utiliser **Medusa** avec **Frida** afin de contourner les mécanismes de détection root sur un émulateur Android.

---

## Prérequis

### 1. Vérification de l'environnement Python

![Vérification Python et pip](images/swappy-20260520-165210.png)

Avant de commencer, on vérifie que Python et pip sont bien installés sur la machine hôte :

```bash
python --version   # → Python 3.14.5
pip --version      # → pip 26.1.1
```

---

### 2. Vérification de Frida

![Version Frida](images/swappy-20260520-165331.png)

On vérifie que **Frida 17.9.10** est bien installé :

```bash
frida --version
python -c "import frida; print(frida.__version__)"
# → 17.9.10
```

---

### 3. Vérification d'ADB et connexion à l'émulateur

![ADB version et devices](images/swappy-20260520-165616.png)

On s'assure qu'ADB est opérationnel et que l'émulateur est bien détecté :

```bash
adb version           # Android Debug Bridge version 1.0.41
adb devices           # emulator-5554  device
adb shell getprop ro.product.cpu.abi   # x86_64
```

L'émulateur tourne en architecture **x86_64**.

---

## Installation du serveur Frida sur l'émulateur

![Push et démarrage de frida-server](images/swappy-20260520-165749.png)

On copie le binaire `frida-server` sur l'émulateur puis on le démarre en root :

```bash
cp ../frida_lab/frida_lab/frida-server .
adb push frida-server /data/local/tmp/
adb shell chmod 755 /data/local/tmp/frida-server
adb root   # restarting adbd as root
adb shell "/data/local/tmp/frida-server -l 0.0.0.0"
```

> **Note :** le premier démarrage échoue avec une erreur SELinux (`Permission denied`). On relance `adb root` pour redémarrer adbd en mode root, puis on relance le serveur.

---

## Vérification des processus via Frida

![frida-ps et port forwarding](images/swappy-20260520-165836.png)

On effectue le port forwarding et on liste les processus actifs sur l'émulateur :

```bash
adb forward tcp:27042 tcp:27042
adb forward tcp:27043 tcp:27043
frida-ps -Uai
```

On obtient la liste des applications installées et en cours d'exécution : Chrome, Google, Phone, Photos, etc.

---

## Installation de Medusa

![Clone et installation de Medusa](images/swappy-20260520-171046.png)

On clone le dépôt **Medusa** depuis GitHub et on installe ses dépendances dans un environnement virtuel :

```bash
git clone https://github.com/Ch0pin/medusa.git
cd medusa
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Les dépendances incluent : `frida`, `frida-tools`, `androguard`, `requests`, `apkInspector`, etc.

---

## Lancement de Medusa

![Interface Medusa — sélection du device](images/swappy-20260520-171428.png)

On lance Medusa et on sélectionne l'émulateur (index **3**) :

```
Available devices:
0) Local System
1) Local Socket
2) GDB Remote Stub
3) Android Emulator 5554  ← on choisit celui-ci
```

Medusa affiche ensuite les propriétés du device :
- `ro.product.name`: `sdk_gphone16k_x86_64`
- `ro.build.version.release`: **17**
- `ro.build.version.sdk`: **37**
- `ro.build.tags`: **dev-keys**

---

## Chargement du module de bypass root

![Recherche et chargement du module](images/swappy-20260520-172118.png)

Dans la console Medusa, on cherche et charge le module de contournement de détection root :

```
medusa> search root
medusa> use root_detection/universal_root_detection_bypass
medusa> compile       # → Script is compiled
medusa> run -f com.android.chrome
```

> Les tentatives initiales avec `set package` / `set process` retournent des erreurs (paramètres non supportés). On utilise directement `run -f <package>` pour spawner l'application cible.

---

## Exécution du bypass sur Chrome

![Bypass actif sur Chrome](images/swappy-20260520-172415.png)

Le script est injecté dans **Chrome** (`com.android.chrome`, PID 7408) :

```
Spawned package: com.android.chrome on pid 7408
---------- LOADING ANTI-ROOT / ANTI-DEBUG SCRIPT ----------
[!] Build.TAGS → release-keys
[x] RootBeer hook failed: ClassNotFoundException ...
---------- ANTI-ROOT / ANTI-DEBUG SCRIPT LOADED ----------
No context yet!
```

Le module intercepte et neutralise les vérifications de root (RootBeer, Build.TAGS, etc.).

---

## Résultat — Chrome lancé sur l'émulateur

![Chrome lancé sur l'émulateur Android](images/swappy-20260520-172433.png)

L'application **Google Chrome** démarre normalement sur l'émulateur Android, preuve que le bypass de détection root fonctionne correctement. L'écran d'accueil propose de se connecter à un compte Google ou de continuer sans compte.

---

## Résumé de l'environnement

| Composant | Version |
|-----------|---------|
| Python | 3.14.5 |
| pip | 26.1.1 |
| Frida | 17.9.10 |
| ADB | 1.0.41 |
| Android SDK | 37 (Android 17) |
| Architecture émulateur | x86_64 |
| Medusa | dev |

---

## Stack technique

- **[Medusa](https://github.com/Ch0pin/medusa)** — Framework d'instrumentation Android basé sur Frida
- **[Frida](https://frida.re/)** — Dynamic instrumentation toolkit
- **ADB** — Android Debug Bridge
- **Module utilisé** : `root_detection/universal_root_detection_bypass`
