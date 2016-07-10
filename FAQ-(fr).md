**Question** Pourquoi le daemon Twitter est sur l'API et pas sur la Web App ?

**Réponse** Le daemon 'suit' des utilisateurs de Twitter. Lorsque ces derniers tweetent un message, le daemon envoi ces messages à la Web App, par Websockets. donc C'est pour centraliser l'émission des Websockets sur l'API.

***

**Question** Pourquoi les commandes vocales disponibles pour SARAH ne sont-elles pas dynamiques ?

**Réponse** La récupération dynamique de la liste des commandes obligerait le serveur SARAH à parser les fichiers XML de commandes vocales. Pour des raisons de performance, ce n'est pas implémenté.

***