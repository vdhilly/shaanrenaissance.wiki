## Ce qui suit devrait être familier à tout maître de jeu utilisant Foundry avec les modules Shaan Renaissance.

## Spécifique à Foundry

* **Compendiums, Dossiers et Fiche de Personnage.**

  * **Compendium (1)** 
     * Un compendium est un conteneur qui peut contenir une variété d'entrées. Les entrées sont prédéterminées par le créateur du compendium et ne doivent pas être modifiées par l'utilisateur.
     * Les compendiums peuvent être ouverts et les chaque entrée peut être importée dans les Dossiers de Foundry en cliquant sur le bouton droit (3). D'autre part, un Compendium peut être importé au complet en cliquant avec le bouton droit sur le dossier principal (au lieu d'une entrée de celui-ci).
     * *Ces données résident sur le serveur, mais ne sont pas activement chargées par Foundry - et ne consomment donc pas de ressources.

   * **Dossiers (2)** 
     * Les dossiers contiennent les entrées actives, triées par catégories (Scènes, Personnages, Items, Entrées de Journal, Tables aléatoires, Playlists).
     * Importer depuis un compendium crée une **copie indépendante**. Après les avoir modifiées, les entrées peuvent devoir être réimportées et remplacées, ou ajoutées manuellement.

    * **Fiche de Personnage (3)**
      * Les entrées à l'intérieur d'une fiche de personnage sont des **copies indépendantes**. Par exemple, si vous glissez un Pouvoir depuis le Dossier vers un Personnage, le Pouvoir pourra ensuite être changé dans la fiche de personnage. L'entrée se trouvant dans le Dossier (Et le Compendium) ne sera pas affecté par ce changement.

      ![Screenshot_1](https://github.com/YoimPouet/shaanrenaissance/assets/65048905/c63df4e6-9d33-4f36-9ee5-d5e5188ad35a)

* **Personnage et Tokens**
  * Un personnage ("Acteur") est une entrée dans le Dossier des Acteurs de Foundry. Cela inclus les Personnage joueur, les PNJ et les animaux - Tout ce qui utilise une fiche de personnage.
  * Lorsqu'un personnage est déplacé sur une Scène, un token est généré en fonction des paramètres du Prototype Token (voir ci-dessous).
    * Un token peut être lié à l'entrée (dans le "Dossier d'Acteurs"), ou dissocié, via "Link Actor Data".
      * Les tokens liés "partagent" la fiche de personnage avec l'entrée du Dossiers des Acteurs. Les changements sont transférés immediatement. Par exemple, si vous ajoutez un Acquis à l'entrée du Personnage, tous les tokens liés vont se voir attribué le même Acquis.
      * Les tokens dissociés sont des copies de l'entrée dans le Dossier des Acteurs. Peu importe ce que vous en faite, les changements ne vont avoir lieu que pour le token, le personnage lui-même n'est pas affecté.

    * Un token peut être configuré pour montrer, par exemple, le nom du personnage, s'il est lié, etc. Il est important de connaître la différence entre un token sur la scène (=Token Configuration) et le prototype du token (=les paramètres basiques du token dans la fiche de personnage).
      * En double-cliquant sur un token, la fiche de personnage (du TOKEN, pas du personnage) s'ouvre. En cliquant sur le bouton des paramètres du token (en forme de rouage) les paramètres pour ce token vont s'ouvrir. Les changements n'affectent que celui-ci.
      * Cliquer sur le personnage dans le Dossier ouvre la fiche de Personnage (du Personnage, pas du token). \ Cliquer sur le bouton des paramètres du token (En haut à gauche de la fiche de personnage) ouvre les paramètres du token PROTOTYPE. Ce prototype est utilisé pour générer un token en déplaçant le Personnage sur une scène. 
      * Plus d'informations à ce propos sur le [site de Foundry](https://foundryvtt.com/article/tokens/) (En anglais)

      ![image](https://github.com/YoimPouet/shaanrenaissance/assets/65048905/cefd4a5a-e1e7-4178-a693-7723cbdcfab2)

