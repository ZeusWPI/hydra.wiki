## SDK & emulator instructions
Can be found [here](http://developer.android.com/sdk/installing/index.html)

## Netbeans
1. Clone the source into a folder
2. Fire up Netbeans
3. Install the [nbandroid](http://www.nbandroid.org/p/installation.html) plugins
4. Choose File > Open Project
5. Navigate to the local sources > android > libs
6. Choose the ab-sherlock-2.0 folder
7. Click 'Open', the project gets imported as a Maven project
8. Locate the pom.xml file and delete it, the project should automaticly be converted to a normal Android project
9. Richt click on the project name, choose options, set build target to the highest Google API
10. Click accept
11. Choose File > Open Project
12. Navigate to the local sources
13. Choose the android folder and click open. The project should get gets imported as a normal Android project
14. Click right on the Actionbarsherlock project and choose for clean & build
15. Do the same for the Hydra project
16. You should now be able to run the app

## Eclipse
1. Clone the source into a folder
2. Fire up Eclipse
3. Install the Android plugins
4. Choose File > Import... > Existing Projects into Workspace
5. Select root directory: local sources > android > libs
6. Choose the ab-sherlock-2.0, FacebookSDK and StickyListHeaders_lib projects
7. Click 'Open', the project gets imported
8. Richt click on the project name, choose options, set build target to the highest Google API
9. Click accept
4. Choose File > Import... > Existing Projects into Workspace
11. Navigate to the local sources
12. Choose the android folder and click open
13. Do the same for the Hydra project
14. You should now be able to run the app

If you still get errors: check if the compiler compliance level is 1.6 (instead of the default 1.5):
Righclick on the project > properties > java compiler > compiler compliance level. (This fixes the "should override supertype methode" + "implements method" error)

Furthermore, if the libraries are not found: rightclick > properties > Android > Java Build Paths > Projects (tab) > add > add all.  