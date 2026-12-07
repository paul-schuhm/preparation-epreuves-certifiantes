# Préparation aux épreuves certifiantes (M2 Dev FS)

- [Préparation aux épreuves certifiantes (M2 Dev FS)](#préparation-aux-épreuves-certifiantes-m2-dev-fs)
  - [La certification *Expert(e) en Développement Logiciel*](#la-certification-experte-en-développement-logiciel)
  - [Planning 2026-2027](#planning-2026-2027)
  - [FAQ](#faq)
    - [Quel volume et quel type/nature de *code* sont attendus dans les livrables pour le bloc de compétences 2 ?](#quel-volume-et-quel-typenature-de-code-sont-attendus-dans-les-livrables-pour-le-bloc-de-compétences-2-)
    - [Peut-on utiliser des projets différents pour chaque bloc de compétences (par exemple un projet pour le bloc 1 et un autre pour les blocs 2 et 3) ?](#peut-on-utiliser-des-projets-différents-pour-chaque-bloc-de-compétences-par-exemple-un-projet-pour-le-bloc-1-et-un-autre-pour-les-blocs-2-et-3-)
    - [Comment est assurée la confidentialité des livrables (code source, rapports écrits et soutenances) ?](#comment-est-assurée-la-confidentialité-des-livrables-code-source-rapports-écrits-et-soutenances-)
    - [Quelle est la composition du jury ?](#quelle-est-la-composition-du-jury-)
  - [Contenu de la certification](#contenu-de-la-certification)
    - [Bloc 1 : Cadrer un projet de développement d'applications logicielles](#bloc-1--cadrer-un-projet-de-développement-dapplications-logicielles)
      - [Ressources utiles pour compléter ce bloc](#ressources-utiles-pour-compléter-ce-bloc)
    - [Bloc 2 : Concevoir et développer des applications logicielles](#bloc-2--concevoir-et-développer-des-applications-logicielles)
      - [Continuous Deployment (CD)](#continuous-deployment-cd)
      - [Versionnement](#versionnement)
      - [Sécurisation du système](#sécurisation-du-système)
      - [Bibliographie](#bibliographie)
    - [Bloc 3 : Coordonner et piloter un projet de développement d'applications logicielles](#bloc-3--coordonner-et-piloter-un-projet-de-développement-dapplications-logicielles)
    - [Bloc 4 : Maintenir l'application logicielle en condition opérationnelle](#bloc-4--maintenir-lapplication-logicielle-en-condition-opérationnelle)
  - [Conseils pratiques](#conseils-pratiques)
    - [Pour l'écrit](#pour-lécrit)
    - [Pour l'oral](#pour-loral)
      - [Message](#message)
      - [Support](#support)
    - [Sur l'usage des LLMs](#sur-lusage-des-llms)
  - [Ressources utiles](#ressources-utiles)
    - [Les outils pour publier un document technique](#les-outils-pour-publier-un-document-technique)
    - [Outils de dessin (schémas, diagrammes)](#outils-de-dessin-schémas-diagrammes)
    - [Biblio](#biblio)


## La certification *Expert(e) en Développement Logiciel*

[Accéder à la certification sur le répertoire national des certifications professionnelles reconnues par l'état (Titre RNCP 39583)](https://www.francecompetences.fr/recherche/rncp/39583/)

## Planning 2026-2027

- Bloc 01 : 16/07/27 (Oral 45')
- Bloc 02 : 23/07/27 (Écrit)
- Bloc 03 : 27/09/27 (Écrit)
- Bloc 04 : 20/08/27 (Oral 45')

## FAQ

Réponses aux questions usuelles sur les modalités de l'épreuve

### Quel volume et quel type/nature de *code* sont attendus dans les livrables pour le bloc de compétences 2 ?

Préparer une **archive** (au format `.zip` ou `.tar`) avec des extraits significatifs du système, commentés. Dans l'archive, **placez un `README`** qui présente les différents extraits que vous avez choisi et *pourquoi* vous les avez choisi (description courte), facilitant la navigation.

Vous devez être capable de soutenir ce code à l'oral.

### Peut-on utiliser des projets différents pour chaque bloc de compétences (par exemple un projet pour le bloc 1 et un autre pour les blocs 2 et 3) ?

**Non**, **un seul projet, complet,** doit servir à valider *tous* les blocs de compétences.

### Comment est assurée la confidentialité des livrables (code source, rapports écrits et soutenances) ?

Les membres du jury signent une **clause de confidentialité** avant d'avoir accès aux livrables ou aux présentations orales.

### Quelle est la composition du jury ?

Le jury est composé de **deux professionnel·les du secteur**. Il n'y *pas* de rapporteur. Chaque jury intervient sur *un* bloc et il n'a accès qu'aux livrables associés à celui-ci.

## Contenu de la certification

### Bloc 1 : Cadrer un projet de développement d'applications logicielles

- Établir un **cahier des charges** :
  - Objectifs
  - Analyse (documenter *la solution idéale*, *abstraite*) :
    - Liste priorisée de *spécifications* ;
  - Analyse de l'existant ;
  - Conception (documenter *le système à produire*, *blueprints*)

<!--
Diagrammes : C4, UML, DFD, Merise
Outils: Umlet, dia

-->

#### Ressources utiles pour compléter ce bloc

- [Le modèle C4](https://c4model.com/) pour la visualisation de l'architecture logicielle (statique et dynamique). [Voir notamment le diagramme de contexte (system context diagram)](https://c4model.com/diagrams/system-context)

### Bloc 2 : Concevoir et développer des applications logicielles

#### Continuous Deployment (CD)

- [Blue-Green Deployment](https://en.wikipedia.org/wiki/Blue%E2%80%93green_deployment). [Consulter l'article de M. Fowler](https://web.archive.org/web/20200110052353/https://martinfowler.com/bliki/BlueGreenDeployment.html) sur le sujet.  

#### Versionnement

- [semantic-release](https://github.com/semantic-release/semantic-release), framework de versionnement
- [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/), spécification de commits pour automatiser des tâches, dont le versionnement
- [Versionnement Sémantique (*Semver*)](https://semver.org/), spécification du versionnement sémantique
- [Guide pour rédiger correctement une *Release Note* ou *Changelog*](https://docs.github.com/en/contributing/style-guide-and-content-model/style-guide#release-notes), publié par Github

#### Sécurisation du système

- [OWASP Top 10 2025](https://owasp.org/Top10/2025/)

#### Bibliographie

- [Continuous Delivery : Reliable Software Releases through Build, Test, and Deployment Automation](https://martinfowler.com/books/continuousDelivery.html), de Jez Humble et David Farley, publié chez Addison-Wesley, 2010. Voir notamment le chapitre *Rolling Back Deployments and Zero-Downtime Releases* (p 259)

### Bloc 3 : Coordonner et piloter un projet de développement d'applications logicielles

### Bloc 4 : Maintenir l'application logicielle en condition opérationnelle

## Conseils pratiques

### Pour l'écrit

- Faites des phrases simples et brèves;
- **Réalisez des schémas**, une image vaut mieux qu'un long texte, cela vous servira pour la soutenance également
- Transformez les phrases longues et les énumérations en listes à puces (plus lisible);
- Relisez-vous et **faites-vous relire par un proche** (même voir surtout hors de votre domaine)
- Utilisez des mots précis et dont vous connaissez bien le sens. Idem, choisissez des verbes *forts* et évitez les verbes génériques. Si vous introduisez un terme, réutilisez-le à nouveau sans introduire de synonyme si ce n'est pas nécessaire;
- Minimisez l'usage d'adjectifs et d'adverbes (souvent trop subjectifs);
- Si vous introduisez un acronyme, l'écrire d'abord sous sa forme complète, puis sous sa forme abrégée entre parenthèses. Restez ensuite sur l'acronyme dans la suite du texte;
- Évitez l'emploi du jargon très spécifique de l'entreprise dont elle seule peut donner la définition. Si de nombreux acronymes et termes techniques, *utilisez un lexique*.
- Évitez le "franglais" et l'abus de l'anglais;
- Vérifiez l'orthographe, la grammaire, le style et la ponctuation;
- *Légendez* vos figures (identifiant, description). Vous pouvez ainsi vous y référer dans le texte (*Comme le montre la figure 12, ...*). Si pas de référence à la figure dans le texte, supprimez-la ou placez-la en annexe (support optionnel pour aller plus loin);
- Veillez à la lisibilité et à l'utilité des figures (schémas, graphiques, photos, screenshot, etc.);
- N'hésitez pas, en conclusion en particulier, à donner votre avis personnel motivé, mais formulez vos éventuelles critiques ou remarques *de manière nuancée et modérée*. Gardez un ton *professionnel*. Préconisez une solution après avoir évalué les avantages et inconvénients, *justifier* votre proposition.
- *Sourcez vos informations* (affirmations, chiffres, statistiques, etc.), soit à l'aide de *citation*. Une *citation* est un lien vers l'entrée correspondante dans la bibliographie du document. Votre éditeur doit vous permettre de gérer les citations de manière automatique. Dans le cas d'une ressource web, mettre un hyperlien vers cette ressource directement dans le texte.
- *Écrivez d'abord*, mettez en forme ensuite;

### Pour l'oral

Soutenir c'est *défendre*. C'est le moment de mettre en valeur votre travail. Vous avez la main durant la première partie (présentation). **Insistez sur les parties les plus significatives et développez-les, mettez en retrait celles qui sont moins convaincantes, ou vous semblent moins pertinentes**. Il ne s'agit pas de reproduire *à plat* le déroulement du manuscrit ni de le "rejouer" à l'oral.

#### Message

- **Racontez une histoire**, votre progression doit faire sens;
- Dans le jury, certains membres auront lu le mémoire (rapporteur), d'autres non. **Les deux doivent pouvoir suivre votre présentation**. Les rapporteurs auront plus de détails, ils vous poseront généralement des questions sur le manuscrit pour éclaircir des points;
- **Soyez critique** de votre propre travail (sans le démonter !), prenez du recul. Vous avez eu un temps *fini* pour réaliser ce travail, forcément, vous n'avez pas pu faire tout ce que vous auriez voulu faire. **Votre travail a des limites, il faut les connaître**. Montrer dans quelle direction vous iriez si vous aviez plus de ressources pour continuer ce travail;
- Pensez à **conclure** et à ouvrir des perspectives (concrètes);
- **Ne restez pas trop général et évasif**; parlez du problème à résoudre et des choses concrètes mises en place pour le résoudre en entreprise;
- **Répétez !** Répéter, même une fois, votre présentation est indispensable pour comprendre le flot de votre présentation. Répétez au moins deux fois. Quelqu'un qui n'a pas répété, cela se sent *tout de suite*, et ne fais généralement pas bonne impression sur le jury;
- Répétez pour être sûr de **respecter le temps alloué**, si vous finissez trop tôt ou trop tard, ce n'est pas bon;
- **Ne lisez pas vos slides**;
- Ne tournez pas le dos aux membres du jury, regardez-les quand vous parlez (il y a des techniques de comédien pour regarder le public sans le regarder dans les yeux pour ne pas être déstabilisé·e : regardez un point sur leur front, regardez juste derrière eux, etc.);
- **Venez faire du repérage dans la salle** avant la présentation, pour être plus à l'aise, regardez la taille et la forme de l'écran, testez l'affichage de votre présentation (couleurs, luminosité de la pièce);
- Si vous êtes stressé·e à l'approche de votre passage, restez assis·e en attendant votre tour pour vous calmer. Marcher dans tous les sens maintient l'agitation;
- Essayez d'être enthousiaste pendant votre présentation, vous la communiquerez aux membres du jury qui verra que vous prenez plaisir à partager, présenter votre travail et que vous y tenez;

#### Support

- Si vous utilisez une application web pour votre support, **ayez une copie locale** (même dégradée) sur votre machine. Vous n'êtes jamais à l'abri d'un problème de connexion à Internet;
- **Préférez une présentation en PDF**, c'est un format standardisé et léger;
- Si vous avez une présentation plus riche (interactive, médias, etc.), disposez quand même une version PDF sous la main *au cas où*;
- Si vous voulez **montrer une vidéo**, ne pas la mettre dans la diapo mais en **avoir une copie locale à jouer** le moment venu;
- Si vous voulez **faire une démonstration technique**, **répétez là** et **prévoyez un plan de secours** si elle ne marche pas (l'idéal étant d'en avoir un enregistrement à commenter);
- **Évitez les transitions et les animations inutiles**. Une animation est utile si elle est utile au propos (description d'un processus, d'une méthode, etc.);
- Les slides sont un *support*, elles ne doivent pas faire la présentation à votre place;
- Faites-la **relire**, corrigez les fautes;
- Veillez à la **lisibilité** des schémas, figures et du texte;
- **Ne surchargez pas vos slides**, **aérez-les** (comme l'espace blanc d'une page web);
- Veillez à bien **respecter la hiérarchie de l'information sur les slides** (titre de niveau 1, 2, liste à puces, paragraphe). Maintenez un design, visuel **cohérent** (police, taille/ratio des tailles de police, couleur, poids de la font pour l'emphase, etc.)
- Tailles de police recommandées :
  - Titre principal (H1) : 44pt;
  - Titres (H2) : entre 28 et 36pt;
  - Texte (P) : 24pt et 28pt;
  - Mentions obligatoires (légal), citations, références, notes de bas de slide : 8 à 10pt
- **Numérotez vos slides !** Très important pour la partie question (le jury peut noter le numéro pour y revenir);
- **Utilisez un schéma, une image, une figure plutôt que du texte** et commentez là;
- S'il y a du texte, **donnez du temps au jury de le lire**;
- **Légendez vos figures**, tableaux, images. Indiquer la source de vos informations;
- Vous avez 25 minutes, vous ne devriez pas avoir plus de 25 slides (sauf cas d'animation "slide" par "slide"). Vous devez avoir des choses à dire sur chaque slide;
- **Préparez des slides en annexe** (après la conclusion) pour la partie question. Si vous pensez que l'on va venir discuter un point précis, préparez-vous des slides sur ce point. Cela vous offrira un support pour vous défendre;
- **Placez les remerciements à vos collègues/pairs au début** de votre présentation, pas à la fin;
- **Ne mettez pas une slide "Merci de votre attention" ou "Des questions ?" pour conclure**. Dites-le et **mettez une dernière slide utile** car elle risque de rester à l'écran pendant une partie des questions (voire 25 minutes !). L'idéal c'est qu'il y ait quelque chose en lien avec ce que votre travail a apporté (quelle est votre contribution à l'entreprise, quelles solutions avez-vous apportées au problème identifié);

### Sur l'usage des LLMs

Ne rédigez *bêtement* pas avec l'IA : pourquoi prendrait-on le temps de parcourir un document que personne n'a pris le temps d'écrire ? Les IA sont très (très) verbeuses, peu synthétiques, multiplient les sections et sous-sections et leur contenu est souvent lisse et générique.

Utilisez-là à bon escient, sur des *passages* choisis, comme aide à la reformulation une fois *vos idées posées*.

Un mémoire ou rapport publié *par* l'IA, ça se voit (*croyez-moi*!)

## Ressources utiles

### Les outils pour publier un document technique

Il existe plusieurs outils pour rédiger un document destiné à être publié en PDF ou papier. Il y a notamment les éditeurs *What You See Is What You Get* (*WYSIWYG*) et les autres, qui font *la salutaire séparation* entre la forme (mise en page) et le fond (contenu).

Si vous utilisez un éditeur WYSIWYG comme Microsoft Word, LibreOffice ou Google Doc, assurez de le maîtriser suffisamment pour [mettre en place les éléments mentionnés précédemment](#production-du-document).

> Choisissez l'outil que *vous maîtrisez le mieux*, surtout si *vous manquez de temps*. Ce n'est pas le bon moment pour vous lancer dans l'apprentissage d'un nouvel outil et vous rajouter du stress inutile...

Le plus simple pour écrire et publier un document, est de travailler avec *de simples fichiers textes* et de *séparer* la forme du contenu. Voici quelques avantages de cette approche :

- *"Separation of concerns"* : l'auteur·ice se concentre sur le contenu et le markup (la hiérarchie de l'information et la sémantique), l'éditeur·ice sur la mise en page. En somme, vous êtes concentré·e sur l'écriture;
- *Une source, plusieurs publications* : à partir de simples fichiers textes et de langages à balises légers, il est possible de publier *un même contenu* vers *plusieurs formats* (PDF, HTML, XML, LateX, etc.).
- *Environnement simple* : vous travaillez sur un fichier texte à la fois (votre document est découpé en de nombreux fichiers), facilement partageable et *versionnable* (avec git !), sans distraction, et ce, peu importe la taille de votre document.
- *Format texte universel* : comme les sources sont de simples fichiers textes (et non des formats binaires ou des archives), vous n'êtes dépendant·e *d'aucune technologie particulière* pour les lire et les éditer. Il sera toujours possible de lire et d'éditer *facilement* un fichier texte sur n'importe quelle machine dans 2000 ans. -t-on en dire autant d'un fichier `.doc` ou `.odt` ?.

*Publier* revient alors à *compiler* les sources en documents dans différents formats (PDF, HTML, epub, etc.)

Une liste (non exhaustive) de solutions :

- [AsciiDoc](https://asciidoc.org/), AsciiDoc est un format markup très simple utilisé principalement pour l'écriture technique;
- [LaTeX](https://www.latex-project.org/about/), langage et système de composition de documents. Très utilisé dans le milieu académique pour publier des papiers, mémoires, thèses ou des livres;
- [MultiMarkdown](https://fletcherpenney.net/multimarkdown/), une implémentation du "standard" Markdown dirigée vers la publication de documents complets et autonomes;
- [Pandoc](https://pandoc.org/), convertisseur universel de document d'un langage markup à l'autre. *Grâce ce formidable outil*, vous pouvez utiliser ou mettre en place de nombreux workflows pour convertir ses sources et publier des documents en travaillant comme il vous convient
- [Bibtex](https://www.bibtex.org/), outil et format pour gérer une base de données bibliographique (principalement utilisée avec LaTeX)

> **Si ça vous intéresse**, des kits de démarrage seront publiés sur ce dépôt pour une ou deux technologies mentionnées

### Outils de dessin (schémas, diagrammes)

- [Umlet](https://www.umlet.com/), excellent outil cross-platform pour réaliser des diagrammes UML *rapidement*, faciles à partager et éditer (dans l'esprit UML 1) ;
- [dia](http://dia-installer.de/), programme open source et cross-platform pour dessiner des diagrammes structurés ;
- [excalidraw](https://excalidraw.com/), dessiner des diagrammes rapidement avec un look and feel *fait-main*, en local ou sur le web

### Biblio

- [Lexique des règles typographiques en usage à l’Imprimerie nationale](https://les-unpertinents.fr/Manuscrits/Lexique%20des%20r%C3%A8gles%20typographiques%20en%20usage%20%C3%A0%20l%27Imprimerie%20nationale2.pdf), un code typographique en France, publié par l’Imprimerie nationale *depuis* 1971. Un *must have* !
- [How to speak](https://www.youtube.com/watch?v=Unzc731iCUY), excellente conférence pleine de bons conseils sur comment communiquer vos idées à l'oral et à l'écrit, donnée par [Patrick Winston](https://en.wikipedia.org/wiki/Patrick_Winston). Je **recommande** de la regarder ;
- [Se former à l'écriture et l'écriture technique](https://github.com/paul-schuhm/ecriture-technique), un dépôt listant de nombreuses ressources pour vous aider à mieux *réfléchir* et *exprimer* vos idées ;
