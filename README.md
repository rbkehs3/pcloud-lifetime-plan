# pCloud avis : le forfait à vie est-il rentable, quelle formule choisir et quels pièges vérifier avant de payer ?

pCloud est un service de stockage suisse lancé en 2013, construit autour d'une idée qui le distingue de Google Drive et de Dropbox : payer une fois, garder l'espace pour toujours. Les tests indépendants lui trouvent de vraies qualités, avec un téléchargement mesuré à 98 Mo/s sur fibre par Tom's Hardware France, près de 40 % plus rapide que Google Drive et OneDrive dans les mêmes conditions. Ils relèvent aussi deux points faibles : un support qui annonce 2 à 3 jours de délai et dépasse parfois largement, et un gestionnaire de mots de passe qui a connu un incident de sécurité.

La suite reprend les questions qu'on se pose avant de payer. Quelle formule suffit pour quel usage, au bout de combien d'années le paiement unique devient rentable, ce que coûte réellement le chiffrement, et les limitations que les fiches produit ne mettent pas en avant.

> **L'essentiel** : pour un usage personnel avec une photothèque et des vidéos, c'est la formule Premium Plus (2 To) en version à vie qui absorbe le mieux le coût sur la durée. Crypto ne concerne qu'une minorité d'utilisateurs, ceux qui stockent des pièces d'identité, des relevés bancaires ou des dossiers médicaux, et qui acceptent qu'un mot de passe perdu signifie des fichiers perdus.
>
> 👉 [Voir les formules pCloud et les capacités disponibles](https://partner.pcloud.com/r/159847)

## Les formules pCloud et leur facturation

| Formule | Capacité | Facturation | Pour qui | Lien |
| --- | --- | --- | --- | --- |
| Free | 10 Go | Gratuit, avec publicité dans l'interface | Tester le service, stocker quelques documents | [Ouvrir un compte gratuit](https://partner.pcloud.com/r/159847) |
| Premium | 500 Go | Abonnement ou paiement unique | Photos et documents d'une personne, peu de vidéo | [Voir la formule Premium](https://partner.pcloud.com/r/159847) |
| Premium Plus | 2 To | Abonnement ou paiement unique | Le choix par défaut : photos, vidéos, sauvegardes | [Voir Premium Plus 2 To](https://partner.pcloud.com/r/159847) |
| Family | 2 To partagés, jusqu'à 5 comptes | Abonnement ou paiement unique | Plusieurs personnes dans un même foyer | [Voir la formule Family](https://partner.pcloud.com/r/159847) |
| Grands forfaits à vie | jusqu'à 10 To | Paiement unique | Archivage lourd, sauvegarde de NAS | [Voir les forfaits à vie](https://partner.pcloud.com/r/159847) |

Les montants ne sont pas recopiés ici, et c'est volontaire. pCloud solde régulièrement ses forfaits à vie, au Black Friday, à Noël ou pour la fête nationale suisse, et l'écart avec le prix catalogue n'a rien de symbolique. Un chiffre relevé aujourd'hui peut être périmé dans trois semaines. Seul le prix affiché au moment de la commande fait référence.

Deux points à vérifier avant de valider. Le forfait à vie est présenté comme non remboursable au-delà de 14 jours et non transférable d'un compte à l'autre. Et la durée « à vie » correspond à celle du titulaire du compte ou à 99 ans selon les conditions de l'offre, pas à une garantie en cas de fermeture de l'entreprise.

## Le paiement unique devient rentable au bout de combien d'années ?

Tom's Hardware France a fait le calcul sur la formule 2 To, la plus vendue. Face à Google One facturé 99,99 €/an, le forfait à vie est amorti en moins de quatre ans. Face à Dropbox et ses 119,88 €/an, il faut un peu plus de trois ans. Le raisonnement tient tant que vous gardez le service, et c'est là que se situe la vraie question : combien de temps allez-vous réellement stocker ces fichiers chez pCloud ?

Si vous payez déjà autour de 100 € par an pour du stockage, le calcul est simple et le paiement unique gagne. Si vous hésitez encore entre plusieurs services, ou si vos besoins vont changer dans deux ans (passage à un NAS, abonnement familial pris ailleurs), un abonnement classique reste plus souple, quitte à coûter plus cher au bout du compte.

## Ce que donnent les vitesses en usage réel

Trois tests publics donnent des ordres de grandeur cohérents, à condition de ne pas les additionner.

Tom's Hardware France a envoyé un fichier vidéo de 1 Go sur une fibre à 892 Mb/s en descente et 843 Mb/s en montée, trois passages par service. pCloud descend à 98 Mo/s en moyenne, soit un peu plus de 10 secondes pour récupérer le fichier, et devance Google Drive et OneDrive d'environ 40 % dans les mêmes conditions. En envoi, l'écart disparaît : 27,11 s pour pCloud, 25,52 s pour Google Drive, 33,11 s pour OneDrive.

LeBigData, sur une ligne fibre 1 Gb/s, a stabilisé l'envoi à 32 s et le téléchargement à 24 s, avec un comportement correct en 4G. Experte.com a testé un dossier de 10 000 fichiers, 10 000 dossiers, 100 photos (environ 500 Mo) et une vidéo d'environ 500 Mo sur une connexion symétrique à 400 Mbit/s. La synchronisation y est jugée excellente, avec une consommation processeur faible.

Le téléchargement est le point fort, l'envoi se situe dans la moyenne. Si votre usage consiste à consulter et récupérer des fichiers, la différence se voit. Si vous envoyez surtout des rushes ou des sauvegardes lourdes, l'avantage reste théorique.

## La sécurité : ce qui est vérifiable, ce qui manque

pCloud chiffre les transferts en TLS/SSL et les données au repos en AES-256, avec plusieurs copies de chaque fichier sur des serveurs distincts. L'entreprise est certifiée ISO 9001:2015 pour la qualité et ISO 27001:2013 pour la sécurité de l'information, se dit conforme au RGPD et laisse choisir le stockage aux États-Unis ou au Luxembourg. L'authentification à deux facteurs est disponible.

En 2015, pCloud a mis 100 000 dollars en jeu pour qui casserait son chiffrement. Six mois de campagne, près de 3 000 participants issus d'universités et d'institutions, aucun résultat. Tom's Hardware France souligne lui-même la limite de l'exercice : c'était en 2015, et des audits indépendants réguliers seraient plus convaincants qu'un concours vieux de dix ans.

Experte.com ajoute une critique qui ne porte pas sur la technique mais sur la transparence : structure d'entreprise opaque, absence de rapports de transparence et d'audits indépendants publics. Les deux remarques se cumulent sans se contredire. Les certifications sont réelles, l'infrastructure est sérieuse, et il manque la vérification extérieure continue qu'on attend d'un service qui vend de la sécurité.

👉 [Comparer les formules pCloud et voir ce qui est inclus](https://partner.pcloud.com/r/159847)

## Crypto : le vrai prix du chiffrement zéro connaissance

Par défaut, pCloud chiffre vos fichiers pendant le transfert et sur ses serveurs, mais il détient les clés. Crypto va plus loin : le chiffrement se fait sur votre appareil, avant l'envoi, et pCloud ne peut plus lire ce qu'il stocke. C'est une option payante, facturée autour de 125 € en une fois, à ajouter au prix du forfait.

La contrepartie est brutale et souvent mal expliquée. Si vous perdez votre Crypto Pass, pCloud ne peut pas le réinitialiser. Les fichiers deviennent définitivement illisibles, y compris pour vous et pour le support. Il n'existe pas de procédure de récupération, parce que ce serait exactement la faille que le chiffrement doit empêcher.

Crypto se justifie pour des scans de passeport, des relevés, des contrats, des dossiers médicaux. Pour une photothèque familiale ou des films, il ajoute un risque de perte du mot de passe sans bénéfice réel.

## Quatre limitations absentes des fiches produit

**1. La synchronisation n'est pas une sauvegarde.** Elle est bidirectionnelle : supprimez un fichier sur votre ordinateur, il disparaît du cloud, et inversement. Pratique au quotidien, catastrophique en cas de fausse manipulation. Le rattrapage passe par Rewind, qui restaure l'état du compte ou un fichier à une date donnée. La durée de conservation accordée à Rewind dépend de la formule souscrite.

**2. WebDAV ne fonctionne pas avec la 2FA.** Le support l'a confirmé à un utilisateur qui avait acheté un forfait à vie pour sauvegarder son NAS : « WebDAV does not work with 2FA enabled. If two-factor authentication is active on your account, WebDAV access will not function properly. » L'utilisateur a demandé un remboursement. Si votre projet est de monter pCloud en sauvegarde NAS via WebDAV, tranchez la question de la 2FA avant de payer.

**3. Un lien de partage public peut coûter cher.** Des utilisateurs rapportent des suspensions automatiques de compte après avoir partagé publiquement des fichiers protégés par le droit d'auteur. Le partage de liens reste adapté à des documents personnels, pas à de la diffusion large.

**4. Le code 2FA par SMS arrive mal.** pCloud a reconnu un trafic anormalement élevé sur ses envois de SMS et recommande de basculer vers Google Authenticator une fois connecté. Certains numéros sont bloqués comme spam par les opérateurs, ce qui complique la connexion au pire moment.

À côté de ça, le service fait ce qu'on attend de lui. pCloud Drive apparaît comme un disque virtuel dans l'explorateur, les fichiers n'occupent pas d'espace local tant qu'on ne les ouvre pas, et un double-clic les ouvre dans Word, Excel ou LibreOffice avec synchronisation à l'enregistrement. Un éditeur en ligne basé sur OnlyOffice permet la coédition en temps réel entre comptes pCloud, avec une limite : impossible d'ouvrir le document dans Word Online ou Google Docs, et les fichiers complexes (macros, mises en page lourdes, formules) peuvent mal s'afficher. L'éditeur de tableur est encore en beta. pCloud Transfer envoie 2 Go sans compte et 10 Go avec un compte gratuit, sans installation. La sauvegarde de comptes tiers (Google Drive, Dropbox, OneDrive, Facebook) se configure depuis le menu Sauvegardes.

## Le support et les avis : deux réalités qui coexistent

pCloud annonce un support par e-mail et formulaire, en allemand, anglais, turc et français, avec un délai de réponse de 2 à 3 jours. Les témoignages vont dans deux directions opposées.

Côté satisfait, un utilisateur sous Linux et Windows depuis 2022 note le service 9,8/10, signale une réponse technique rapide et presque aucune panne. Sur Trustpilot, la synthèse de 90 avis conclut que la majorité des clients sont plutôt contents, avec une installation simple, une compatibilité multiplateforme et un disque virtuel apprécié.

Côté mécontent, les mêmes pages concentrent des cas précis : demandes de remboursement sans réponse, absence d'option de résiliation visible, échanges avec des robots, e-mails de vérification qui n'arrivent jamais, et un compte à vie de 10 To inaccessible quatre jours après l'achat, avec un message indiquant que l'adresse e-mail n'est associée à aucun compte. Les plantages et les échecs de synchronisation sous macOS reviennent aussi. Les notes agrégées restent correctes (4,4/5 sur plus de 850 avis chez 01net, 8,2/10 chez Experte.com, 8,5/10 chez Tom's Hardware France), ce qui suggère que les problèmes touchent une minorité, mais une minorité qui se retrouve sans recours quand ça casse.

Un incident a touché pCloud Pass, le gestionnaire de mots de passe. pCloud a confirmé par e-mail le 30 novembre qu'une attaque survenue le 27 avait exposé des adresses e-mail de certains utilisateurs et donné lieu à des tentatives de connexion. Le stockage cloud n'a pas été touché, selon l'entreprise. Plusieurs utilisateurs ont reproché l'absence de communication publique et des lignes téléphoniques injoignables.

Si vous voulez tester avant de vous engager sur un forfait à vie, la formule gratuite de 10 Go et les abonnements existent pour ça. Le forfait à vie, lui, est présenté comme non remboursable après 14 jours.

👉 [Voir les options d'abonnement et les formules à vie](https://partner.pcloud.com/r/159847)

## Qui ne devrait pas choisir pCloud

Trois profils feraient mieux de regarder ailleurs.

Ceux qui travaillent dans Google Workspace ou Microsoft 365 et doivent ouvrir, commenter et coéditer des documents Office sans friction. pCloud ne le permet pas en dehors d'OnlyOffice, et les documents à macros ou à mise en page complexe s'y affichent mal.

Ceux qui veulent une suite bureautique complète dans le cloud. Infomaniak kDrive propose un ensemble plus large et met en avant une électricité renouvelable et la neutralité carbone, deux arguments que pCloud ne communique pas. Cozy Cloud, de son côté, mise sur l'open source et l'hébergement français, pour ceux que la localisation européenne ne suffit pas.

Ceux qui ont besoin de joindre un humain au téléphone en cas de blocage. Le support pCloud fonctionne par écrit, avec un délai annoncé de 2 à 3 jours.

Ajoutez un cas particulier : les utilisateurs de NAS qui ont besoin de WebDAV avec une double authentification active. pCloud ne le prend pas en charge.

## Comment choisir, concrètement

Partez de votre usage plutôt que des capacités affichées.

Vous voulez tester ou stocker quelques gigas : la formule Free suffit, avec 10 Go et de la publicité dans l'interface.

Vous êtes une personne seule avec une photothèque, des vidéos et des sauvegardes : Premium Plus en 2 To à vie. C'est la formule dont le paiement unique s'amortit le plus vite face aux abonnements concurrents, et la capacité tient plusieurs années pour la plupart des gens.

Vous êtes plusieurs à partager l'espace : la formule Family, jusqu'à 5 comptes sur 2 To. Les forfaits individuels ne se partagent pas.

Vous archivez plusieurs téraoctets ou vous sauvegardez un NAS : les grands forfaits à vie, jusqu'à 10 To, après avoir tranché la question de la 2FA et de WebDAV.

Trois choses à vérifier avant de valider la commande. Le délai de rétractation et les conditions de remboursement, parce qu'un forfait à vie ne se défait pas comme un abonnement. La possibilité d'empiler les capacités : acheter un deuxième forfait 2 To plus tard porte le compte à 4 To, ce qui évite de payer trop grand tout de suite. Et l'utilité réelle de Crypto dans votre cas, sachant qu'il ajoute une centaine d'euros et un mot de passe à ne jamais perdre.

👉 [Choisir la formule pCloud adaptée à votre usage](https://partner.pcloud.com/r/159847)
