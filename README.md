# Système de sécurisation des motos par démarrage biométrique

Projet de **Génie Logiciel** réalisé dans le cadre de la formation **ENSGMM 2** (UNSTIM Abomey — Année académique 2026–2027), suite à l'appel de la présidente des étudiants visant à renforcer la sécurité des motos par un contrôle de démarrage biométrique.

- **Auteur** : KPOKOUTA Kocou Abel
- **Enseignant** : M. CAPO CHICHI Gilbert Médard Coffi
- **Format du rapport** : Rédaction intégrale en **LaTeX** (`.tex` / `.pdf`)

## Accès aux diagrammes UML (Lucidchart)

| N° | Diagramme UML | Lien d'accès (lecture & commentaires) |
| :-: | :--- | :--- |
| 1 | Diagramme de cas d'utilisation | [Ouvrir sur Lucidchart](https://lucid.app/lucidchart/f55f80df-cee0-4064-b098-a8996afc67cf/edit?viewport_loc=-1381%2C-707%2C5120%2C2208%2Cp1&invitationId=inv_dcead334-cee3-4d9a-b21a-e75304795e70) |
| 2 | Diagramme de classes | [Ouvrir sur Lucidchart](https://lucid.app/lucidchart/f55f80df-cee0-4064-b098-a8996afc67cf/edit?viewport_loc=-1282%2C-626%2C3840%2C1656%2Cl7.PuUgMo2rZ&invitationId=inv_dcead334-cee3-4d9a-b21a-e75304795e70) |
| 3 | Diagramme d'activités | [Ouvrir sur Lucidchart](https://lucid.app/lucidchart/17205204-f60a-4935-ad47-bc5a67fd6ecd/edit?viewport_loc=-1375%2C7%2C4614%2C1990%2Cp2&invitationId=inv_99ef4204-178d-41ca-8cf0-84ed582f846d) |
| 4 | Diagramme de séquence | [Ouvrir sur Lucidchart](https://lucid.app/lucidchart/17205204-f60a-4935-ad47-bc5a67fd6ecd/edit?viewport_loc=-801%2C-160%2C4496%2C1939%2CtJ~PdZNHmcjz&invitationId=inv_99ef4204-178d-41ca-8cf0-84ed582f846d) |
| 5 | Diagramme de composants | [Ouvrir sur Lucidchart](https://lucid.app/lucidchart/2909d17b-942d-4ae4-8ea2-35d7306a2e1d/edit?viewport_loc=-193%2C368%2C2140%2C923%2Cp1&invitationId=inv_fc1b0cb6-9e47-42b1-a5e6-b5aacf44f800) |

## Acteurs du système

### Acteurs humains (principaux)
- **Utilisateur autorisé** : toute personne dont l'empreinte a été enregistrée par le propriétaire ; il peut s'authentifier (biométrie ou code PIN de secours) afin de démarrer la moto.
- **Propriétaire** *(hérite d'Utilisateur autorisé)* : dispose du droit de démarrage ainsi que des privilèges d'administration (enregistrer une empreinte, révoquer un accès, consulter l'historique des accès, désactiver l'alerte antivol).

### Acteurs matériels externes (secondaires — `«système»`)
- **Capteur biométrique** : capture l'empreinte digitale et extrait le gabarit numérique.
- **Relais d'allumage (Circuit moto)** : active ou coupe physiquement le circuit de démarrage de la moto.
- **Module d'alerte (Alarme / GSM)** : déclenche la sirène antivol et envoie un SMS d'alerte après 3 tentatives d'authentification échouées consécutives.

## Démarche du projet

1. **Étape 1** : Dégagement des mots-clés et formulation du thème
2. **Étape 2** : Analyse et identification des besoins
3. **Étape 3** : Étude de faisabilité
4. **Étape 4** : Développement et modélisation UML du système

## Structure du dépôt

- `rapport/` : code source LaTeX (`.tex`) et rapport final compilé (`.pdf`)
- `diagrammes/` : exports vectoriels (`.pdf`) et aperçus (`.png`) des 5 diagrammes UML

## Exercice bonus

**Énoncé :** Une formule chambre d'hôtel + petit déjeuner coûte **160 €** au total. Le petit déjeuner coûte **120 € de moins** que la chambre. Calculer le prix unitaire de chaque composant.

**Résolution :**
Soient :
- $x$ le prix unitaire de la chambre d'hôtel,
- $y$ le prix unitaire du petit déjeuner.

On obtient le système d'équations suivant :

$$\begin{cases} x + y = 160 \\ y = x - 120 \end{cases}$$

En remplaçant $y$ dans la première équation :

$$x + (x - 120) = 160 \implies 2x = 280 \implies x = 140\text{ €}$$

On en déduit :

$$y = 140 - 120 = 20\text{ €}$$

**Conclusion :**
- **Prix de la chambre d'hôtel** : **140 €**
- **Prix du petit déjeuner** : **20 €**
- *Vérification* : $140 + 20 = 160\text{ €}$ et $140 - 20 = 120\text{ €}$.