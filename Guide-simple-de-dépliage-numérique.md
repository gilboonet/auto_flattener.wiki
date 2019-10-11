#  DEPLIAGE NUMERIQUE


I) Pré-requis
- installer nodejs : https://nodejs.org/fr/download/
- installer openJSCAD CLI : ouvrir un terminal et y lancer `npm install -g @jscad/cli`
- installer pdfkit : ouvrir un terminal et y lancer `npm install pdfkit`
- télécharger depliage_OBJ.zip : https://github.com/gilboonet/auto_flattener/raw/master/depliage_OBJ.zip
- pour Windows, https://github.com/gilboonet/auto_flattener/raw/master/depliage_v8.zip

II) Préparation d'un projet de dépliage

1) Le dossier de travail
- décompresser l'archive .zip dans (ou en créant) le dossier de travail

2) Le modèle 3d
- Copier le modèle 3d dans le dossier de travail
- réduire le nombre de triangles du modèles s'il est > 1000 (avec Meshlab, filtre 'quadric edge collapse decimation')
- importer le modèle dans Wings 3d
- exporter le modèle au format .obj (par ex : mon_modele.obj)


III) Dépliage

1) Session de dépliage
- ouvrir un terminal depuis le répertoire de travail
- convertir le modèle mon_modele.obj au format jscad avec la commande `node obj2jscad mon_modele`
- dépliage avec la commande `openjscad deplie.jscad > rendu.dat`
- création du gabarit mon_modele.pdf avec la commande `node pdf mon_modele.pdf`

2) Paramètres optionnels de la commande de dépliage 
- `--echelle 10` pour agrandir 10x (0.5 pour réduire de moitié)
- `--format 'a3'` pour créer des pages au format a3 (le défaut est a4, les formats possibles vont de a1 à a4)
- `-- triangle '...'` pour forcer chaque page à commencer par le triangle spécifié (par défaut il y a '0'), s'il y a plusieurs triangles, les séparer par une virgule
- `-- angle '...'` tournera chaque page de l'angle spécifié, permet d'optimiser le dépliage d'une grande pièce

3) Paramètres de la commande de creation du gabarit pdf
- le gabarit est créé par la commande `node pdf` suivi des paramètres :
   - nom du gabarit (finit par .pdf)
   - format (a4 par défaut, de a1 à a4)
   - facteur d'échelle pour les nombres (1 par défaut)

4) Zones à déplier séparément
- Pour séparer un modèle en plusieurs zones qui seront dépliées indépendamment, il faut les colorier dans Wings 3d.
- Pour que ces zones soient prises en compte il faudra avant l'export au format .obj, sélectionner le mode 'corps', puis clic droit sur le modèle, 'propriétés de sommet', et choisir 'couleurs en matériaux'.
- Il faut alors refaire une session de dépliage, sans oublier au préalable la commande obj2jscad.

5) Exclusion de couplets de facettes voisines
- Dans certains cas il peut être intéressant d'interdire certains chemins de dépliage, cela se fait en ajoutant dans le fichier deplie.jscad des couplets [premier_triangle, second_triangle] au tableau a.npl. Les triangles doivent être mis dans l'ordre croissant de numéro.