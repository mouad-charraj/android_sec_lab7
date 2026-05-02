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

<img width="335" height="75" alt="Capture d&#39;écran 2026-05-01 134538" src="https://github.com/user-attachments/assets/dfda4bdd-ed4a-4bbc-86fa-07ed184627f3" />
<img width="1087" height="500" alt="Capture d&#39;écran 2026-05-01 141433" src="https://github.com/user-attachments/assets/fb4a60c0-83e9-4861-9a1d-b39abc8445d1" />
<img width="1108" height="574" alt="Capture d&#39;écran 2026-05-01 150059" src="https://github.com/user-attachments/assets/d58687ca-4a2a-4278-9590-7918c7d77a7f" />
<img width="1648" height="872" alt="Capture d&#39;écran 2026-05-01 150220" src="https://github.com/user-attachments/assets/99357aa2-b062-42b4-918a-79724f948388" />
<img width="1877" height="988" alt="Capture d&#39;écran 2026-05-01 150311" src="https://github.com/user-attachments/assets/b9bf1e3b-71c4-445d-a7cc-d00bae6be336" />
<img width="1221" height="388" alt="Capture d&#39;écran 2026-05-01 151722" src="https://github.com/user-attachments/assets/bfbdf0de-5579-4695-990b-1fc80a135bc7" />
<img width="1853" height="985" alt="Capture d&#39;écran 2026-05-01 160558" src="https://github.com/user-attachments/assets/d7cd2630-1fa1-4086-a638-fda97ab0bbd0" />
<img width="1062" height="284" alt="Capture d&#39;écran 2026-05-01 182445" src="https://github.com/user-attachments/assets/b869f294-563c-40d0-bf75-cc02bf6e7d12" />
<img width="1155" height="478" alt="Capture d&#39;écran 2026-05-01 183525" src="https://github.com/user-attachments/assets/07a8e453-b54b-4d51-a24d-79d0b3e52db1" />
<img width="479" height="42" alt="Capture d&#39;écran 2026-05-01 183536" src="https://github.com/user-attachments/assets/c28207a2-077e-4665-98a1-e65c235a493b" />
<img width="1839" height="983" alt="Capture d&#39;écran 2026-05-02 095949" src="https://github.com/user-attachments/assets/3e7cd674-bc54-4733-aeff-36d22bc62661" />
<img width="1777" height="976" alt="Capture d&#39;écran 2026-05-02 100257" src="https://github.com/user-attachments/assets/ef4b2973-2c62-4ccc-a6d4-aa5425ad0899" />

<img width="1834" height="983" alt="Capture d&#39;écran 2026-05-02 101352" src="https://github.com/user-attachments/assets/2fc0f6ad-83a0-41bb-8aac-8e902765f45d" />

