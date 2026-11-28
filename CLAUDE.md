# Consignes pour Claude

## CRM : à tenir à jour

Le CRM d'AToure est la feuille Google **« AToure CRM Contacts »**, dans le Google Drive de Baba. Elle
est alimentée par l'application CRM d'AToure. Onglets : `Contacts`, `Companies`, `Templates` et
`Settings`. Il n'y a pas encore d'onglet pour les deals ni pour les tâches : l'application les crée au
premier enregistrement.

**Consigne de Baba :** dès qu'une information de ce projet le justifie (nouveau contact ou sponsor,
changement de statut, relance à prévoir), mettre le CRM à jour.

- **Avant d'ajouter**, chercher les doublons par nom, entreprise, téléphone et e-mail.
- **Pour écrire**, il faut le connecteur Google Sheets. Google Drive permet seulement de lire et
  d'exporter la feuille. Sans ce connecteur, lister les modifications prévues et demander à Baba.
- **Données personnelles** : ne jamais copier de téléphone ni d'e-mail de contact dans ce dépôt. Ces
  informations restent dans le CRM.
- **Ne rien inventer** : pas de projet, de résultat ou de coordonnée qui ne vienne pas d'une source.

### Conventions des onglets (relevées le 28/11/2026)

| Champ | Valeurs |
|---|---|
| `Contacts.id` | Entier : le plus grand existant + 1 |
| `Companies.id`, `Contacts.companyId` | `co_<nom-en-slug>` |
| `profile` | `individual`, `organization` |
| `listType` | `Client`, `Influencer`, `Partner`, `Vendor` |
| `status` | `New`, `Contacted`, `In talks`, `Partner`, `Archived` |
| `priority` | `High`, `Medium`, `Low` |
| `source` | `Event form`, `Referral`, `Instagram`, `WhatsApp`, `Website`, `LinkedIn`, `Cold outreach`, `Other` |
| `tags`, `links` | Tableau JSON, par exemple `["Tournée 2027"]` |
| `createdAt`, `updatedAt` | ISO 8601 UTC ; `date` au format AAAA-MM-JJ |
| `followUpDate` | Date de la prochaine relance |

Tous les contacts et entreprises liés à ce projet portent l'étiquette **`Tournée 2027`**.

Dans l'application, les deals ont pour types `Brand deal`, `Event`, `Sponsorship`, `Talent booking` et
`Consulting`, et pour étapes `Lead`, `Contacted`, `Proposal sent`, `Negotiation`, `Won` et `Lost`.
