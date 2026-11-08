# ✉️ GLPI Notification Templates

![Aperçu du projet glpi-notification-templates](docs/banner.png)

> Modèles d'emails HTML modernes et responsives pour les **notifications de tickets GLPI** — thème sombre, prêts à l'emploi, un modèle par action (ouverture, mise à jour, fermeture, suppression).

Ce projet fournit des **gabarits HTML** soignés pour remplacer les notifications email par défaut de GLPI. Chaque modèle utilise le système de **balises GLPI** (`##ticket.title##`, `##FOREACHfollowups##`, etc.) et est conçu selon les contraintes réelles de l'email HTML (mise en page en tableaux, styles *inline*) pour un rendu fiable sur la majorité des clients de messagerie, y compris Outlook.

## 🖼️ Aperçu

![Aperçu d'une notification GLPI](assets/preview.png)

*Exemple de rendu du modèle « Mise à jour » avec des données de démonstration.*

## ✨ Caractéristiques

- 🎨 **Design sombre et moderne** : carte arrondie, badge de statut, grille d'informations, bouton d'action.
- 📱 **Compatible email** : mise en page en `<table>` et styles `inline` (la méthode fiable pour Outlook, Gmail, etc.).
- 🔁 **Boucle de suivis** : affichage dynamique des suivis du ticket via `##FOREACHfollowups##`.
- 🧩 **4 modèles** prêts à l'emploi, un par action sur un ticket.
- 🏷️ **Personnalisable** : logo et nom d'entreprise à remplacer en quelques secondes.

## 📂 Les modèles

| Fichier | Action GLPI | Particularités |
|---------|-------------|----------------|
| [`templates/ouverture.html`](templates/ouverture.html) | Création d'un ticket | Demandeur, technicien, date d'ouverture, bouton « Voir le ticket » |
| [`templates/maj.html`](templates/maj.html) | Mise à jour d'un ticket | Idem + boucle des suivis |
| [`templates/fermeture.html`](templates/fermeture.html) | Clôture d'un ticket | Date de fermeture, dernier intervenant |
| [`templates/suppression.html`](templates/suppression.html) | Suppression d'un ticket | Indicateur de suppression, dernier intervenant |

## ✅ Prérequis

- Un accès **GLPI** avec les droits **Super-Admin**.
- Des notions de **HTML / CSS** pour personnaliser les modèles.

## 🚀 Installation dans GLPI

### 1. Personnaliser le modèle

Avant de l'intégrer, ouvrez le fichier `.html` voulu et remplacez :

- l'URL du **logo** (balise `<img src="...">`) par celle de votre entreprise ;
- la mention **« Votre Entreprise »** par le nom de votre organisation.

### 2. Créer le modèle de notification

1. Connectez-vous à GLPI.
2. Allez dans **Configuration > Notifications > Modèles de notifications**.
3. Cliquez sur **Ajouter** (ou sélectionnez un modèle existant pour le modifier).
4. Donnez-lui un nom explicite (ex. « Ticket - Mise à jour »).

### 3. Renseigner le contenu

1. Dans l'onglet **Traductions**, ajoutez/éditez une traduction et choisissez la langue.
2. Dans le champ **Sujet**, saisissez par exemple : `##ticket.action## ##ticket.title##`
3. Dans le champ **Corps HTML du courriel** :
   - faites un **clic droit** dans la zone de saisie ;
   - choisissez **Code source** ;
   - **collez** le contenu du fichier `.html` correspondant ;
   - validez puis **Sauvegardez**.

### 4. Associer le modèle à une notification

1. Allez dans **Configuration > Notifications > Notifications**.
2. Créez (ou modifiez) la notification correspondant à l'événement voulu (ex. « Mise à jour d'un ticket »).
3. Dans l'onglet **Gabarits**, cliquez sur **Ajouter un gabarit**, sélectionnez votre modèle, puis **Ajoutez**.
4. Si un gabarit par défaut était déjà présent, supprimez-le pour ne garder que le vôtre.

### 5. Tester

Effectuez l'action concernée (ex. une mise à jour de ticket) et vérifiez la bonne réception de l'email ainsi que son rendu.

> 💡 **En cas de souci d'affichage** : vérifiez que l'URL du logo est accessible publiquement et que l'option « notifications par courriel » est bien activée dans GLPI.

## 🏷️ Balises GLPI utilisées

Les modèles s'appuient notamment sur : `##ticket.title##`, `##ticket.description##`, `##ticket.status##`, `##ticket.id##`, `##ticket.authors##`, `##ticket.assigntousers##`, `##ticket.assigntogroups##`, `##ticket.creationdate##`, `##ticket.closedate##`, `##ticket.lastupdater##`, `##ticket.url##`, et la boucle `##FOREACHfollowups## … ##ENDFOREACHfollowups##`.

> La liste complète des balises disponibles s'obtient via le bouton **« Voir la liste des balises disponibles »** dans l'éditeur de traduction de GLPI.

## 📄 Licence

Distribué sous licence **MIT**. Voir [`LICENSE`](LICENSE).

## 👤 Auteur

**Nathan Drancourt** — Administrateur Systèmes & Réseaux
GitHub : [@nathan-drancourt](https://github.com/nathan-drancourt)
