**[English and French version below]**

# Installation Guide
This page describes the installation of ShanoirUploader (shup),
starting from version **[v2.6.5](https://github.com/fli-iam/shanoir-ng/releases/tag/SHUP_v2.6.5)** (previous versions from v6.0.3 to v9.0.0 are mentioned at the bottom of the page).

## Introduction
ShanoirUploader is written in Java. Following the slogan of Java, write once run everywhere,
it runs on Windows, MacOS and Linux.

## Requirements
* You may require Administrator rights on your machine to do the installation.
* Executables files (.exe, .dmg, or .deb) already contain Java environment in their packaging, no need to install Java.

## Installation Procedure
<img width="939" height="332" alt="Capture d’écran 2026-11-13 à 16 20 18" src="https://github.com/user-attachments/assets/53b8588a-251c-42ad-b945-ccabca3190c0" />

- Download the ShanoirUploader-x.x.x packaging file corresponding to your system (.exe for Windows, .deb for Linux/Debian and .dmg for Mac OS) from the [release page](https://github.com/fli-iam/shanoir-ng/releases).

- Run the executable file and follow the instructions.

- When the installation is finished, open ShanoirUploader, you should see the startup screen asking you to choose a profile. 


> [!WARNING]
> The .exe and .dmg executables are not yet signed by INRIA, on Windows systems, if Microsoft Defender Smartscreen shows a warning pop-up you may need to click on "More info" and then "Run anyway".

> [!IMPORTANT]
> for the **OFSEP studies** and for users with Mac OSX or Linux, please use the following command:
> `chmod 755 ~/.su_v{x.x.x}/pseudonymus/MacOSX/PseudonymusShanoir`
> This allows PseudonymusShanoir program to be executed by ShanoirUploader.


**Now the configuration starts.**

# Configuration
All configurations for ShUp can be done using the graphical user interface.

## Proxy
While starting ShUp tries to reach an outside URL, e.g. https://shanoir-ofsep.irisa.fr to access to
Shanoir Ofsep server. 
If this access fails (error found) the proxy configuration window appears:

<img width="413" height="434" alt="Capture d’écran 2026-11-13 à 15 31 33" src="https://github.com/user-attachments/assets/be12edb5-fb6a-4052-8f18-12267cb797d2" />

Please enter your proxy properties and click on save.

## Profile Selection
<img width="400" height="364" alt="Capture d’écran 2026-11-13 à 15 30 00" src="https://github.com/user-attachments/assets/81d9c984-3cf6-42cb-98c4-2787cf3926e1" />

- Profile OFSEP: https://shanoir-ofsep.irisa.fr
- Profile Neurinfo: https://shanoir.irisa.fr

If you click on "Save Profile" the selected profile will be saved and this screen will be passed on next startup.

## Shanoir Server
<img width="400" height="545" alt="Capture d’écran 2026-11-13 à 15 46 24" src="https://github.com/user-attachments/assets/5ffb6c81-4b8b-495b-b666-74a5bba0de59" />

Please enter the login and password of your Shanoir server account depending on the profile selected.
Now ShUp is up and running and you will see the full window.

## PACS
If you want to connect to the PACS use the following steps:

<img src="https://github.com/fli-iam/shanoir-ng/blob/develop/docs/ShanoirUploader/ShUp-Install-5-EN.png" width="320">
<img src="https://github.com/fli-iam/shanoir-ng/blob/develop/docs/ShanoirUploader/ShUp-Install-6-EN.png" width="320">

Your PACS admin will have to enter a new AET on using either your IP address OR the name of your local machine.
The name of the local machine is better in case of dynamic IP usage.
Please do not forget to activate "c-move", that ShanoirUploader can actually download the images from the Pacs.

> [!TIP]
> Always set the local IP address as local.dicom.server.host, instead of localhost!

> [!TIP]
> If your PACS does not support PatientRoot queries, e.g. like Telemis PACS, please use studyDescription or
studyDate for the query. ShanoirUploader sends a StudyRoot query in case study attributes only are used, PatientRoot
otherwise.

> [!TIP] 
> For GE Healthcare PACS it might happen, that the DICOM server echo does NOT work, even with the correct
configuration. In that case please edit the file dicom_server.properties and test with querying the pacs directly.

## Old versions of ShanoirUploader (from v6.0.3 to v9.0.0)

Previous versions of ShanoirUploader were not packaged as executables and do not include a JRE.

**Java must be installed on your computer in order to run those versions.**

* ShanoirUploader 9.0.0 or later v2.6.+ requires **Java 21** installed.
* ShanoirUploader 8.0.0 requires **Java 17** installed.
* ShanoirUploader 7.0.1 requires Java 8 or 11 (depending on date).
* ShanoirUploader 6.0.0 requires Java 8.
* Until today the choice of the Java Runtime
Environment (JRE) from OpenJDK is recommended as it supports our SSL certificates provider. See here an example how to
install: [OpenJDK Installation](https://openjdk.org/install/).
* **ATTENTION**: for the **[OFSEP project](https://ofsep.org)**, using version **"shanoir-uploader-v7.0.1_2021_04_13"** of ShanoirUploader PLEASE INSTALL **Java 8**!!!
Java 21 is required for the latest version on GitHub. The OFSEP version will not work with Java 11; and require extra
configuration with Java 9 or Java 10 ("--add-modules java.xml.bind"). This is related to the evolution of Java:
JAXB libraries, used by ShUp, have been deactivated by default in Java 9 and Java 10 and entirely removed in Java 11+.
* Please set your **JAVA_HOME** (System Preferences - Env variables) to the folder of the Java installation.
* Please verify, e.g. with _**java -version**_, that you are using a supported version.

### Installation Package (replace x.x.x with your version)
ShanoirUploader is shared in the archive : **shanoir-uploader-x.x.x.zip**. The zip file contains 3 files:
* shanoir-uploader-x.x.x-jar-with-dependencies.jar
* start-shup-**linux-mac**-java.sh
* start-shup-**windows**-java.bat
![](https://github.com/fli-iam/shanoir-ng/blob/develop/docs/ShanoirUploader/ShUp-Install_1.png)

Just copy the folder with the 3 files to any place on your machine, as examples:
- Windows: _**C:∖Users∖your_user∖**_
- MacOS: _**/Applications**_

Depending on your operating system you can now run ShanoirUploader using either:
- Windows: start-shup-**windows**-java.bat (double-click on .bat)
- MacOS/Linux: start-shup-**linux-mac**-java.sh

> [!WARNING]
> On Windows!!** do not click on JAR shanoir-uploader-6.0.3-jar-with-dependencies.jar, but on .BAT

------------------------------------------------------------------------------------------------------------------------------------------

# Guide d'installation
Cette page décrit l'installation de ShanoirUploader, à partir de la version **[v2.6.5](https://github.com/fli-iam/shanoir-ng/releases/tag/SHUP_v2.6.5)**  (les anciennes versions depuis la v6.0.3 jusqu'à la v9.0.0 sont mentionnées en bas de page).

## Introduction
ShanoirUploader est écrit en Java. Suivant le slogan de Java, "write once run everywhere",
il fonctionne sur Windows, MacOS et Linux.

## Prérequis
* Vous pouvez avoir besoin des droits d'administrateur sur votre machine pour effectuer l'installation
* Les fichiers exécutables (.exe, .dmg, or .deb) contiennent un environnement Java, vous n'avez pas besoin d'installer Java.

## Procédure d'installation
<img width="939" height="332" alt="Capture d’écran 2026-11-13 à 16 20 18" src="https://github.com/user-attachments/assets/834d9a65-8071-42e8-85ce-47cfeaa1a820" />

- Téléchargez un des fichiers ShanoirUploader-x.x.x correspondant à votre système d'exploitation (.exe pour Windows, .deb pour Linux/Debian et .dmg pour Mac OS) depuis la [page des releases](https://github.com/fli-iam/shanoir-ng/releases).

- Lancez l'exécutable et suivez les instructions.

- Une fois l'installation terminée, lancez ShanoirUploader. Vous devriez voir l'écran ShanoirUploader vous demandant de choisir un profil utilisateur.


> [!WARNING]
> Les fichiers .exe and .dmg ne sont pas encore signés par l'INRIA, sur Windows, si Microsoft Defender Smartscreen vous met en garde lors de l'installation vous devez cliquer sur "Informations complémentaires" puis sur "Exécuter quand même".


> [!IMPORTANT] 
> Pour l'étude OFSEP et pour les utilisateurs avec Mac OSX ou Linux, veuillez utiliser la commande:
> `chmod 755 ~/.su_v{x.x.x}/pseudonymus/MacOSX/PseudonymusShanoir`
> Cela permet au programme PseudonymusShanoir d'être exécuté par ShanoirUploader.

**Maintenant la configuration démarre.**

# Configuration
Toutes les configurations pour ShUp peuvent être effectuées à l'aide de l'interface utilisateur graphique.

## Proxy
Lors du démarrage de ShUp, il essaie d'atteindre une URL externe, par ex. https://shanoir-ofsep.irisa.fr pour accéder à
Serveur Shanoir. Si cet accès échoue (erreur trouvé), la fenêtre de configuration du proxy apparaît:

<img width="413" height="434" alt="Capture d’écran 2026-11-13 à 15 31 33" src="https://github.com/user-attachments/assets/be12edb5-fb6a-4052-8f18-12267cb797d2" />

Veuillez entrer vos propriétés de proxy et cliquez sur enregistrer.

## Selection de profile
<img width="400" height="364" alt="Capture d’écran 2026-11-13 à 15 30 00" src="https://github.com/user-attachments/assets/81d9c984-3cf6-42cb-98c4-2787cf3926e1" />

- Profile OFSEP: https://shanoir-ofsep.irisa.fr
- Profile Neurinfo: https://shanoir.irisa.fr

Cliquez sur "Sauvegarder le profil" afin de choisir un profil par défaut et passer cette étape au prochain lancement.

## Shanoir Server
<img width="400" height="545" alt="Capture d’écran 2026-11-13 à 15 46 24" src="https://github.com/user-attachments/assets/5ffb6c81-4b8b-495b-b666-74a5bba0de59" />

Veuillez saisir l'identifiant et le mot de passe de votre compte serveur Shanoir en fonction du profil sélectionné.
Maintenant, ShUp est opérationnel et vous verrez la fenêtre complète.

## PACS
Si vous souhaitez vous connecter au PACS, procédez comme suit:

<img src="https://github.com/fli-iam/shanoir-ng/blob/develop/docs/ShanoirUploader/ShUp-Install-5-FR.png" width="320">
<img src="https://github.com/fli-iam/shanoir-ng/blob/develop/docs/ShanoirUploader/ShUp-Install-6-FR.png" width="320">

Votre administrateur PACS devra entrer un nouvel AET en utilisant soit votre adresse IP OU le nom de votre machine locale.
Le nom de la machine locale est meilleur en cas d'utilisation IP dynamique.
N'oubliez pas d'activer "c-move" pour que ShanoirUploader puisse réellement télécharger les images depuis les Pacs.

> [!TIP]
> Définissez toujours l'adresse IP locale comme local.dicom.server.host, au lieu de localhost!

> [!TIP]
> Si votre PACS ne prend pas en charge les requêtes PatientRoot, par ex. comme Telemis PACS, veuillez utiliser studyDescription ou
studyDate pour la requête. ShanoirUploader envoie une requête StudyRoot dans le cas où seuls les attributs d'étude sont utilisés, PatientRoot autrement.

> [!TIP]
> Pour GE Healthcare PACS, il peut arriver que l'écho du serveur DICOM ne fonctionne PAS, même avec le bon
configuration. Dans ce cas, veuillez éditer le fichier dicom_server.properties et tester en interrogeant directement les pacs.

## Anciennes versions de ShanoirUploader (de la v2.6.5 à la v9.0.0)

Les anciennes versions de ShanoirUploader ne contiennent pas de fichiers exécutables et n'incluent donc pas de JRE.

**Java doit être installé sur votre ordinateur pour lancer ces versions.**

* ShanoirUploader 9.0.0 ou les versions plus récentes 2.6.+ nécessitent maintenant **Java 21** installé.
* ShanoirUploader 8.0.0 nécessite **Java 17**.
* ShanoirUploader 7.0.1 nécessite Java 8 ou 11 (en fonction de date).
* ShanoirUploader 6.0.0 nécessite Java 8.
* JIl est recommandé d'installer un Java Runtime Environement (JRE) [OpenJDK](https://jdk.java.net/archive/) car il supporte nativement notre fournisseur de certificats SSL.
Voir ici un exemple comment installer: [OpenJdk Installation](https://openjdk.org/install/).
* **ATTENTION** : pour le [projet OFSEP](https://ofsep.org), en utilisant la version **"shanoir-uploader-v7.0.1_2021_04_13"** de ShanoirUploader VEUILLEZ INSTALLER **Java 8** !!! Java 17 est requis pour la dernière version sur GitHub. La version OFSEP ne fonctionnera pas avec Java 11 ; et nécessitent une configuration supplémentaire avec Java 9 ou Java 10 ("--add-modules java.xml.bind"). Ceci est lié à l'évolution de Java : les bibliothèques JAXB, utilisées par ShUp, ont été désactivées par défaut dans Java 9 et Java 10 et entièrement supprimées dans Java 11+.
* Veuillez définir votre **JAVA_HOME** (System Preferences - Env variables) vers le dossier d'installation de Java.
* Veuillez vérifier, par ex. avec _**java -version**_, que vous utilisez la bonne version

### Package d'installation (x.x.x à remplacer avec la version)
ShanoirUploader est contenu dans le fichier: **shanoir-uploader-x.x.x.zip**. Le fichier zip contient 3 fichiers:
* shanoir-uploader-x.x.x-jar-with-dependencies.jar
* start-shup-**linux-mac**-java.sh
* start-shup-**windows**-java.bat
![](https://github.com/fli-iam/shanoir-ng/blob/develop/docs/ShanoirUploader/ShUp-Install_1.png)

### Via l'archive .zip
Copiez simplement le dossier contenant les 3 fichiers à n'importe quel endroit de votre machine, comme exemples:
- Windows: _**C:∖Users∖nom_de_utilisateur∖**_
- MacOS: _**/Applications**_

En fonction de votre système d'exploitation, vous pouvez désormais exécuter ShanoirUploader en utilisant:
- Windows: start-shup-**windows**-java.bat (double-clique sur Windows)
- MacOS/Linux: start-shup-**linux-mac**-java.sh

> [!WARNING]
> Sous Windows !!** ne cliquez pas sur JAR shanoir-uploader-6.0.3-jar-with-dependencies.jar, mais sur .BAT