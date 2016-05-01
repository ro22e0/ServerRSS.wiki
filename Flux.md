#Flux

##Création d'un flux

Le chemin de création d'un flux est `/feeds/create`.

La requête `POST` doit contenir un JSON de la forme :
```JSON
{
  "url": "http://rss.lefigaro.fr/lefigaro/laune"
}
```

En cas de succès, le client reçoit un JSON avec le flux créé :
```json
{
  "id": 2,
  "title": "Le Figaro : A la Une",
  "description": "A la Une : Retrouvez toute l'actualité en France, à l'international, l'actualité économique et politique avec Le Figaro",
  "author": null,
  "link": "http://www.lefigaro.fr",
  "uri": null,
  "imageUrl": "http://www.lefigaro.fr/rss/img/logo_figaro.gif",
  "language": "fr",
  "copyright": "Droits de reproduction et de diffusion réservés lefigaro.fr",
  "pubDate": 1460736781000,
  "lastBuildDate": null,
  "docs": null,
  "managingEditor": null,
  "webMaster": null,
  "category": null,
  "generator": null
}
```

En cas d'erreur, un JSON avec les erreurs est envoyé :
```json
{
  "error" : "message"
}
```

##Récupération des flux

La récupération des flux se fait par une requête `GET` sur le chemin `/feeds`.

En cas de succès, le client reçoit un JSON avec le flux créé :
```json
{
  [
  {
  "id": 1,
  "title": "jeuxvideo.com",
  "description": "\n            La Référence de Jeux Vidéo PC et Consoles\n        ",
  "author": "cedrix@jeuxvideo.com (Cédric Page)",
  "link": "http://www.jeuxvideo.com/",
  "uri": null,
  "imageUrl": null,
  "language": "fr-fr",
  "copyright": "\n            Copyright 1997-2016 L'Odyssee Interactive jeuxvideo.com SAS\n        ",
  "pubDate": 1462064466000,
  "lastBuildDate": null,
  "docs": "http://backend.userland.com/rss",
  "managingEditor": "cedrix@jeuxvideo.com (Cédric Page)",
  "webMaster": null,
  "category": "Jeux Video",
  "generator": null
  },
  {
  "id": 2,
  "title": "Le Figaro : A la Une",
  "description": "A la Une : Retrouvez toute l'actualité en France, à l'international, l'actualité économique et politique avec Le Figaro",
  "author": null,
  "link": "http://www.lefigaro.fr",
  "uri": null,
  "imageUrl": "http://www.lefigaro.fr/rss/img/logo_figaro.gif",
  "language": "fr",
  "copyright": "Droits de reproduction et de diffusion réservés lefigaro.fr",
  "pubDate": 1460736781000,
  "lastBuildDate": null,
  "docs": null,
  "managingEditor": null,
  "webMaster": null,
  "category": null,
  "generator": null
  }
  ]
}
```

## Abonnement à un flux

L'abonnement à un flux se fait par une requête `POST` sur le chemin `/feeds/subscribe`.

La requête doit contenir un JSON au format :
```json
{
  "id": 1
}
```

En cas de succès, la réponse au format JSON sera :
```json
{
    "id": 2,
  "title": "Le Figaro : A la Une",
  "description": "A la Une : Retrouvez toute l'actualité en France, à l'international, l'actualité économique et politique avec Le Figaro",
  "author": null,
  "link": "http://www.lefigaro.fr",
  "uri": null,
  "imageUrl": "http://www.lefigaro.fr/rss/img/logo_figaro.gif",
  "language": "fr",
  "copyright": "Droits de reproduction et de diffusion réservés lefigaro.fr",
  "pubDate": 1460736781000,
  "lastBuildDate": null,
  "docs": null,
  "managingEditor": null,
  "webMaster": null,
  "category": null,
  "generator": null
}
```

En cas d'erreur, la réponse sera :
```json
{
  "error": "message"
}
```

## Désabonnement à un flux

Le désabonnement à un flux se fait par une requête `DELETE` sur le chemin `/feeds/unsubscribe`.

La requête doit contenir un JSON au format :
```json
{
  "id": 1
}
```

En cas de succès, la réponse au format JSON sera :
```json
{
  "status": "message"
}
```

En cas d'erreur, la réponse sera :
```json
{
  "error": "message"
}
```

## Articles d'un flux

Afin de récupérer les articles d'un flux, il faut effectuer une requête `GET` sur le chemin `/feeds/{feedId}/items`

En cas de succès, la réponse au format JSON sera :
```json
{
  [
  {
    "title": "Viol présumé: la plainte contre Édouard Louis est jugée irrecevable",
    "link": "http://rss.lefigaro.fr/~r/lefigaro/laune/~3/UnCJT3Etq-o/story01.htm",
    "uri": "http://www.lefigaro.fr/actualite-france/2016/04/15/01016-20160415ARTFIG00261-viol-presume-la-plainte-contre-edouard-louis-est-jugee-irrecevable.php",
    "description": "Le plaignant mystère s'était reconnu dans l'histoire du viol raconté par l'auteur et s'estimait identifiable. Pour le tribunal, rien ne permet de prouver que l'homme est le personnage du roman.<br clear='all'/><br/><br/><a href=\"http://rc.feedsportal.com/r/247398085390/u/49/f/438190/c/32266/s/4ef7c601/sc/23/rc/1/rc.htm\" rel=\"nofollow\"><img src=\"http://rc.feedsportal.com/r/247398085390/u/49/f/438190/c/32266/s/4ef7c601/sc/23/rc/1/rc.img\" border=\"0\"/></a><br/><br/><a href=\"http://rc.feedsportal.com/r/247398085390/u/49/f/438190/c/32266/s/4ef7c601/sc/23/rc/2/rc.htm\" rel=\"nofollow\"><img src=\"http://rc.feedsportal.com/r/247398085390/u/49/f/438190/c/32266/s/4ef7c601/sc/23/rc/2/rc.img\" border=\"0\"/></a><br/><br/><a href=\"http://rc.feedsportal.com/r/247398085390/u/49/f/438190/c/32266/s/4ef7c601/sc/23/rc/3/rc.htm\" rel=\"nofollow\"><img src=\"http://rc.feedsportal.com/r/247398085390/u/49/f/438190/c/32266/s/4ef7c601/sc/23/rc/3/rc.img\" border=\"0\"/></a><br/><br/><a href=\"http://da.feedsportal.com/r/247398085390/u/49/f/438190/c/32266/s/4ef7c601/sc/23/a2.htm\"><img src=\"http://da.feedsportal.com/r/247398085390/u/49/f/438190/c/32266/s/4ef7c601/sc/23/a2.img\" border=\"0\"/></a><img width=\"1\" height=\"1\" src=\"http://pi.feedsportal.com/r/247398085390/u/49/f/438190/c/32266/s/4ef7c601/sc/23/a2t.img\" border=\"0\"/><img width='1' height='1' src='http://feeds.lefigaro.fr/c/32266/f/438190/s/4ef7c601/sc/23/mf.gif' border='0'/><div class=\"feedflare\">\n<a href=\"http://rss.lefigaro.fr/~ff/lefigaro/laune?a=UnCJT3Etq-o:ooPWo54jzoE:qj6IDK7rITs\"><img src=\"http://feeds.feedburner.com/~ff/lefigaro/laune?d=qj6IDK7rITs\" border=\"0\"></img></a> <a href=\"http://rss.lefigaro.fr/~ff/lefigaro/laune?a=UnCJT3Etq-o:ooPWo54jzoE:yIl2AUoC8zA\"><img src=\"http://feeds.feedburner.com/~ff/lefigaro/laune?d=yIl2AUoC8zA\" border=\"0\"></img></a> <a href=\"http://rss.lefigaro.fr/~ff/lefigaro/laune?a=UnCJT3Etq-o:ooPWo54jzoE:3vssn5KQwAQ\"><img src=\"http://feeds.feedburner.com/~ff/lefigaro/laune?d=3vssn5KQwAQ\" border=\"0\"></img></a> <a href=\"http://rss.lefigaro.fr/~ff/lefigaro/laune?a=UnCJT3Etq-o:ooPWo54jzoE:rfYFGETz4uk\"><img src=\"http://feeds.feedburner.com/~ff/lefigaro/laune?d=rfYFGETz4uk\" border=\"0\"></img></a> <a href=\"http://rss.lefigaro.fr/~ff/lefigaro/laune?a=UnCJT3Etq-o:ooPWo54jzoE:k6bjsx_nfNI\"><img src=\"http://feeds.feedburner.com/~ff/lefigaro/laune?d=k6bjsx_nfNI\" border=\"0\"></img></a> <a href=\"http://rss.lefigaro.fr/~ff/lefigaro/laune?a=UnCJT3Etq-o:ooPWo54jzoE:V_sGLiPBpWU\"><img src=\"http://feeds.feedburner.com/~ff/lefigaro/laune?i=UnCJT3Etq-o:ooPWo54jzoE:V_sGLiPBpWU\" border=\"0\"></img></a> <a href=\"http://rss.lefigaro.fr/~ff/lefigaro/laune?a=UnCJT3Etq-o:ooPWo54jzoE:dnMXMwOfBR0\"><img src=\"http://feeds.feedburner.com/~ff/lefigaro/laune?d=dnMXMwOfBR0\" border=\"0\"></img></a>\n</div><img src=\"http://feeds.feedburner.com/~r/lefigaro/laune/~4/UnCJT3Etq-o\" height=\"1\" width=\"1\" alt=\"\"/>",
    "source": "http://www.lefigaro.fr",
    "category": "France",
    "comments": null,
    "author": "",
    "pubDate": 1460732710000
  },
  {
    "title": "Agnès Saal condamnée pour ses frais de taxi au centre Pompidou",
    "link": "http://rss.lefigaro.fr/~r/lefigaro/laune/~3/QpdRZ5HwrXI/story01.htm",
    "uri": "http://www.lefigaro.fr/medias/2016/04/15/20004-20160415ARTFIG00254-agnes-saal-condamnee-pour-ses-frais-de-taxi-au-centre-pompidou.php",
    "description": "<strong>VIDÉO</strong> - Déjà condamnée lundi pour ses factures de taxi quand elle était à la tête de l'INA, Agnès Saal a écopé vendredi à Paris d'une peine de trois mois de prison avec sursis et de 3000 euros d'amende pour les mêmes faits lorsqu'elle dirigeait le Centre Pompidou.<br clear='all'/><br/><br/><a href=\"http://rc.feedsportal.com/r/247398085389/u/49/f/438190/c/32266/s/4ef7c5fd/sc/3/rc/1/rc.htm\" rel=\"nofollow\"><img src=\"http://rc.feedsportal.com/r/247398085389/u/49/f/438190/c/32266/s/4ef7c5fd/sc/3/rc/1/rc.img\" border=\"0\"/></a><br/><br/><a href=\"http://rc.feedsportal.com/r/247398085389/u/49/f/438190/c/32266/s/4ef7c5fd/sc/3/rc/2/rc.htm\" rel=\"nofollow\"><img src=\"http://rc.feedsportal.com/r/247398085389/u/49/f/438190/c/32266/s/4ef7c5fd/sc/3/rc/2/rc.img\" border=\"0\"/></a><br/><br/><a href=\"http://rc.feedsportal.com/r/247398085389/u/49/f/438190/c/32266/s/4ef7c5fd/sc/3/rc/3/rc.htm\" rel=\"nofollow\"><img src=\"http://rc.feedsportal.com/r/247398085389/u/49/f/438190/c/32266/s/4ef7c5fd/sc/3/rc/3/rc.img\" border=\"0\"/></a><br/><br/><a href=\"http://da.feedsportal.com/r/247398085389/u/49/f/438190/c/32266/s/4ef7c5fd/sc/3/a2.htm\"><img src=\"http://da.feedsportal.com/r/247398085389/u/49/f/438190/c/32266/s/4ef7c5fd/sc/3/a2.img\" border=\"0\"/></a><img width=\"1\" height=\"1\" src=\"http://pi.feedsportal.com/r/247398085389/u/49/f/438190/c/32266/s/4ef7c5fd/sc/3/a2t.img\" border=\"0\"/><img width='1' height='1' src='http://feeds.lefigaro.fr/c/32266/f/438190/s/4ef7c5fd/sc/3/mf.gif' border='0'/><div class=\"feedflare\">\n<a href=\"http://rss.lefigaro.fr/~ff/lefigaro/laune?a=QpdRZ5HwrXI:Bge6yiSNlbo:qj6IDK7rITs\"><img src=\"http://feeds.feedburner.com/~ff/lefigaro/laune?d=qj6IDK7rITs\" border=\"0\"></img></a> <a href=\"http://rss.lefigaro.fr/~ff/lefigaro/laune?a=QpdRZ5HwrXI:Bge6yiSNlbo:yIl2AUoC8zA\"><img src=\"http://feeds.feedburner.com/~ff/lefigaro/laune?d=yIl2AUoC8zA\" border=\"0\"></img></a> <a href=\"http://rss.lefigaro.fr/~ff/lefigaro/laune?a=QpdRZ5HwrXI:Bge6yiSNlbo:3vssn5KQwAQ\"><img src=\"http://feeds.feedburner.com/~ff/lefigaro/laune?d=3vssn5KQwAQ\" border=\"0\"></img></a> <a href=\"http://rss.lefigaro.fr/~ff/lefigaro/laune?a=QpdRZ5HwrXI:Bge6yiSNlbo:rfYFGETz4uk\"><img src=\"http://feeds.feedburner.com/~ff/lefigaro/laune?d=rfYFGETz4uk\" border=\"0\"></img></a> <a href=\"http://rss.lefigaro.fr/~ff/lefigaro/laune?a=QpdRZ5HwrXI:Bge6yiSNlbo:k6bjsx_nfNI\"><img src=\"http://feeds.feedburner.com/~ff/lefigaro/laune?d=k6bjsx_nfNI\" border=\"0\"></img></a> <a href=\"http://rss.lefigaro.fr/~ff/lefigaro/laune?a=QpdRZ5HwrXI:Bge6yiSNlbo:V_sGLiPBpWU\"><img src=\"http://feeds.feedburner.com/~ff/lefigaro/laune?i=QpdRZ5HwrXI:Bge6yiSNlbo:V_sGLiPBpWU\" border=\"0\"></img></a> <a href=\"http://rss.lefigaro.fr/~ff/lefigaro/laune?a=QpdRZ5HwrXI:Bge6yiSNlbo:dnMXMwOfBR0\"><img src=\"http://feeds.feedburner.com/~ff/lefigaro/laune?d=dnMXMwOfBR0\" border=\"0\"></img></a>\n</div><img src=\"http://feeds.feedburner.com/~r/lefigaro/laune/~4/QpdRZ5HwrXI\" height=\"1\" width=\"1\" alt=\"\"/>",
    "source": "http://www.lefigaro.fr",
    "category": "Médias & Publicité",
    "comments": null,
    "author": "",
    "pubDate": 1460732445000
  },
  {
    "title": "Corinne Lepage: «Chaque Etat a le pouvoir d'interdire ou d'autoriser la culture d'OGM»",
    "link": "http://rss.lefigaro.fr/~r/lefigaro/laune/~3/-fybzz8GDOg/story01.htm",
    "uri": "http://www.lefigaro.fr/sciences/2016/04/15/01008-20160415ARTFIG00253-corinne-lepage-chaque-etat-a-le-pouvoir-d-interdire-ou-d-autoriser-la-culture-d-ogm.php",
    "description": "Ancienne ministre de l'Environnement, Corinne Lepage est avocate et présidente du parti Le Rassemblement citoyen - Cap21.<br clear='all'/><br/><br/><a href=\"http://rc.feedsportal.com/r/247398089643/u/49/f/438190/c/32266/s/4ef8258b/sc/3/rc/1/rc.htm\" rel=\"nofollow\"><img src=\"http://rc.feedsportal.com/r/247398089643/u/49/f/438190/c/32266/s/4ef8258b/sc/3/rc/1/rc.img\" border=\"0\"/></a><br/><br/><a href=\"http://rc.feedsportal.com/r/247398089643/u/49/f/438190/c/32266/s/4ef8258b/sc/3/rc/2/rc.htm\" rel=\"nofollow\"><img src=\"http://rc.feedsportal.com/r/247398089643/u/49/f/438190/c/32266/s/4ef8258b/sc/3/rc/2/rc.img\" border=\"0\"/></a><br/><br/><a href=\"http://rc.feedsportal.com/r/247398089643/u/49/f/438190/c/32266/s/4ef8258b/sc/3/rc/3/rc.htm\" rel=\"nofollow\"><img src=\"http://rc.feedsportal.com/r/247398089643/u/49/f/438190/c/32266/s/4ef8258b/sc/3/rc/3/rc.img\" border=\"0\"/></a><br/><br/><a href=\"http://da.feedsportal.com/r/247398089643/u/49/f/438190/c/32266/s/4ef8258b/sc/3/a2.htm\"><img src=\"http://da.feedsportal.com/r/247398089643/u/49/f/438190/c/32266/s/4ef8258b/sc/3/a2.img\" border=\"0\"/></a><img width=\"1\" height=\"1\" src=\"http://pi.feedsportal.com/r/247398089643/u/49/f/438190/c/32266/s/4ef8258b/sc/3/a2t.img\" border=\"0\"/><img width='1' height='1' src='http://feeds.lefigaro.fr/c/32266/f/438190/s/4ef8258b/sc/3/mf.gif' border='0'/><div class=\"feedflare\">\n<a href=\"http://rss.lefigaro.fr/~ff/lefigaro/laune?a=-fybzz8GDOg:Qhjge5BFs3E:qj6IDK7rITs\"><img src=\"http://feeds.feedburner.com/~ff/lefigaro/laune?d=qj6IDK7rITs\" border=\"0\"></img></a> <a href=\"http://rss.lefigaro.fr/~ff/lefigaro/laune?a=-fybzz8GDOg:Qhjge5BFs3E:yIl2AUoC8zA\"><img src=\"http://feeds.feedburner.com/~ff/lefigaro/laune?d=yIl2AUoC8zA\" border=\"0\"></img></a> <a href=\"http://rss.lefigaro.fr/~ff/lefigaro/laune?a=-fybzz8GDOg:Qhjge5BFs3E:3vssn5KQwAQ\"><img src=\"http://feeds.feedburner.com/~ff/lefigaro/laune?d=3vssn5KQwAQ\" border=\"0\"></img></a> <a href=\"http://rss.lefigaro.fr/~ff/lefigaro/laune?a=-fybzz8GDOg:Qhjge5BFs3E:rfYFGETz4uk\"><img src=\"http://feeds.feedburner.com/~ff/lefigaro/laune?d=rfYFGETz4uk\" border=\"0\"></img></a> <a href=\"http://rss.lefigaro.fr/~ff/lefigaro/laune?a=-fybzz8GDOg:Qhjge5BFs3E:k6bjsx_nfNI\"><img src=\"http://feeds.feedburner.com/~ff/lefigaro/laune?d=k6bjsx_nfNI\" border=\"0\"></img></a> <a href=\"http://rss.lefigaro.fr/~ff/lefigaro/laune?a=-fybzz8GDOg:Qhjge5BFs3E:V_sGLiPBpWU\"><img src=\"http://feeds.feedburner.com/~ff/lefigaro/laune?i=-fybzz8GDOg:Qhjge5BFs3E:V_sGLiPBpWU\" border=\"0\"></img></a> <a href=\"http://rss.lefigaro.fr/~ff/lefigaro/laune?a=-fybzz8GDOg:Qhjge5BFs3E:dnMXMwOfBR0\"><img src=\"http://feeds.feedburner.com/~ff/lefigaro/laune?d=dnMXMwOfBR0\" border=\"0\"></img></a>\n</div><img src=\"http://feeds.feedburner.com/~r/lefigaro/laune/~4/-fybzz8GDOg\" height=\"1\" width=\"1\" alt=\"\"/>",
    "source": "http://www.lefigaro.fr",
    "category": "Sciences & Environnement",
    "comments": null,
    "author": "",
    "pubDate": 1460732442000
  }
  ]
}
```

En cas d'échec, la réponse sera :
```json
{
  "error": "message"
}
```