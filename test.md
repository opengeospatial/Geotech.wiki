# Comité données-services n°16 (du 23 06 2021)

## Participants

- Sylvain Grellet
- Mickaël Beaufils
- Hélène Bressan
- Maryline Cerqueira-Da-Cunha
- Vincent Lanher
- Adrien Quentin
- Joseph Lefebvre
- Claire Bonnefon
- Olivier Morel
- Jean-Baptiste Roquencourt

## Agenda

- POC qualité des données BSS : Joseph
- Présentation travaux ERA5 : perspectives données grillées - Eric
- Prestation WebSémantique Tendry
- Versioning modèle de données
- Tour des issues
- Tour de table individuel
- Tour du propriétaire : les nouvelles de ... Catalogue, Registres, MapServer, Geoserver, ...
- AOB

## POC qualité des données BSS : Joseph

- travail sur Pentaho User Console
  - web, rapport
  - socle interministériel des logiciels libres
- définition pipeline Pentaho Data Integration
- planification et envoi message
- présentation devant métiers BSS Central, BSS Eau : récupération de cas de tests
- partage des pipeline dans Git possible via XML
- trigger : planification (oui), sur edition données (non)
- besoin qualité données
  - règles faites
    - avec les métiers sur la base d'une sémantique propre (modèle, registre, etc...)
    - partagées dans l'urba
  - appliquées
    - lors action dans un applicatif (create, update, ...)
    - dans le système (ex: Pentaho):
      - rattrapage données historiques
      - plutôt en test de cohérence de l'ensemble des données du système
- présentation Joseph disponible dans le canal Réunions du Teams /20210623_reunion16/ [20210623_Pentaho_test_qualite_Lefebvre_Joseph.pptx](
  https://teams.microsoft.com/l/file/3BB6F894-8D3B-423C-8F9D-658594EAF5BE?tenantId=9610f792-54fa-4963-9560-a8a822cba6d7&fileType=pptx&objectUrl=https%3A%2F%2Fbrgm365.sharepoint.com%2Fsites%2FURI%2FDocuments%20partages%2FR%C3%A9unions%2F20210623_reunion16%2F20210623_Pentaho_test_qualite_Lefebvre_Joseph.pptx&baseUrl=https%3A%2F%2Fbrgm365.sharepoint.com%2Fsites%2FURI&serviceName=teams&threadId=19:cba1381fa2f34f17be09ad432020b520@thread.skype&groupId=e285b7f4-efc4-487b-9065-6537eba08483)

## Présentation travaux ERA5 : perspectives données grillées

- contexte : données grilles
  - météo (<https://cds.climate.copernicus.eu/#!/home>)
  - et plus, ...
- source
  - POC ERA 5 : <https://gitlab.brgm.fr/brgm/era5/pocera5>
  - document analyse Eric :  disponible dans le canal Réunions du Teams /20210623_reunion16/ [Poc Era5.docx](
https://teams.microsoft.com/l/file/CADA5305-9EAD-496A-9ABE-E337299E9D20?tenantId=9610f792-54fa-4963-9560-a8a822cba6d7&fileType=docx&objectUrl=https%3A%2F%2Fbrgm365.sharepoint.com%2Fsites%2FURI%2FDocuments%20partages%2FR%C3%A9unions%2F20210623_reunion16%2FPoc%20Era5.docx&baseUrl=https%3A%2F%2Fbrgm365.sharepoint.com%2Fsites%2FURI&serviceName=teams&threadId=19:cba1381fa2f34f17be09ad432020b520@thread.skype&groupId=e285b7f4-efc4-487b-9065-6537eba08483)
- outils : THREDDS , ERDDAP
- tests
  - déploiement
    - protocole OPeNDAP : fait
    - WFS : pas fait
  - code
    - vers OPeNDAP
  - intégration divers données type coverage
  - interrogation grilles, génération de représentations
- volumétrie ?: data sets Robin dans les 200 Go
- métadonnées :
  - génération metadonnées au-desus des grillées
  - apparemment possibilité de les retoucher et d'exposer en CSW (idée : pour intégration dans CUPIDON)
- Info
  - ex de plugin QGIS <https://github.com/IHCantabria/THREDDSExplorer>
- suites prévues
  - industrialisation récupération données CDS pour redifuser en interne sur certaines variables
    - car
      - demandes de données au CDS très longues (2 -> 30')
      - agrégation données dans le serveur
    - sur un autre serveur que gridref
- TODO
  - [ ] SG / MB / autre ? - comparaison OPeNDAP / WCS
    - premier retours Peter Baumann (WCS, WCPS, ISO 19123, Rasdaman)
      ```
      - let me give it a try:
        - WCS is based on a coverage model that OGC + ISO + EU INSPIRE normatively define. 
        - WCS is a tentatively simple protocol (in particular: easy to implement) to maximize community spread
         
        OPeNDAP more compares with WCPS:
        - WCPS is a standard adopted by OGC and EU INSPIRE and under consideration in ISO
        - WCPS has full space/time semantics support, including reprojection, support for regular and irregular grids, etc
        - the WCPS model is agnostic of particular file formats and its particularities whereas OPeNDAP carries along a NetCDF heritage          
        - WCPS is declarative, not procedural as OPenDAP, and hence is very amenable to server-side optimization, parallelization (beyond the "embarrassingly parallel" cases) and distributed processing. See the completely location-transparent EarthServer federation which relies on WCPS.
        - this declarative aspect also makes it "safe in evaluation" as database people call it: a large class of DoS attacks cannot be expressed.
        ...so far about what comes to my mind immediately.```
    - deux documents 
	- <https://rd-alliance.org/system/files/Array-Databases_final-report.pdf>
	- <https://www.researchgate.net/publication/232274417_A_Comparison_between_WCS_and_OPeNDAP_for_Making_Model_Results_and_Data_Products_Available_through_the_Internet>
    

## Prestation WebSémantique Tendry

- début Juin : restait 34 j
- besoins identifiés
  - Transversal sur LDRegistry
  - GeoERA WP4
  - EPOS SP / ENVRI FAIR
  - Urba données
    - test vocbench
    - support LD-registry
    - support structuration des registres
    - supports structuration ontologies
  - projet APRIL
  - INSIDE : test déploiement LDRegistry sur certains référentiels 'alphanumériques' du SIE
  - projet DATATERRA potentiellement
- Conclusion : le besoin couvre un temps plein d'ici à la fin d'année

## Versioning UML

- contexte
  - à minima modèles :
    - conceptuel, logique, physique
    - externes ET internes  
  - Avant : Enterprise Architect <-- XMI --> SVN
  - Cible : Enterprise Architect <-- ?? --> GitLab
- test LemonTree
  - <https://www.lieberlieber.com/lemontree/en/how_to_use_lemontree/>
  - SG :
    - licence static installée : c'est tout :(
    - 1er retour : Enterprise Architect -> LemonTree <-- .eap --> GitLab.
      - donc versioning via binary dans GitLAb
    - besoin appui -> MB
    - test en août 2021
    - [ ] REX sur lemontree 1ère réunion septembre
- autre diagrammes UML ?
  - UseCase
    - autres outils utilisés dans le BRGM : Draw.io, PlantUML et UMLet
    - il faudra(it) rationaliser à un moment les outils et comment sont versionnés dans GitLab les UseCase (idéalement pas que des png)
- [ ] TODO SG / MB : continuer test

## Tour des issues

- Structuration données geotechniques - geophysiques: <https://gitlab.brgm.fr/brgm/urbanisation-si-brgm/comite-donnees-services/demandes/-/issues/10>
  - contexte
    - sollicitation par les collègues de DRP
    - projet DINUM, gagné : décorellé demande DRP
  - mise en place registres et structuration de l'information par les équipes DISN
  - pour réutilisation par le prestataire dans l'application métier qui doit être développée

- [GTH] Affichage couches MGP:  <https://gitlab.brgm.fr/brgm/urbanisation-si-brgm/comite-donnees-services/demandes/-/issues/9>
  - besoin coordination avec Sylvain pour partage configuration Geoserver dans GitLab

- DOI - Données horaires de suivi de la température sur la Montagne Pelée: <https://gitlab.brgm.fr/brgm/urbanisation-si-brgm/comite-donnees-services/demandes/-/issues/8>
  - on n'est finalement pas dans une demande de DOI mais un partage de données avec des partenaires.
  - hors les DOI, le temps de la mise en place de CUPIDON, nous n'allons pas rajouter de contenu dans le prototype data.brgm.fr
  - action Sylvain : relancer

- DOI - Données projet Carte au 250000 des marges continentales de la Corse: <https://gitlab.brgm.fr/brgm/urbanisation-si-brgm/comite-donnees-services/demandes/-/issues/6>
  - presque finalisé

- Diffusion carte des recharges / diffusion numérique : <https://gitlab.brgm.fr/brgm/urbanisation-si-brgm/comite-donnees-services/demandes/-/issues/5>
  - TODO : OM / SG / Maryline

- GeoBApa : point déjà planifié
  - Gros travail de nettoyage de la geom

## Tour de table individuel

- Mickaël
  - surtout Geotechniques - Geophysique  (cf ci-dessus)
  - future BD Risque Nat : mouvement terrain, écoulement, cavité, ? bétoire ?
    - début identification objets métier

- Olivier
  - rien à rajouter

- Eric
  - rien à rajouter

- Vincent Lanher
  - pas de visibilité sur les données BRGM
  - surtout demandes projets ministère donc peu de marge côté application de l'urba

- Hélène
  - Geotechniques - Geophysique  (cf plus haut)
  - Registres
    - intégration méthode issues de la géotechnique
    - travaux sur fichiers N-Quad
    - appui Abdel pour déblocage situation cycle vie dans ldregistry
  - rien à rajouter

- Claire
  - surtout projets EU en ce moment
  - rien à rajouter par rapport aux réunions précédentes

- Sylvain
  - déploiement WFS/ OGC API - Features pour SCUDDD (cf <https://gitlab.brgm.fr/brgm/urbanisation-si-brgm/comite-donnees-services/demandes/-/issues/11> )
  - finalisation déploiement BoreholeView pour le BRGM

## Tour du propriétaire : les nouvelles

### des standards

- ras

### du Catalogue

- recette Cupidon en place (tests DataTerra en parallèle)
- besoin de passer sous la dernière version de la 19115

### des Registres

- test [VocBench](http://vocbench.uniroma2.it/) en amont LDRegistry

- déploiement LDRegistry dockerisé
  - statut
    - avant: resolver (vmpe52) <----> ldregistry
    - après : resolver (vmpe52) <----> container: Nginx/ldregistry. Le Nginx ajouté complexifie l'interaction avec le resolver
  - gros besoin appui sur déploiement iddata.eaufance.fr/ncl
    - qui permettra ensuite de généraliser cette logique aux autres instances de ldregistry histoire que notre infra soit propre (version Tomcat, version outil, archi rec/prod)
  - [ ] TODO SG / JB : besoin d'appui à exprimer auprès de Luc

### de Mapserver

- ras

### de  Geoserver

- ras depuis le CR de la dernière réunion

## AOB

- next meeting: Jeudi 02/09 : 14 - 16:00

## TODO

- Sylvain
  - [X] CR
  - [X] invitation

![e_putotOCE4](https://user-images.githubusercontent.com/17067226/218503948-59915438-9b24-4093-b609-f56d1e9980e2.JPEG)


![LinearSamplingReferent](https://user-images.githubusercontent.com/17067226/218507072-2b219523-14f0-4829-8763-bd7e87fed04c.png)

