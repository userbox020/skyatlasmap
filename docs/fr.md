# SkyAtlas Map : le ciel dans la paume de votre main

[Retour à la présentation du projet](../README.md)

Votre position et l’heure déterminent **ce qui se trouve au-dessus de votre horizon**. Les capteurs de votre téléphone indiquent **dans quelle direction vous pointez**. Vous pouvez aussi explorer le ciel manuellement, sans boussole ni appareil photo.

> **Sécurité solaire :** ne regardez jamais directement le Soleil et ne pointez jamais de jumelles, de télescope ou d’appareil photo vers lui sans protection solaire appropriée, conçue pour l’instrument utilisé. N’utilisez jamais le Soleil pour aligner la carte. La réalité augmentée (RA) ne protège pas vos yeux.

## 1. Premiers pas sur votre téléphone

Ouvrez [SkyAtlas Map](https://skyatlasmap.web.app/) et appuyez sur **Ouvrir la carte**. Pour activer le suivi automatique, autorisez l’accès à votre position et aux capteurs de mouvement. Orientez le dos du téléphone vers le ciel et repérez à l’écran les étoiles brillantes que vous voyez.

Vous pouvez continuer dans le navigateur ou appuyer sur **Installer l’application** sur la page d’accueil. Si votre navigateur ne vous propose pas automatiquement l’installation :

- **Android :** dans Chrome, ouvrez le menu **⋮** et choisissez **Installer et créer un raccourci**, **Installer l’application** ou **Ajouter à l’écran d’accueil**, selon votre version. Confirmez l’installation.
- **iPhone :** dans Safari, touchez **Partager → Sur l’écran d’accueil**. Activez **Ouvrir en tant qu’app web** si cette option est proposée, puis touchez **Ajouter**.

**Vérifiez le nom du lieu.** Si Greenwich porte la mention *Lieu d’exemple*, il ne s’agit pas d’une position GPS. Appuyez sur le nom pour choisir **Utiliser ma position**, rechercher une ville ou saisir des coordonnées en degrés décimaux. Le nord et l’est sont positifs, le sud et l’ouest négatifs. Sur ordinateur, vous pouvez enregistrer un lieu d’observation sur votre appareil.

Sur téléphone, le symbole **≈** indique la ville répertoriée la plus proche dans un rayon de 30 km autour de votre position détectée automatiquement. La carte utilise votre position mesurée, et non le centre-ville.

La carte utilise l’altitude fournie par votre téléphone si elle est disponible. Cette mesure approximative par rapport à l’ellipsoïde WGS84 peut différer de l’altitude au-dessus du niveau moyen de la mer. À défaut, la carte utilise 0 m, même si **≈** s’affiche. Si vous choisissez une ville, la carte utilise l’altitude approximative indiquée par GeoNames ou une estimation issue d’un modèle numérique de terrain (DEM), selon les données disponibles.

Appuyez de nouveau sur le nom du lieu pour saisir ou corriger l’altitude en mètres. Vous pouvez entrer une valeur négative ou laisser le champ vide pour 0 m. Appliquez ensuite les modifications à la carte.

## 2. Trouver et suivre un objet

Faites glisser la carte pour l’explorer manuellement. Appuyez sur **Boussole** pour reprendre le suivi. Au clavier, utilisez les flèches et maintenez **Maj** pour des déplacements plus fins. Pour zoomer ou dézoomer, pincez ou écartez deux doigts, utilisez la molette ou les boutons **+ / −**. Appuyez sur la valeur du zoom ou sur la touche **0** pour le réinitialiser.

Essayez **Rechercher → M31** (la galaxie d’Andromède, aussi appelée **NGC 224**). La recherche accepte les noms, les numéros d’étoiles du catalogue Hipparcos (HIP), les numéros du catalogue Messier (M) et les désignations NGC.

1. Ouvrez un résultat ou touchez un symbole sur la carte pour connaître la direction et la hauteur de l’objet ainsi que son éclat ou sa distance si ces données sont disponibles.
2. Touchez l’icône de signet pour ajouter l’objet à vos **Favoris** sur l’appareil. La connexion à un compte est facultative et permet la synchronisation lorsqu’elle est disponible.
3. Choisissez **Trouver dans le ciel**. En mode manuel, la carte se tourne vers la cible. Si le suivi est activé, suivez l’indicateur de direction. Une hauteur négative signifie que l’objet se trouve sous l’horizon.

Les angles affichés sont ceux de **la cible sélectionnée**. Désélectionnez-la pour connaître la direction dans laquelle vous pointez.

## 3. Préparer une soirée d’observation ou changer l’heure

Ouvrez **Observer → Le ciel ce soir → Notre sélection**. Vérifiez l’heure d’observation : en journée, le planificateur se projette une heure après le passage du Soleil sous −12°, ou au moment où le Soleil atteint son point le plus bas si celui-ci survient plus tôt. Il propose jusqu’à six cibles à au moins 10° au-dessus de l’horizon : des planètes, des étoiles portant un nom et, si le ciel est assez sombre, des objets du ciel profond. Dans chaque groupe, les objets les plus hauts et les plus brillants sont privilégiés.

- **Voyage dans le temps :** dans **Observer**, avancez d’une heure et choisissez **Appliquer à la carte** pour voir comment M31 se déplace. Les heures sont indiquées dans **le fuseau horaire de votre appareil**, même pour une ville lointaine. Appuyez sur **Revenir au direct** pour rétablir l’heure actuelle.
- **Ma nuit :** choisissez votre matériel et la durée d’observation. Vous pouvez privilégier vos favoris, puis afficher un aperçu des étapes sur la carte. Les **Visites guidées** ne proposent que des objets à au moins 15° de hauteur et règlent l’heure de la carte à chaque étape.
- **Événements à venir :** sélectionnez une heure pour afficher un aperçu ou touchez la cloche pour programmer un rappel. L’application doit rester ouverte pour que les alertes fonctionnent. Elles peuvent arriver en retard en arrière-plan. Pour recevoir des alertes même lorsque l’application est fermée, importez le fichier `.ics` dans votre calendrier.
- **Assistant du ciel :** posez la question « Où est Jupiter ? » Les réponses se fondent sur le lieu et l’heure affichés sur la carte à l’ouverture de l’assistant. Les questions saisies et les calculs restent sur votre appareil. Les explications facultatives générées par IA peuvent nécessiter un téléchargement volumineux et contenir des erreurs.

## 4. Des coordonnées du catalogue à la direction d’observation

L’**ascension droite (AD)** et la **déclinaison** sont les équivalents célestes de la longitude et de la latitude. L’ascension droite se mesure vers l’est : 24 heures correspondent à 360°, donc 6 heures à 90°. La déclinaison varie de −90° à +90° par rapport à l’équateur céleste.

Les coordonnées des étoiles, des tracés des constellations et des objets du ciel profond sont exprimées en degrés dans le repère **J2000**. Astronomy Engine convertit ces directions pour votre lieu et votre heure d’observation en tenant compte de la rotation de la Terre ainsi que du lent déplacement et des oscillations de son axe (précession et nutation). La carte n’extrapole pas le mouvement propre de chaque étoile dans l’espace, ce qui limite sa précision sur plusieurs siècles.

La carte utilise l’altitude du lieu en mètres pour calculer les positions depuis votre point d’observation. Elle ne tient pas compte du relief ni des bâtiments qui masquent l’horizon.

La **hauteur** d’un astre est un angle : 0° à l’horizon géométrique et 90° au zénith, juste au-dessus de votre tête. L’**azimut** augmente vers l’est à partir du nord géographique : 90° à l’est, 180° au sud et 270° à l’ouest.

**Exemple de calcul :** à 40° de latitude nord, supposons qu’à la date d’observation, une étoile ait une ascension droite de 6 h et une déclinaison de +10°. Lorsque le temps sidéral local (l’ascension droite qui passe à votre méridien) atteint 6 h, l’angle horaire de l’étoile vaut 6 h − 6 h = 0. Lors de ce passage supérieur au méridien, elle se trouve plein sud, à un azimut de **180°** et à une hauteur de **90° − |40° − 10°| = 60°**.

Si l’on décompose une direction selon trois axes orientés vers l’est, le nord et le haut, la hauteur vaut `atan2(haut, √(est² + nord²))` et l’azimut `atan2(est, nord)`. Convertissez ces deux angles en degrés et ramenez l’azimut dans l’intervalle 0–360°. Au zénith, l’azimut n’est pas défini.

## 5. Pourquoi la carte et l’image de la caméra diffèrent

Comme un appareil photo, la carte projette des directions sur un écran plat. La distance horizontale au centre est égale à la focale à l’échelle de l’écran multipliée par le rapport des composantes `droite / avant`. En mode carte normal, doubler le zoom double cette distance : la portion de ciel visible rétrécit.

Dans **Réglages du ciel → Perspective de la boussole**, le zoom initial est de 2,25× en mode **Naturel** et de 1× en mode **Grand angle**. Le mode **Personnalisé** tient compte de la longueur du petit côté de l’écran et de la distance entre vos yeux et l’écran. Les vues simulées aux jumelles et au télescope offrent un champ initial de 7° et de 1,5° respectivement. Elles donnent une idée du cadrage, pas des détails que vous pourrez distinguer avec un instrument donné.

La **Caméra en RA** superpose les positions prévues à la vidéo en direct. Elle ne reconnaît pas les étoiles dans l’image. Elle tient compte du champ de vision de la caméra et du recadrage. Si les positions coïncident au centre mais que les symboles sont trop espacés près des bords, augmentez le **Champ de vision de la caméra**. Désactivez la RA pour utiliser le zoom de la carte et les simulations d’instruments.

## 6. Boussole, mouvement et nord géographique

Le navigateur fournit l’orientation du téléphone. SkyAtlas Map calcule la direction dans laquelle pointe la caméra arrière en tenant compte de l’inclinaison du téléphone et de la rotation de l’écran. Un lissage adaptatif atténue les tremblements. Sur Android, si l’indication du nord se fige lorsque vous tournez, le mode **Boussole + mouvement** peut combiner le mouvement relatif avec une mesure antérieure du nord. Le gyroscope permet de suivre une rotation, mais ne peut pas déterminer le nord à lui seul et peut dériver.

Le réglage **Référence de la boussole → Automatique** considère les caps fournis par la boussole de WebKit et les mesures d’orientation absolue de Chromium sous Android comme des mesures magnétiques. L’application y ajoute la déclinaison magnétique locale pour estimer le nord géographique. Par exemple, un cap magnétique de 85° et une déclinaison de 5° vers l’est donnent un cap géographique de 90°. Le modèle WMM2025 utilise la date réelle, et non celle du voyage dans le temps. Il n’est valable que pour la période 2025–2029 et dans les zones où la composante horizontale du champ magnétique est suffisante. Choisissez **Nord géographique** si votre appareil corrige déjà le cap.

**Pour aligner la carte :** revenez au direct, indiquez votre lieu d’observation et activez la boussole. Dans **Réglages du ciel → Étalonnage du cap**, choisissez la Lune ou une étoile brillante de la liste, puis **Viser sur la carte**. Centrez *l’astre réel*, tenez le téléphone immobile et appuyez sur **Aligner**. Ce réglage remplace la correction de cap précédente. Il ne peut ni débloquer un capteur ni corriger une mauvaise échelle de l’image de la caméra.

## 7. Lire les prévisions et le score d’observation

Ouvrez **Météo → Obtenir les prévisions** pour demander trois jours de prévisions à Open-Meteo. La requête transmet votre latitude et votre longitude arrondies à 0,1° près. Les résultats sont conservés en mémoire et réutilisés pendant une heure au maximum. Touchez une heure pour comparer les conditions. Le calcul du score utilise la prévision horaire la plus proche si l’écart ne dépasse pas 30 minutes. Sinon, il ne tient pas compte de la météo.

**Le score indique si les conditions sont propices à l’observation. Ce n’est pas un pourcentage de chances d’avoir un ciel dégagé.** Multipliez les facteurs suivants entre eux, puis par 100, et arrondissez le résultat. Ramenez chaque rapport à une valeur comprise entre 0 et 1.

- **Obscurité :** divisez la distance angulaire du Soleil sous l’horizon par 18°, puis élevez le résultat au carré. En plein jour, le facteur vaut zéro. À −9°, il vaut 0,25. À −18° ou plus bas, il vaut 1.
- **Lune :** multipliez la fraction éclairée du disque lunaire par la racine carrée du sinus de la hauteur de la Lune. Si elle est sous l’horizon, prenez zéro. Arrondissez cet effet au pourcentage le plus proche. Le facteur vaut `1 − 0,65 × effet`, l’effet étant exprimé sous forme de fraction.
- **Lumière artificielle :** si l’indice lumineux local est disponible, multipliez le score par `1 − 0,75 × indice lumineux local`. L’indice va de 0 à 1. Les images Black Marble de la NASA datant de 2016 donnent une indication indirecte, et non une mesure actuelle ni une classe sur l’échelle de Bortle.
- **Météo :** multipliez le score par la fraction de ciel dégagé et par `1 − 0,6 × probabilité de pluie`. Si la visibilité est inférieure à 15 km, multipliez le score par la visibilité divisée par 15 km. Une humidité comprise entre 75 et 100 % réduit le score de 20 % au maximum, et un vent de 15 à 50 km/h le réduit de 30 % au maximum. Ces deux réductions sont linéaires.

Par exemple, dans l’obscurité totale, avec la Lune sous l’horizon, sans pénalité liée à la lumière artificielle, avec 20 % de couverture nuageuse, 10 % de probabilité de pluie et aucune autre pénalité, le score vaut **100 × 0,80 × 0,94 = 75,2 → 75**.

La rubrique **Meilleures heures d’observation** sélectionne les meilleurs scores des 24 prochaines heures et affiche jusqu’à trois horaires par ordre chronologique. Le Soleil doit être à −12° ou plus bas, le score doit atteindre au moins 20 et la couverture nuageuse comme la probabilité de pluie doivent être inférieures à 100 %.

## 8. Comment interpréter les prévisions astronomiques

**Étoiles et ciel profond.** Plus la magnitude est faible, plus l’objet est brillant. Le zoom révèle des étoiles moins lumineuses. La lumière du jour, le clair de lune et la plus grande épaisseur d’atmosphère traversée près de l’horizon réduisent le contraste. La magnitude de 3,4 de M31 correspond à la lumière totale répartie sur toute la galaxie : attendez-vous à voir une tache peu lumineuse. Les étoiles et les constellations proviennent de D3-Celestial d’Olaf Frohn. Le catalogue HYG v4.1 de David Nash apporte des étoiles supplémentaires et des distances. Les villes proviennent de GeoNames.

**Planètes et Lune.** Astronomy Engine calcule les positions à la date d’observation depuis votre lieu d’observation plutôt que depuis le centre de la Terre. Ce décalage, appelé parallaxe, est particulièrement important pour la Lune, qui est proche de nous. Le pourcentage d’éclairement indique la fraction éclairée de son disque. Les hauteurs affichées sur la carte ne tiennent pas compte de la réfraction atmosphérique. Pour les levers et couchers du Soleil et de la Lune, le calcul utilise le bord supérieur du disque et applique une correction atmosphérique. Il ne tient pas compte des collines ni des bâtiments.

**Événements.** Les suggestions d’observation des pluies d’étoiles filantes tiennent compte du pic annuel prévu, de l’obscurité et de la hauteur du radiant, le point du ciel d’où semblent venir les météores. Elles ne prédisent pas les météores individuels. Les conjonctions planétaires répertoriées correspondent à une même longitude écliptique et à une séparation angulaire ne dépassant pas 6°. Ce n’est pas forcément l’instant où les planètes paraissent les plus proches. La recherche d’éclipses solaires est propre à votre lieu d’observation. Pour les éclipses lunaires, l’application vérifie si la Lune est au-dessus de votre horizon au moment du maximum.

**Satellites.** Les satellites sont affichés par défaut. Vous pouvez activer ou désactiver leur affichage dans **Observer**. Ouvrez **Le ciel ce soir → Passages de l’ISS** pour préparer une observation. Satellite.js utilise les données orbitales de CelesTrak pour calculer les positions passées ou futures. À plus de 48 heures de l’instant de référence de l’orbite, les positions sont signalées comme périmées. Au-delà de sept jours, elles ne sont plus affichées. La recherche de passages de l’ISS couvre jusqu’à 72 heures. La station doit être entièrement éclairée par le Soleil et à au moins 10° de hauteur, et le Soleil doit être à au moins 6° sous votre horizon. L’éclat de la station n’est pas garanti.

**Comètes, astéroïdes et Cérès.** Pour la période 2025–2031 en temps universel coordonné (UTC), la carte estime les positions entre les relevés de NASA/JPL Horizons à partir des positions et des vitesses fournies. La fonction **Mises à jour des orbites** permet de télécharger des estimations récentes du service Miriade de l’IMCCE sans transmettre votre position. La carte adapte sur votre appareil les positions calculées depuis le centre de la Terre à votre lieu d’observation. Un repère indique la direction prévue, mais ne prédit ni l’éclat d’une comète ni la longueur de sa queue.

## 9. Utilisation hors ligne, confidentialité et dépannage

Avant de partir, chargez la carte avec une connexion Internet, puis faites un essai en mode avion. La carte en cache et les calculs intégrés peuvent fonctionner hors ligne. Les photos et les textures du globe peuvent nécessiter un premier chargement en ligne. Il faut une connexion Internet pour actualiser la météo, télécharger les données orbitales et synchroniser les favoris.

Les statistiques d’utilisation sont facultatives. La recherche vocale peut transmettre votre voix au service de reconnaissance vocale de votre navigateur. **Observer → Instantané** exporte la carte sans l’image de la caméra, le nom du lieu ni les notes du journal.

- **La carte ne correspond pas au ciel ?** Vérifiez le lieu d’observation et l’heure de l’appareil, puis appuyez sur **Revenir au direct**. Comparez la position d’un astre brillant bien au-dessus de l’horizon avec celle indiquée sur la carte.
- **Le suivi est bloqué ?** Désélectionnez la cible et activez **Diagnostic de la carte en direct**. Tenez le téléphone à la verticale, dirigé vers l’horizon. Tournez d’un quart de tour vers la droite avec le téléphone, sans changer son inclinaison. L’azimut devrait augmenter d’environ 90° (320° devient 50°). Ne vous contentez pas de basculer l’écran en mode paysage. Si la variation est correcte mais qu’un décalage constant subsiste, vérifiez l’alignement. Si l’azimut change à peine, un capteur peut être en cause. Éloignez-vous des objets métalliques et des étuis magnétiques, vérifiez les autorisations d’accès aux capteurs de mouvement et relancez la boussole.
- **La caméra est indisponible ?** Vérifiez l’autorisation d’accès à la caméra et fermez les autres applications qui l’utilisent. Le mode manuel fonctionne même sans accès aux capteurs.

[Posez une question](https://github.com/userbox020/skyatlasmap/issues/new?template=question-fr.yml) ou [signalez un bug](https://github.com/userbox020/skyatlasmap/issues/new?template=bug-fr.yml). Vous devez vous connecter à GitHub et vos messages sont **publics**. Indiquez le modèle de votre appareil, votre navigateur et les étapes pour reproduire le problème. Ne partagez jamais vos coordonnées géographiques ni d’informations privées, même dans une capture d’écran.
