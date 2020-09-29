# Introduction

La plateforme envoie des mail automatiquement par le protocole SMTP. Un système de MailMessage permet de personnaliser les mails en fonction du client.

**Classes importantes**: 
 - `MailMessage` : Stocke le message pour chaque locale d'un mail donné, avec des paramètres à modifier
 - `MailService` : Gère les mails (configuration / construction / envoi)

# MailMessage

Pour chaque type de mail à envoyé. La classe `MailMessage` permet de définir le message du mail pour chaque locale.

Pour chaque message, la table `MailMessageHTML` doit être remplie avec un message HTML pour chaque language supporté par la plateforme.


Le message peut contenir des paramètres qui seront remplacés lors de la construction du mail par la plateforme.Les paramètre sont entre accolades.  
**Exemple** : Bonjour {userName}, votre compte a bien été créé !