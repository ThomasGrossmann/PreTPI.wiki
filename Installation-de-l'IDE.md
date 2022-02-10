
### *Partie 2 - Installation des outils*
>Cette partie va contenir quelques détails sur les outils installés.

#### *GIT*
>Dernière version de GIT installée avec Chocolatey (choco install git).

- Version : 2.35.1.windows.2

#### *Flutter*
>Flutter est un SDK à télécharger depuis le site des développeurs.<br>
https://docs.flutter.dev/get-started/install/windows

- Télécharger le SDK
- Extraire le contenu du .zip (idéalement ailleurs que dans C:\Program Files\)

#### *Android Studio*
>https://developer.android.com/studio

Ce qui est installé de base avec Android Studio :
- Android Emulator
- Android SDK Build-Tools 32
- Android SDK Build-Tools 32.1-rc1
- Android SDK Platform 32
- Android SDK Platform-Tools
- Android SDK Tools
- Intel x86 Emulator Accelerator (HAXM installer)
- SDK Patch Applier v4

Installation du plugin Flutter :
- Dans "Plugins", naviguer et installer "Dart" et "Flutter". Le plugin Flutter ne fonctionne qu'avec le plugin Dart déjà installé

Nouveau projet :
- Dans "Projects", "New Flutter Project"
- Dans "Flutter", entrer le chemin du SDK précédemment extrait
