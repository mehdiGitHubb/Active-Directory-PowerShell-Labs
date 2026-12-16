# Active Directory & PowerShell – Travaux pratiques AZ-040

## Présentation

Ce dépôt présente mes travaux pratiques réalisés dans le cadre de ma formation à l'administration et à l'automatisation avec PowerShell (AZ-040).

Les exercices sont réalisés dans un environnement virtualisé avec **Oracle VM VirtualBox**, sous **Windows Server 2022**, avec Active Directory Domain Services (AD DS).

L'objectif est de développer des compétences pratiques en administration des systèmes Windows, gestion des identités et automatisation des tâches administratives avec PowerShell.

## Travaux pratiques réalisés

### TP1 – Administration Active Directory avec PowerShell

**10 exercices réalisés :**

1. Installation de Windows Server 2022 dans VirtualBox, déploiement d'Active Directory Domain Services (AD DS) et création des unités organisationnelles (OU).
2. Création manuelle de comptes utilisateurs avec `New-ADUser`.
3. Importation en masse d'utilisateurs depuis un fichier CSV avec `ForEach`, incluant les adresses e-mail.
4. Exploration et découverte de la structure du domaine Active Directory.
5. Filtrage des objets avec `-Filter` (PowerShell) et `-LDAPFilter` (LDAP).
6. Utilisation du pipeline, tri, groupement et exportation des données aux formats CSV et HTML.
7. Modification des attributs standards et des `extensionAttributes`.
8. Gestion du cycle de vie des comptes : désactivation, déplacement, réinitialisation et réactivation.
9. Gestion des groupes Active Directory : portées, ajout de membres et imbrication (*nesting*).
10. Création et gestion de GPO avec PowerShell et configuration d'une tâche planifiée.

**Fichier :** `TP1_Active_Directory_PowerShell.pdf`

### TP2 – PowerShell Scripting

Travaux pratiques consacrés aux fondamentaux et aux mécanismes du scripting PowerShell :

- Déclaration et manipulation des variables.
- Conditions et structures de contrôle.
- Boucles et tableaux.
- Création et utilisation de fonctions.
- Manipulation des chaînes de caractères et des objets.
- Gestion des erreurs avec `Try/Catch`.
- Journalisation des opérations.
- Automatisation de tâches administratives.
- Génération de rapports.

**Fichier :** `TP2_PowerShell_Scripting.pdf`

### Projet final – TECHCORP

Mise en pratique des compétences acquises à travers un projet d'automatisation de l'administration Active Directory pour le service Marketing.

**Réalisations :**

- Création d'une arborescence d'unités organisationnelles : Marketing, Management, CreationContenu et Digital.
- Importation automatisée de 10 utilisateurs depuis un fichier CSV.
- Création de comptes avec génération des identifiants SAM et UPN.
- Création et gestion de groupes de sécurité et affectation des utilisateurs.
- Gestion des erreurs avec `Try/Catch`.
- Journalisation des opérations dans un fichier log.
- Génération automatique d'un rapport HTML présentant les utilisateurs et leurs services.

**Fichier :** `Projet_Final_TECHCORP_Active_Directory.pdf`

## Environnement technique

| Technologie | Utilisation |
|---|---|
| Oracle VM VirtualBox | Virtualisation des machines |
| Windows Server 2022 | Système d'exploitation serveur |
| Active Directory DS | Gestion des identités et des ressources |
| PowerShell | Automatisation et administration |
| PowerShell ISE | Édition et exécution des scripts |
| DNS | Résolution de noms |
| CSV | Importation des utilisateurs |
| HTML | Génération de rapports |

## Compétences développées

- Administration de Windows Server et Active Directory.
- Gestion des utilisateurs, groupes et unités organisationnelles.
- Administration des stratégies de groupe (GPO).
- Automatisation des tâches avec PowerShell.
- Importation et traitement de données CSV.
- Utilisation des filtres PowerShell et LDAP.
- Gestion des erreurs et journalisation.
- Génération de rapports HTML.
- Utilisation d'un environnement virtualisé avec VirtualBox.

## Formation

**AZ-040 – Automatisation de l'administration avec Windows PowerShell**

Travaux pratiques et projet réalisés dans un environnement de laboratoire virtualisé.

---

*Projet pédagogique réalisé dans le cadre de ma formation en systèmes, réseaux et cybersécurité.*
