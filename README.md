<p>
  ☕ <strong>Si cette carte vous est utile, vous pouvez soutenir le projet :</strong>
</p>

> [!IMPORTANT]
> ## 📦 Dépôt archivé — Torque Pro n'est plus disponible
>
> Ce dépôt est placé en **archive** et ne recevra plus de mises à jour.
>
> **Pourquoi ?** Torque Pro (l'application Android dont cette intégration dépend
> entièrement) a été **retiré du Google Play Store** fin décembre 2026. Pire :
> les installations existantes **ne fonctionnent plus sans vérification de licence** —
> l'application tente un contrôle auprès de Google Play au lancement, échoue
> (l'app n'existe plus dans le store), redirige vers le Play Store et se ferme.
> Sans application Torque fonctionnelle sur le téléphone, cette intégration
> Home Assistant n'a plus de source de données : elle ne peut donc plus évoluer.
>
> **Si Torque Pro est déjà installé sur votre téléphone**, il peut encore
> fonctionner hors ligne : lancez-le en **mode avion** (Wi-Fi et données mobiles
> coupés) pour contourner la vérification de licence au démarrage, puis vous
> pouvez réactiver la connexion une fois l'application ouverte. Pensez aussi à
> **sauvegarder votre APK** (extraction via ADB) et vos PID personnalisés :
> sans cela, impossible de réinstaller l'application sur un autre téléphone.
>
> Le code reste consultable tel quel pour référence, et les installations
> existantes continuent de fonctionner tant que Torque Pro tourne sur le
> téléphone. Merci à toutes les personnes qui ont utilisé et soutenu le projet.
>
> — Marlboro62, décembre 2026

<div style="white-space: nowrap; line-height: 0;">
  <a
    href="https://www.buymeacoffee.com/Marlboro62"
    target="_blank"
    rel="noopener noreferrer"
    style="display: inline-block; text-decoration: none; vertical-align: middle;"
  ><img
    src="https://img.buymeacoffee.com/button-api/?text=Offrir%20un%20caf%C3%A9&emoji=%E2%98%95&slug=Marlboro62&button_colour=FF5F5F&font_colour=ffffff&font_family=Cookie&outline_colour=000000&coffee_colour=FFDD00"
    alt="Offrir un café sur Buy Me a Coffee"
    height="45"
    style="display: block; border: 0;"
  ></a>&nbsp;&nbsp;<a
    href="https://ko-fi.com/M4M2QL45X"
    target="_blank"
    rel="noopener noreferrer"
    style="display: inline-block; text-decoration: none; vertical-align: middle;"
  ><img
    src="https://storage.ko-fi.com/cdn/kofi6.png?v=6"
    alt="Soutenir le projet sur Ko-fi"
    height="45"
    style="display: block; border: 0;"
  ></a>
</div>

# Torque OBD-II pour Home Assistant

[![Release](https://img.shields.io/github/v/release/Marlboro62/Home-Assistant-Torque-OBDII-2027)](https://github.com/Marlboro62/Home-Assistant-Torque-OBDII-2027/releases)
[![HACS Default](https://img.shields.io/badge/HACS-Default-41BDF5.svg)](https://hacs.xyz/)
[![Marketplace Default](https://img.shields.io/badge/Marketplace-Default-41BDF5.svg)](https://www.home-assistant.io/integrations/marketplace/)
[![Licence](https://img.shields.io/github/license/Marlboro62/Home-Assistant-Torque-OBDII-2027)](LICENSE)
[![Home Assistant 2024.8+](https://img.shields.io/badge/Home%20Assistant-2024.8%2B-41BDF5.svg)](https://www.home-assistant.io/)

[![CI](https://img.shields.io/github/actions/workflow/status/Marlboro62/Home-Assistant-Torque-OBDII-2027/validate.yml?branch=main&label=CI)](https://github.com/Marlboro62/Home-Assistant-Torque-OBDII-2027/actions/workflows/validate.yml)
[![Activité des commits](https://img.shields.io/github/commit-activity/y/Marlboro62/Home-Assistant-Torque-OBDII-2027)](https://github.com/Marlboro62/Home-Assistant-Torque-OBDII-2027/commits/main)

Intégration personnalisée qui reçoit les données OBD-II envoyées par l'application Android
[Torque Pro](https://torque-bhp.com/) et les transforme en capteurs Home Assistant
(un appareil par véhicule).

> Version retravaillée et étendue de [JOHLC/Home-Assistant-Torque-OBDII](https://github.com/JOHLC/Home-Assistant-Torque-OBDII).

*English summary [below](#english).*

## Fonctionnalités

- Un appareil par véhicule, avec sa propre **adresse privée** (webhook Home Assistant à identifiant aléatoire)
- **Plusieurs voitures sur un même téléphone** : le véhicule est choisi selon le profil Torque
- **PID à ignorer** par véhicule (options de l'intégration)
- **PID perso à code partagé** (ex. bloc `21 01`) séparés en capteurs distincts
- Position GPS (`device_tracker`), état « Torque connecté », diagnostics
- Définitions de capteurs personnalisables via `/config/torque_sensor_definitions.yaml`
- **PID Torque prêts à l'emploi** par constructeur : Renault, Dacia, Nissan, Lada, autres ([`torque_pids`](torque_pids))

## Installation

### HACS (recommandé)

[![Ouvrir dans HACS](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=Marlboro62&repository=Home-Assistant-Torque-OBDII-2027&category=integration)

Ou manuellement :
1. HACS → ⋮ → **Dépôts personnalisés**
2. URL : `https://github.com/Marlboro62/Home-Assistant-Torque-OBDII-2027` — catégorie **Intégration**
3. Installer **Torque OBD-II**, puis redémarrer Home Assistant
4. Pour les pré-versions (`…b0`) : activer l'interrupteur *Pre-release* du dépôt dans HACS

### Manuelle
Copier `custom_components/torque_obd` dans `/config/custom_components/`, puis redémarrer.

## Configuration

[![Ajouter l'intégration](https://my.home-assistant.io/badges/config_flow_start.svg)](https://my.home-assistant.io/redirect/config_flow_start/?domain=torque_obd)

1. Paramètres → Appareils et services → **Ajouter une intégration** → *Torque OBD-II*
2. Nom du véhicule = **nom exact du profil Torque** (ex. `Ma voiture`)
3. À la fin de l'ajout, Home Assistant affiche l'**adresse à saisir dans Torque Pro**, de la forme
   `https://<votre-ha>/api/webhook/<identifiant-aléatoire>`. Elle reste consultable ensuite :
   roue dentée du véhicule → **Adresse à saisir dans Torque Pro**.
4. Dans Torque Pro → Réglages → *Enregistrement et envoi de données* :
   - **Envoyer au serveur web** : activé
   - **URL du serveur Web** : l'adresse affichée par Home Assistant
   - **Email utilisateur** : laisser vide
   - **Sélectionner quoi surveiller** : cocher les PID à envoyer (les moins possible)

Plusieurs voitures sur un téléphone : créer un profil Torque par voiture, avec le même nom
que le véhicule dans HA. Une seule adresse suffit (celle de n'importe lequel de vos véhicules),
l'aiguillage se fait par le profil.

> 🔒 **Gardez cette adresse privée** : elle sert de clé. Toute personne qui la connaît peut envoyer
> des données pour vos véhicules. Elle n'apparaît dans aucune entité ni dans les diagnostics.
> Si elle a été partagée par erreur : roue dentée du véhicule → **Créer une nouvelle adresse**
> (l'ancienne cesse aussitôt de fonctionner).

### Mise à jour depuis la 2027.1.x

L'ancienne adresse `/api/torque-<nom-du-vehicule>`, qui ne demandait aucune authentification,
**n'existe plus**. Après la mise à jour, chaque véhicule reçoit automatiquement son adresse privée
et un avertissement apparaît dans **Paramètres → Réparations**. Ouvrez la roue dentée du véhicule
→ **Adresse à saisir dans Torque Pro**, puis copiez-la dans Torque Pro : l'avertissement disparaît.
L'entité « URL Torque » est supprimée (elle exposait l'adresse à tous les utilisateurs).

### Options du véhicule (roue dentée)
- **Adresse à saisir dans Torque Pro** : l'adresse privée du véhicule.
- **Profils Torque et PID à ignorer** :
  - profils : noms / identifiants de profil associés au véhicule (appris automatiquement) ;
  - PID à ignorer : ex. `k2101, k2174, k2176`, les entités correspondantes sont supprimées.
- **Ajouter ou modifier la définition d'un capteur** : voir ci-dessous.
- **Supprimer des définitions**, **importer** depuis `torque_sensor_definitions.yaml`, **exporter** en YAML.
- **Créer une nouvelle adresse** : remplace l'adresse privée (l'ancienne cesse de fonctionner).

## Définitions personnalisées

Noms, unités, icônes et limites de vos PID (standards ou perso mode 21/22…).

### Dans Home Assistant, par véhicule (depuis la 2027.1.7)

Roue dentée du véhicule → **Ajouter ou modifier la définition d'un capteur** :

1. Choisissez le PID dans la liste des PID reçus de ce véhicule. Chaque ligne affiche sa clé, son nom et sa dernière valeur, et ✎ marque ceux déjà définis. Vous pouvez aussi saisir une clé, par ex. `222001`.
2. Renseignez le nom, l'unité, l'icône, les classes d'appareil et d'état, le minimum, le maximum et le nombre de décimales.
3. Enregistrez : le véhicule se recharge, **sans redémarrer Home Assistant**.

Ces définitions ne valent que pour ce véhicule (pratique avec plusieurs voitures sur un même téléphone) et priment sur le fichier YAML.

- **Importer depuis torque_sensor_definitions.yaml** reprend les définitions du fichier, au choix seulement pour les PID reçus de ce véhicule.
- **Exporter** écrit `/config/torque_sensor_definitions_<véhicule>.yaml`, au même format, à sauvegarder ou à partager.

Astuce : les valeurs hors min / max sont ignorées. Utilisez-les pour écarter les valeurs que le calculateur envoie quand il n'a pas la donnée (255, 655,35, -51…).

### Dans un fichier YAML (commun à tous les véhicules)

Les définitions peuvent aussi se placer dans `/config/torque_sensor_definitions.yaml` (modèle : `custom_components/torque_obd/torque_sensor_definitions.yaml.example`).
Redémarrer HA après modification. La clé est `k` + le code *ModeAndPID* de Torque, en minuscules.

```yaml
# PID perso mode 22 (ModeAndPID 222005)
k222005:
  name: Tension batterie (calculateur)
  unit: V
  icon: mdi:car-battery
  device_class: voltage
  state_class: measurement
  min: 8          # valeurs hors plage ignorées
  max: 16
  precision: 2    # décimales affichées

# Surcharger un PID standard (vitesse, 0x0D)
kd:
  name: Vitesse compteur
  unit: km/h
  device_class: speed
  state_class: measurement
```

## PID Torque fournis

Le dossier [`torque_pids`](torque_pids) contient des PID constructeur prêts à importer dans Torque,
classés par marque, avec les définitions Home Assistant correspondantes :

| Dossier | Constructeur |
|---|---|
| [`renault`](torque_pids/renault) | Renault — CAN (essence, diesel, Hitachi) et ligne K (Siemens, Sagem, Delphi, Bosch) |
| [`dacia`](torque_pids/dacia) | Dacia — Logan, Sandero, Duster, Dokker, Lodgy |
| [`nissan`](torque_pids/nissan) | Nissan — moteurs Nissan et moteurs Renault |
| [`lada`](torque_pids/lada) | Lada — Largus, Vesta / XRAY à moteur Renault |
| [`autre`](torque_pids/autre) | Alpine A110, Mercedes Citan, Renault Samsung |

> ℹ️ Source : base de diagnostic Renault DDT2000 de **février 2021**. Les modèles sortis
> **après 2021** n'y figurent pas.

## PID perso à code partagé

Quand plusieurs PID perso lisent la même réponse (ex. un bloc `21 01` dont on extrait
plusieurs octets), Torque envoie la même clé `k2101` une fois par PID. L'intégration les
sépare dans l'ordre de leurs **noms courts** (*ShortName* du CSV Torque) : chaque valeur
devient `k2101_<nomcourt>` en minuscules, sans espaces ni symboles.
Si seuls certains de ces PID sont cochés pour l'envoi, Torque transmet quand même les noms
de tous : les valeurs reçues sont associées aux premiers noms, dans l'ordre.

```yaml
# PID Torque : ShortName "OilTemp" et "Boost", ModeAndPID 2101
k2101_oiltemp:
  name: Température huile
  unit: °C
  device_class: temperature
  state_class: measurement
k2101_boost:
  name: Pression suralimentation
  unit: mbar
  device_class: pressure
  state_class: measurement
```

Le journal HA indique au début du trajet si la séparation a réussi
(`k2101 reçu N fois -> séparé en …`) ou si Torque n'a envoyé qu'une valeur.
Astuce : fermer puis relancer Torque avant le trajet pour qu'il renvoie les noms.

## Dépannage
- Journal HA : rechercher `torque_obd` (Paramètres → Système → Journaux)
- Aucune donnée : vérifier l'URL dans Torque et que le profil porte le nom du véhicule
- Rafraîchissement lent : réduire le nombre de PID dans « Sélectionner quoi surveiller »
- Diagnostics : Paramètres → Appareils et services → *Torque OBD-II* → ⋮ du véhicule → *Télécharger les diagnostics*

### Erreur d'envoi au lancement de Torque (proxy inverse)

Symptôme : au lancement, Torque affiche une erreur d'envoi web (`404` ou `414 during user
configured web upload`) alors que les valeurs arrivent bien, et le journal HA indique
`k… reçu N fois mais 0 nom(s) connu(s)` : les PID perso à code partagé ne sont jamais séparés.

Cause : Torque envoie les noms de tous les PID (`userShortName…`, `userFullName…`) dans une seule
requête GET, dont l'adresse peut dépasser 8 Ko avec beaucoup de PID perso. Un proxy inverse
nginx (Nginx Proxy Manager, SWAG…) refuse par défaut une telle adresse (`414 Request-URI Too
Large`) : les noms n'atteignent jamais Home Assistant, qui accepte, lui, environ 24 Ko.

Correction : augmenter la limite du proxy, par exemple à 32 Ko.

- **Nginx Proxy Manager** : ajouter la ligne suivante dans `/data/nginx/custom/http.conf`
  (créer le fichier s'il n'existe pas), puis `nginx -t && nginx -s reload` :

  ```nginx
  large_client_header_buffers 4 32k;
  ```

- **nginx** : même directive dans le bloc `http { … }`.

Vérification : dans le journal d'accès du proxy, la requête des noms passe de `414` à `200`.
Les noms sont ensuite enregistrés dans les options du véhicule et conservés après un
redémarrage de Home Assistant.

---

## English

Custom Home Assistant integration receiving OBD-II data from the **Torque Pro** Android app.

**Features**: one device per vehicle, each with its own private address (Home Assistant webhook with a random id), several vehicles on one
phone (routed by Torque profile name), per-vehicle ignored PIDs, splitting of custom PIDs
sharing the same request (e.g. `2101` → `k2101_<shortname>`), GPS `device_tracker`,
ready-made Torque PID files per manufacturer — Renault, Dacia, Nissan, Lada, others (`torque_pids`, from the Renault DDT2000 database of February 2021; later models are not included),
"Torque connected" binary sensor, diagnostics, custom definitions in
`/config/torque_sensor_definitions.yaml`.

**Install**: HACS → Custom repositories → `https://github.com/Marlboro62/Home-Assistant-Torque-OBDII-2027`
(category *Integration*), install, restart. Enable beta versions for pre-releases.

**Setup**: add the *Torque OBD-II* integration, use the exact Torque profile name as vehicle
name. At the end of the setup, Home Assistant shows the address to enter in Torque Pro
(`https://<your-ha>/api/webhook/<random-id>`); it is also available later in the vehicle options
(**Address to enter in Torque Pro**). In Torque Pro → Settings → Data Logging & Upload set the web
server URL to that address and leave the email empty. Keep it private: it acts as a key.

**Upgrading from 2027.1.x**: the old unauthenticated `/api/torque-<vehicle-name>` address is gone.
Each vehicle gets its private address automatically and a warning appears in **Settings → Repairs**:
open the vehicle options → **Address to enter in Torque Pro** and copy it into Torque Pro.

**Upload error when Torque starts, behind a reverse proxy**: Torque sends the names of all PIDs in
one GET request whose URL can exceed 8 KB. nginx (Nginx Proxy Manager, SWAG…) rejects it with
`414 Request-URI Too Large`, so the names never reach Home Assistant and custom PIDs sharing a
request are not split (log message `reçu N fois mais 0 nom(s) connu(s)`). Add
`large_client_header_buffers 4 32k;` to the `http` block (Nginx Proxy Manager:
`/data/nginx/custom/http.conf`) and reload nginx.

---

## Crédits
- Base : [JOHLC/Home-Assistant-Torque-OBDII](https://github.com/JOHLC/Home-Assistant-Torque-OBDII)
- Torque Pro : Ian Hawkins

## Licence
MIT — voir [`LICENSE`](LICENSE) (licence du projet d'origine conservée, © JOHLC).

## Nom du projet et forks

**Torque OBD-II 2027** est maintenu par [Marlboro62](https://github.com/Marlboro62) dans ce dépôt,
qui est la seule source officielle de l'intégration (releases, HACS, support).

La licence MIT autorise à copier, modifier et redistribuer le code. Si vous publiez une version modifiée :

- gardez les mentions de copyright du fichier [`LICENSE`](LICENSE) (© JOHLC et © Marlboro62) ;
- **donnez-lui un autre nom** et un autre domaine d'intégration (`torque_obd` est celui de ce dépôt),
  pour que personne ne confonde les deux projets ni n'installe l'une à la place de l'autre ;
- ne la présentez pas comme la version officielle et n'orientez pas vers ce dépôt les demandes
  de support qui concernent votre version.

Une correction ou une amélioration ? Les **pull requests** et les **issues** sont les bienvenues ici :
elles profitent à tous les utilisateurs.
