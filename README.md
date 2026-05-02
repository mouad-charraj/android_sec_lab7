# Analyse mobile - DIVA / MobSF

Auteur : CHARRAJ Mouad

## Objet
Ce dossier regroupe les captures utiles montrant l'avancement du travail realise sur DIVA avec MobSF.

## Travail deja realise
Les etapes suivantes ont ete effectuees :

- verification de la connexion ADB avec l'emulateur ;
- demarrage de l'emulateur Android pour les tests ;
- lancement de MobSF en local ;
- acces a l'interface web de MobSF ;
- compilation de l'application DIVA ;
- chargement et analyse statique de l'APK DIVA ;
- preparation de l'environnement d'analyse dynamique ;
- configuration de la communication entre MobSF et l'emulateur ;
- detection des applications presentes sur l'appareil ;
- lancement de l'analyse dynamique de DIVA ;
- utilisation de l'onglet Frida avec injection de scripts pendant l'execution.

## Remarque sur l'etape 7
Les captures montrent que l'environnement de test avance a bien ete mis en place et que l'analyse dynamique avec Frida a ete lancee.
En revanche, les manipulations manuelles demandees a l'etape 7 (modifier plusieurs inputs dans DIVA, observer les changements en direct, tester plusieurs relances et exporter un rapport dynamique complet) restent a completer selon le besoin du TP.

## Captures retenues
Les images conservees dans ce dossier correspondent uniquement aux etapes coherentes avec le travail observe :

- connexion ADB ;
- demarrage de l'emulateur ;
- ouverture de MobSF ;
- build de DIVA ;
- analyse statique ;
- preparation de l'analyse dynamique ;
- liaison MobSF / emulateur ;
- ecran d'analyse dynamique avec Frida.

## Conclusion
Le socle technique necessaire pour l'etape 7 a ete mis en place et DIVA a deja ete chargee dans MobSF en mode statique et dynamique. Les captures montrent un environnement fonctionnel et une instrumentation Frida deja activee sur l'application.


<img width="1834" height="983" alt="Capture d&#39;écran 2026-05-02 101352" src="https://github.com/user-attachments/assets/2fc0f6ad-83a0-41bb-8aac-8e902765f45d" />

