# Approbation de factures — téléchargements

App Windows d'approbation des factures des entrepreneurs de Bonneville. Ce dépôt sert seulement à distribuer l'app : le code source est dans un dépôt privé.

## Télécharger

Va dans [Releases](../../releases/latest) et télécharge `Approbation-win-x64.zip` (`FacturesLFS-win-x64.zip` jusqu'à la version 1.1.1, l'ancien nom de l'app).

## Installer

1. Décompresse le .zip où tu veux. Il n'y a pas besoin d'installer .NET.
2. Double-clique `Approbation.exe` (`FacturesLFS.exe` jusqu'à la version 1.1.1). Windows SmartScreen peut avertir que l'app n'est pas signée : clique « Informations complémentaires », puis « Exécuter quand même ».
3. Prérequis : le runtime Microsoft Edge WebView2, déjà présent dans Windows 11.

## Deux façons de travailler

- **Démonstration (par défaut)** : l'app utilise des données fictives sur le poste seulement. On choisit une personne fictive pour se connecter. Aucun courriel n'est envoyé et rien ne touche Microsoft 365.
- **Site SharePoint de Bonneville** : menu **Configuration → Site SharePoint et connexion**. Il faut l'adresse du site, l'identité de l'app dans Entra ID (locataire, ID d'application, secret client) et le courriel du premier administrateur ; l'administrateur Microsoft 365 de Bonneville les fournit. La connexion se fait alors par courriel et mot de passe :
  - la première fois, l'administrateur choisit son mot de passe ;
  - il donne ensuite les mots de passe temporaires dans **Paramètres → Rôles**.

Les réglages restent sur le poste (`%LOCALAPPDATA%\Approbation` ; l'ancien dossier `%LOCALAPPDATA%\FacturesLFS` y est déplacé au premier démarrage), et le secret y est chiffré par Windows. Le paquet ne contient aucune donnée ni aucun secret.
