# TP2 – Java : les constructeurs

Sept programmes complets, un par exercice du sujet. Chacun est autonome : il contient sa
propre classe `Livre` et une classe publique `ExerciceN` avec `main`.

Comme les sept fichiers déclarent tous une classe `Livre`, ils ne peuvent pas être compilés
dans le même dossier. Compiler et exécuter chaque fichier seul, dans son propre dossier :

    mkdir ex1 && cp Exercice1.java ex1/ && cd ex1
    javac Exercice1.java
    java Exercice1

Aucune dépendance, aucun fichier de données : JDK 8 ou plus récent suffit.

| Fichier | Exercice | Notion |
|---|---|---|
| Exercice1.java | Une classe sans constructeur | valeurs par défaut, code fragile |
| Exercice2.java | Mon premier constructeur | constructeur et `new` |
| Exercice3.java | Le constructeur par défaut | constructeur implicite, constructeur sans paramètre |
| Exercice4.java | Plusieurs constructeurs | surcharge, `this(...)` |
| Exercice5.java | Un constructeur qui refuse les erreurs | validation, `IllegalArgumentException` |
| Exercice6.java | Compter les livres | attribut d'instance / attribut `static` |
| Exercice7.java | Copie ou même livre ? | référence partagée ou objet copié |
