The following instructions guide you to clone Kustvakt via Git and import its sub-projects into Eclipse.

1. Go to your git directory (or create one)

2. Run `git clone https://github.com/KorAP/Kustvakt.git`

   <img src="https://github.com/KorAP/Kustvakt/wiki/git-clone.png" width="550">

3. Run Eclipse. On the top right menu, navigate to `File` > Click `Import`

4. Under Maven, select `Existing Maven Project` > Click `Next`

   <img src="https://github.com/KorAP/Kustvakt/wiki/eclipse-import-maven-project.png" width="450">

5. Set the Kustvakt project directory as the root directory > Select all sub-projects > Click `Finish`

   <img src="https://github.com/KorAP/Kustvakt/wiki/eclipse-import-sub-projects.png" width="450">

6. Done! The Kustvakt sub-projects has been added to Eclipse.

   <img src="https://github.com/KorAP/Kustvakt/wiki/eclipse-project-explorer.png" width="350">

   Notice that the projects still have errors, because it is still necessary to [install lombok](https://github.com/KorAP/Kustvakt/wiki/Installing-Lombok) and [set up the annotation processor](https://github.com/KorAP/Kustvakt/wiki/Setting-Annotation-Processor).
