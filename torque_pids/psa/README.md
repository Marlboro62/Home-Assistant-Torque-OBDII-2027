# PID Torque — PSA (Peugeot / Citroën)

> ⚠️ Formules issues des DID UDS PSA observés sur calculateur moteur EDC17 (header 6A8),
> **non testées sur chaque véhicule**. Toujours comparer les premières valeurs
> (régime, température d'eau) avec le tableau de bord / Mode 01 avant de s'y fier.
> Testé sur Berlingo 2013 1.6d DV6 : eau Mode 01 `0105` = 32°C cohérente,
> huile Mode 01 `015C` répond `415C00` donc -40°C en permanence (voir ci-dessous).

## Quel fichier pour quel moteur ?

| Type | Exemples | Fichiers |
|---|---|---|
| **CAN UDS, diesel DV6 EDC17** (≈ 2010 →) | Berlingo II 1.6 e-HDi, Partner II, 308 I/II 1.6 HDi/e-HDi, C3/C4 Picasso DV6 | `PSA_1_CAN_commun_EDC17` + `PSA_2_CAN_diesel_DV6_EDC17` |

Pour savoir quel calculateur équipe la voiture : DiagBox → identification du calculateur
moteur (EDC17C10, EDC17C60, SID807...). En ELM327 : `ATSP6` + `ATH6A8` doit répondre.

## Contenu

- **CAN commun EDC17** : régime, vitesse, températures eau / huile / air suralimentation /
  carburant (formule Kelvin `((A*256+B)-2731)/10`), tension calculateur, pression
  atmosphérique, kilométrage, pédale, couples
- **CAN diesel DV6** : pression rail mesurée, pression turbo mesurée/consigne, débits d'air
  mesuré/consigne, position turbo, températures échappement, pression huile

## ⚠️ Le piège -40°C (k5c)

Sur DV6 EDC17, le PID standard `015C` (huile) et `0142` (tension) répondent `00` :
- `015C` → `415C00` → **-40°C** affiché dans Torque/HA
- `0142` → `414200` → **0 V** affiché

Ce n'est ni la formule ni la sonde : le calculateur n'alimente pas ces PID génériques.
Utiliser à la place les PID personnalisés `22D47D` (huile) et `22D422` (tension) de ce dossier,
et masquer les capteurs `k5c` / `k42` dans Home Assistant (voir `PSA_0_A_EFFACER_k5c.txt`).

## Installation

1. Copier le CSV dans *Téléchargements* sur le téléphone
2. Torque → Réglages → *Gérer les PIDs/Sondes supplémentaires* → ⋮ → *Importer*
3. Cocher les PID voulus dans *Enregistrement et envoi de données → Sélectionner quoi surveiller*
4. Copier le contenu de `torque_sensor_definitions_psa.yaml` dans
   `/config/torque_sensor_definitions.yaml`, puis redémarrer Home Assistant
