Les données sont stockées dans une Firebase RealTime Database et sont présentées et disponibles sous le format JSON.

Au démarrage, l'application regarde si il existe déjà une base de données locale correspondante à l'application, 
- Si elle est inexistante, l'application va récupérer les données distantes grâce à librairie de Firebase. Après avoir récupéré ces données, elle va créer une base de donnée locale grâce à Realm pour pouvoir utiliser l'application hors ligne.
- Si une base de données locale existe déjà, l'application va comparer les versions, si la version distante est plus récente que la version locale, alors la base de données locale est supprimée puis recrée avec les données à jour.

L'application est utilisable hors connexion si elle contient des données locales. Au démarrage l'application teste si l'appareil est connecté à internet
- Si il est connecté, l'application va exécuter les instructions ci dessus.
- Si il n'est pas connecté et qu'il n'existe pas de données locales, un message indique à l'utilisateur de redémarrer l'application après s'être connecté à internet
- Si il n'est pas connecté mais qu'il existe des données locales, un message avertit l'utilisateur que les données présentes ne sont peut être pas à jour.

