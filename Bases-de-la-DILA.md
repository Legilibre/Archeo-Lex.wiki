Arborescence des dossiers OpenData de la DILA
=============================================

Ci-dessous sont décrites les arborescences des [jeux de données OpenData de la DILA](https://www.dila.premier-ministre.gouv.fr/repertoire-des-informations-publiques/les-donnees-juridiques).

Les structures font apparaître la mise en forme sous-jacente des données (texte simple ou structuré en sections-articles) et les éventuels répertoires de rangement (par exemple les données de la cour de Cassation sont classées par chambre).

Les identifiants comportent en général 8 lettres + 12 chiffres et sont classés en sous-répertoires découpés par groupes de 4 lettres puis 2 chiffres (sauf les 2 derniers chiffres qui sont contenus dans le sous-dossier ou fichier final). Par exemple, l’identifiant JORFTEXT123456789012 sera rangé l’arborescence suivante :
```
JORF
 ╚═ TEXT
     ╚═ 12
         ╚═ 34
             ╚═ 56
                 ╚═ 78
                     ╚═ 90
```
Ce type d’arborescence est abrégé ci-dessous en JORF/TEXT/12/34/56/78/90.



ACCO
----
```
acco
 ╚═ global
     ╠═ ACCO/TEXT/XX/XX/XX/XX/XX
     ║   ╚═ ACCOTEXTXXXXXXXXXXXX.xml
     ╚═ bureautique
         ╚═ YYYY (année)
             ╚═ MM (mois)
                 ╚═ DD (jour)
                     ╚═ XX.docx
```

CAPP
----
```
YYYYMMDD-HHMMSS
 ╚═ capp
     ╚═ global
         ╚═ JURI/TEXT/XX/XX/XX/XX/XX
             ╚═ JURITEXTXXXXXXXXXXXX.xml
```

CASS
----
```
YYYYMMDD-HHMMSS
 ╚═ juri
     ╚═ cass
         ╚═ global
             ╠═ civile
             ║   ╚═ JURI/TEXT/XX/XX/XX/XX/XX
             ║       ╚═ JURITEXTXXXXXXXXXXXX.xml
             ╠═ commerciale
             ║   ╚═ JURI/TEXT/XX/XX/XX/XX/XX
             ║       ╚═ JURITEXTXXXXXXXXXXXX.xml
             ╠═ criminelle
             ║   ╚═ JURI/TEXT/XX/XX/XX/XX/XX
             ║       ╚═ JURITEXTXXXXXXXXXXXX.xml
             ╠═ sociale
             ║   ╚═ JURI/TEXT/XX/XX/XX/XX/XX
             ║       ╚═ JURITEXTXXXXXXXXXXXX.xml
             ╚═ JURI/TEXT/XX/XX/XX/XX/XX
                 ╚═ JURITEXTXXXXXXXXXXXX.xml
```

CONSTIT
-------
```
YYYYMMDD-HHMMSS
 ╚═ constit
     ╚═ global
         ╚═ CONS/TEXT/XX/XX/XX/XX/XX
             ╚═ CONSTEXTXXXXXXXXXXXX.xml
```

CNIL
----
```
YYYYMMDD-HHMMSS
 ╚═ cnil
     ╚═ global
         ╚═ CNIL/TEXT/XX/XX/XX/XX/XX
             ╚═ CNILTEXTXXXXXXXXXXXX.xml
```

DOLE
----
```
YYYYMMDD-HHMMSS
 ╚═ dole
     ╚═ global
         ╚═ JORF/DOLE/XX/XX/XX/XX/XX
             ╚═ JORFDOLEXXXXXXXXXXXX.xml
```

INCA
----
```
YYYYMMDD-HHMMSS
 ╚═ juri
     ╚═ inca
         ╚═ global
             ╠═ civile
             ║   ╚═ JURI/TEXT/XX/XX/XX/XX/XX
             ║       ╚═ JURITEXTXXXXXXXXXXXX.xml
             ╠═ commerciale
             ║   ╚═ JURI/TEXT/XX/XX/XX/XX/XX
             ║       ╚═ JURITEXTXXXXXXXXXXXX.xml
             ╚═ criminelle
                 ╚═ JURI/TEXT/XX/XX/XX/XX/XX
                     ╚═ JURITEXTXXXXXXXXXXXX.xml
```

JADE
----
```
YYYYMMDD-HHMMSS
 ╚═ jade
     ╚═ global
         ╠═ inedit
         ║   ╚═ JADE/CETA/XX/XX/XX/XX/XX
         ║       ╚═ JADECETAXXXXXXXXXXXX.xml
         ╚═ publie
             ╚═ JADE/CETA/XX/XX/XX/XX/XX
                 ╚═ JADECETAXXXXXXXXXXXX.xml
```

JORF
----
```
YYYYMMDD-HHMMSS
 ╚═ jorf
     ╚═ global
         ╠═ article
         ║   ╚═ JORF/ARTI/XX/XX/XX/XX/XX
         ║       ╚═ JORFARTIXXXXXXXXXXXX.xml
         ╠═ conteneur
         ║   ╚═ JORF/CONT/XX/XX/XX/XX/XX
         ║       ╚═ JORFCONTXXXXXXXXXXXX.xml
         ╠═ section_ta
         ║   ╚═ JORF/SCTA/XX/XX/XX/XX/XX
         ║       ╚═ JORFSCTAXXXXXXXXXXXX.xml
         ╚═ texte
             ╠═ struct
             ║   ╚═ JORF/TEXT/XX/XX/XX/XX/XX
             ║       ╚═ JORFTEXTXXXXXXXXXXXX.xml
             ╚═ version
                 ╚═ JORF/TEXT/XX/XX/XX/XX/XX
                     ╚═ JORFTEXTXXXXXXXXXXXX.xml
```

JORFSIMPLE
----------
```
YYYYMMDD-HHMMSS
 ╚═ jorf
     ╚═ simple
         ╠═ eli
         ║   ╚═ …ELI…
         ╚═ JORF/CONT/XX/XX/XX/XX/XX
             ╚═ JORFCONTXXXXXXXXXXXX
                 ╠═ JORFCONTXXXXXXXXXXXX.xml
                 ╚═ JORFTEXTXXXXXXXXXXXX.xml
```

KALI
----
```
YYYYMMDD-HHMMSS
 ╚═ kali
     ╚═ global
         ╠═ article
         ║   ╚═ KALI/ARTI/XX/XX/XX/XX/XX
         ║       ╚═ KALIARTIXXXXXXXXXXXX.xml
         ╠═ conteneur
         ║   ╚═ KALI/CONT/XX/XX/XX/XX/XX
         ║       ╚═ KALICONTXXXXXXXXXXXX.xml
         ╠═ section_ta
         ║   ╚═ KALI/SCTA/XX/XX/XX/XX/XX
         ║       ╚═ KALISCTAXXXXXXXXXXXX.xml
         ╚═ texte
             ╠═ struct
             ║   ╚═ KALI/SCTA/XX/XX/XX/XX/XX
             ║       ╚═ KALISCTAXXXXXXXXXXXX.xml
             ╚═ version
                 ╚═ KALI/TEXT/XX/XX/XX/XX/XX
                     ╚═ KALITEXTXXXXXXXXXXXX.xml
```

LEGI
----
```
YYYYMMDD-HHMMSS
 ╚═ legi
     ╚═ global
         ╠═ code_et_TNC_en_vigueur
         ║   ╠═ code_en_vigueur
         ║   ║   ╚═ LEGI/TEXT/XX/XX/XX/XX/XX
         ║   ║       ╚═ LEGITEXTXXXXXXXXXXXX
         ║   ║           ╠═ article
         ║   ║           ║   ╚═ LEGI/ARTI/XX/XX/XX/XX/XX
         ║   ║           ║       ╚═ LEGIARTIXXXXXXXXXXXX.xml
         ║   ║           ╠═ section_ta
         ║   ║           ║   ╚═ struct
         ║   ║           ║       ╚═ LEGIARTIXXXXXXXXXXXX.xml
         ║   ║           ╚═ texte
         ║   ║               ╠═ struct
         ║   ║               ║   ╚═ LEGITEXTXXXXXXXXXXXX.xml
         ║   ║               ╚═ version
         ║   ║                   ╚═ LEGITEXTXXXXXXXXXXXX.xml
         ║   ╚═ TNC_en_vigueur
         ║       ╚═ LEGI/TEXT/XX/XX/XX/XX/XX
         ║           ╚═ LEGITEXTXXXXXXXXXXXX
         ║               ╠═ article
         ║               ║   ╚═ LEGI/ARTI/XX/XX/XX/XX/XX
         ║               ║       ╚═ LEGIARTIXXXXXXXXXXXX.xml
         ║               ╠═ section_ta
         ║               ║   ╚═ struct
         ║               ║       ╚═ LEGIARTIXXXXXXXXXXXX.xml
         ║               ╚═ texte
         ║                   ╠═ struct
         ║                   ║   ╚═ LEGITEXTXXXXXXXXXXXX.xml
         ║                   ╚═ version
         ║                       ╚═ LEGITEXTXXXXXXXXXXXX.xml
         ╠═ code_et_TNC_non_vigueur
         ║   ╠═ code_en_vigueur
         ║   ║   ╚═ LEGI/TEXT/XX/XX/XX/XX/XX
         ║   ║       ╚═ LEGITEXTXXXXXXXXXXXX
         ║   ║           ╠═ article
         ║   ║           ║   ╚═ LEGI/ARTI/XX/XX/XX/XX/XX
         ║   ║           ║       ╚═ LEGIARTIXXXXXXXXXXXX.xml
         ║   ║           ╠═ section_ta
         ║   ║           ║   ╚═ struct
         ║   ║           ║       ╚═ LEGIARTIXXXXXXXXXXXX.xml
         ║   ║           ╚═ texte
         ║   ║               ╠═ struct
         ║   ║               ║   ╚═ LEGITEXTXXXXXXXXXXXX.xml
         ║   ║               ╚═ version
         ║   ║                   ╚═ LEGITEXTXXXXXXXXXXXX.xml
         ║   ╚═ TNC_en_vigueur
         ║       ╚═ LEGI/TEXT/XX/XX/XX/XX/XX
         ║           ╚═ LEGITEXTXXXXXXXXXXXX
         ║               ╠═ article
         ║               ║   ╚═ LEGI/ARTI/XX/XX/XX/XX/XX
         ║               ║       ╚═ LEGIARTIXXXXXXXXXXXX.xml
         ║               ╠═ section_ta
         ║               ║   ╚═ struct
         ║               ║       ╚═ LEGIARTIXXXXXXXXXXXX.xml
         ║               ╚═ texte
         ║                   ╠═ struct
         ║                   ║   ╚═ LEGITEXTXXXXXXXXXXXX.xml
         ║                   ╚═ version
         ║                       ╚═ LEGITEXTXXXXXXXXXXXX.xml
         ╚═ eli
             ╚═ …ELI…
```

SARDE
-----
```
YYYYMMDD-HHMMSS
 ╚═ sarde
     ╚═ global
         ╚═ sarde
             ╠═ bloc
             ║   ╚═ SARD/BLOC/XX/XX/XX/XX/XX
             ║       ╚═ SARDBLOCXXXXXXXXXXXX.xml
             ╚═ element
                 ╚═ SARD/OBJT/XX/XX/XX/XX/XX
                     ╚═ SARDOBJTXXXXXXXXXXXX.xml
```