# Utveckling

Här får du lära dig att göra egna ändringar i koden och provköra dem.

## Skapa en egen fork och hämta koden till datorn

På GitHub kan du skapa en egen kopia av UMS-projektet, en så kallad fork, där du kan göra ändringar och lägga till funktioner. Du kan sedan skicka in ändringarna till UMS-utvecklarna med en pull request på GitHub.

- [Förbered din dator för utveckling med GitHub](https://support.github.com/)

- Öppna [UMS-projektet på GitHub](https://github.com/universalmediaserver/universalmediaserver) och klicka på `Fork` uppe till höger.

- Klona ditt nya GitHub-arkiv till datorn. Adressen för kloning finns på arkivets startsida. Kommandot ser ut ungefär så här (ersätt YOURNAME med ditt användarnamn på GitHub):

        git clone git@github.com:YOURNAME/universalmediaserver.git YOURNAME

Du har nu det nya arkivet på din lokala dator.

## Utveckling i en utvecklingsmiljö

### [VS Code](https://code.visualstudio.com/)

Vi rekommenderar den här redigeraren eftersom den har bra stöd för både Java och TypeScript, de två språk vi använder mest.

#### Java-server

När du öppnar koden får du troligen förslag på tillägg, till exempel `Extension Pack for Java`. Installera de föreslagna tilläggen.
När tilläggen är installerade och konfigurerade kan du starta Java-servern genom att välja `Run -> Start Debugging` i menyn högst upp. Välj `Run -> Restart Debugging` för att starta om den. Kommandona bör gå på mindre än en sekund så att du snabbt kan prova dina ändringar.

#### Webbläsargränssnitt

Om du vill ändra webbgränssnitten behöver du också köra React-servern, som kompilerar TypeScript-koden och gör den tillgänglig i webbläsaren.

Öppna kommandopaletten (`Command Palette`) i VS Code, sök efter `Debug: Select and Start Debugging` och välj `Launch web interface`. När du ändrar React-filerna läses de automatiskt in på nytt.

Om du vill göra detta manuellt kan du gå till mappen `react-client` och köra `yarn` för att hämta de beroenden som behövs. Kör sedan `yarn dev`. Då öppnas webbspelaren i webbläsaren och dina kodändringar kompileras automatiskt.

Om du vill arbeta med inställningarna i webbgränssnittet kan du öppna `react-client/package.json` och ändra proxyporten från `9002` till `9001`. Nu bör `yarn dev` visa webbinställningarna i stället för webbspelaren.

### [Eclipse](http://www.eclipse.org/downloads/)

- Installera tillägget m2e för Eclipse (http://eclipse.org/m2e/)

- Installera tillägget EGit för Eclipse (http://eclipse.org/egit/)

- Välj ”Window > Show View > Git Repositories” i Eclipse. Välj sedan ”Window > Navigation > Show View Menu” och därefter ”Add a Repository”.
  Bläddra till katalogen där du klonade arkivet och klicka på ”Search”. Välj din fork och klicka på ”OK”.
  Arkivet bör nu visas i vyn Git Repositories.

- Högerklicka på arkivet och välj ”Import Maven Projects” i menyn. Välj projektet ”/pom.xml” och klicka på ”Finish”.

  Om det redan finns ett projekt med samma namn klickar du på ”Advanced” och anger `[artifactId]-YOURNAME` under ”Name template”. Ersätt YOURNAME med ditt användarnamn på GitHub. Klicka sedan på ”Finish”.

Nu ser du källkoden i Eclipse, men projektet saknar ännu stöd för Git. Projektet är alltså ännu inte kopplat till det lokala Git-arkivet. Därför kan du ännu inte använda Git-kommandon från Eclipse. Anslut projektet till arkivet genom att dela det:

- Högerklicka på det nya projektet och välj ”Team > Share Project...”. Välj ”Git” och klicka på ”Next >”.
  Markera rutan ”Use or create repository in parent folder of project” och kontrollera att projektet är markerat. Klicka sedan på ”Finish”.

Kontrollera att projektet nu versionshanteras med Git. Högerklicka på projektet. Under ”Team” hittar du nu alla Git-kommandon.

Du kan bygga UMS från Eclipse:

- Gå till ”Run > Run Configurations...”, högerklicka på ”Maven Build” och välj ”New”. Ange `Build UMS` som namn och `package` under ”Goals”. Öppna fliken ”JRE” och lägg till följande VM-argument: `-Xmx1500m -XX:MaxPermSize=256m`. Klicka till sist på ”Apply”.

Under utvecklingen kan du även köra UMS direkt från Eclipse. Så här gör du:

- Gå till ”Run > Run Configurations...”, högerklicka på ”Maven Build” och välj ”New”. Ange `Run UMS` som namn, `${project_loc}` under ”Base directory”, ”test” under ”Goals” och `run-from-eclipse` under ”Profiles”.
  Öppna fliken ”JRE” och lägg till VM-argumenten `-Xmx1500m -XX:MaxPermSize=256m`.
  Klicka till sist på ”Apply”.

Nu kan du börja utveckla!

När du är nöjd med ändringarna kan du spara dem i ditt lokala Git-arkiv genom att högerklicka i Eclipse och välja ”Team > Commit...”.

När du vill publicera dina lokala ändringar i arkivet på GitHub högerklickar du på projektet och väljer ”Team > Push to Upstream”.

## Skicka in dina ändringar till projektet

Du kan bidra till UMS genom att skicka en pull request till utvecklingsteamet. Läs mer om [hur du skapar en pull request](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request).