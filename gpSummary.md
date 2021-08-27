# Rapports personnels : 

## Degives Florian

Malgré le problème de host avec les sockets, je suis fier de ce travail, tout est fonctionnel en local, autant l’interface web que le jeu en lui-même.
La seconde session nous a permis de terminer ce projet, d’y ajouter les dernières fonctionnalités, je trouve juste ça plutôt dommage que host les sockets ai été un si long problème, auquel nous n’avons pas trouvé de solution.

Au niveau du travail en groupe, celui-ci s’est bien passé, juste quelques problèmes comme se focaliser sur des US non primordiales, ou le fait de coder des parties déjà faites, ont amenés à des pertes de temps.

Le langage React était plaisant à apprendre, celui-ci est assez complet et permet de faire énormément de choses de manière simplifiée. Au niveau de Node js, celui-ci a été plus difficile pour moi car le coté backend est celui qui me donne le plus de mal. 

Ce travail m’a appris à apprendre de manière autonome, de rechercher de manière précise des solutions à des problèmes et d’avancer de son coté tout en ayant un esprit de groupe. Celui-ci a été utile au niveau de ma formation sachant que mon travail futur se situe au niveau d'une petite équipe. 

## Andréas Bombaert

### Pour juin :
Dans ce projet j’ai réalisé la majeure partie du backend, à savoir : -Toutes les requêtes mysql du backend excepté celles pour la création de compte et la connexion -La connexion entre le frontend ReactJs et le server Node.js -La création de la base de données dans un premier temps hébergée sur un site gratuit (https://www.freemysqlhosting.net) -La migration de la base de données sur mon vps fournit par l’école, le paramétrage de celle-ci avec des utilisateurs adaptés ainsi que la sécurisation avec fail2ban et ufw J’ai également réalisé la première version de l’affichage des parties dans la page d’accueil, ainsi que la gestion des lobby (création, fonctions pour rejoindre, etc…), ceux-ci ayant été modifié après par Cédric pour les rendre plus dynamiques avec socket.io. J’ai réalisé l’US personnelle dont j’avais la charge, à savoir les statistiques sur le profil du joueur. J’ai aussi épaulé les autres quand ils avaient des problèmes ou je pouvais apporter mon aide. En dehors de la partie programmation j’ai réalisé la documentation de l’API sur SwaggerHub ainsi que quelques rapports sur le wiki de notre repository GitHub

### Pour la seconde session :
J’ai passé tout le temps que j’ai travaillé sur ce projet pour la seconde session à tenter de déployer le site de manière à faire fonctionner les sockets mais sans succès.
J’ai tout d’abord tenté sur Heroku mais lors du déploiement les ports se modifiaient de manière aléatoire, rendant l’utilisation du site impossible et cela ne convenait donc pas à nos besoins.
Après de nombreux essais sur Heroku j’ai ensuite déployé le site sur mon VPS avec Nginx et donc rendu le frontend et le backend disponible depuis internet. Malgré avoir passé des heures à essayer de modifier les configurations des sockets dans tous les fichiers ou ils apparaissent je n’ai pas réussi à trouver de solution fonctionnelle. J’ai tenté les solutions qui m’ont été proposées sur le discord du cours et sur différents forum liés à cette technologie mais rien n’y a fait.
En ce qui concerne le temps passé sur le projet j’ai encodé plus ou moins 130h sur Clockify. J’ai passé énormément de temps sur le déploiement à cause des bugs de sockets.io et ce temps aurait pu être réduit si j’avais trouvé la solution mais nous avions absolument besoin que le site soit déployé. J’aurais également pu consacrer plus de temps au début du deuxième quadrimestre mais comme vous le savez déjà ça n’a pas été une année facile au niveau de la motivation. 

En conclusion de ce projet je suis tout de même fier car j’ai appris à utiliser toutes les technologies dont nous nous sommes servi et je me sens beaucoup plus à l’aise qu’au début du projet, et même si le site n’est pas entièrement fonctionnel à cause d’une technologie que nous avons utilisé je me sens apte à créer un site fonctionnel avec ce que j’ai appris.


## De Dryver Cédric


Dans ce projet, j'ai fais toute la partie mécanique du jeu, afin que les règles que nous avions définis puissent être appliqués et qu'il soit possible de jouer concrètement au jeu du président, j'ai donc essentiellement travailler sur le game.js, ainsi que dans le server.js au niveau du backend afin de traiter les réponses sockets. Le code game.js marche très bien localement, malgré quelques bugs par ci par la mais cela reste jouable sauf dans certains cas spécifique.
Malheureusement, je suis déçu que la partie ou j'ai donné tant d'effort ne fonctionne pas en ligne car, cela étant dis plus tôt, nous avons rencontrer des problèmes avec socket.io lors du déploiement en ligne. J'ai essayer d'aider au maximum mes 2 collaborateurs qui travaillaient dessus, mais le problème persiste.
En conclusion, j'ai beaucoup appris pendant ce projet, j'ai appris a mieux maitriser le Javascript, ainsi que le fonctionnement backend / frontend, j'ai aussi amélioré mes connaissances pour ReactJS et socketIO ainsi que NodeJs, que j'utiliserais sûrement pour mes prochains projets en développement Web.


PS : Désolé pour le retard pour la rédaction de mon rapport personnel , il me semblait que j'avais jusqu'au soir et non pas jusqu'a 18h...