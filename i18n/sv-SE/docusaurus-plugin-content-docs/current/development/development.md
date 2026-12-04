# Utveckling

Det här dokumentet förklarar hur du gör och kör dina egna ändringar.

## Gafflar koden till din maskin

GitHub gör det väldigt enkelt för utvecklare att dela sin egen version av de officiella UMS-källorna för att lägga till sina egna tweaks eller funktioner. GitHub underlättar att skicka in dessa funktioner som "Pull Requests" till det officiella UMS-utvecklingsteamet.

- [Konfigurera din maskin för GitHub-utveckling](https://support.github.com/)

- Gå till [GitHub UMS-repo](https://github.com/universalmediaserver/universalmediaserver) och tryck på "Fork"-knappen uppe till höger.

- Klona det nya GitHub-repoet till din lokala maskin. Klonens URL kan ses
  på huvudsidan i ditt arkiv. Det borde vara något sånt här
  (ersätt DITT NAMN med ditt faktiska GitHub-namn):

      git clone git@github.com:DITT NAMN/universalmediaserver.git DITT NAMN

Du har nu det nya arkivet på din lokala dator.

## Utveckling med IDE

### [VS-kod](https://code.visualstudio.com/)

Detta är vår rekommenderade redigerare eftersom den är bra på att hantera både Java och TypeScript, våra två huvudspråk.

#### Java-server

När du har öppnat koden kommer du förmodligen att se några rekommendationer för tillägg att installera, som `Extension Pack for Java`. Installera det/dem.
När det är installerat och konfigurerat kan du köra Java-servern genom att klicka upp på "Kör -> Starta felsökning", och ladda om den med "Kör -> Starta om felsökning". Dessa kommandon bör slutföras inom 1 sekund, för ett snabbt utvecklingsarbetsflöde.

#### Webbläsargränssnitt

Om du vill göra ändringar i våra webbläsargränssnitt behöver du även köra React-servern som tar hand om att kompilera och servera TypeScript-koden.

I VS Code kan du gå in i `Kommandopaletten` och filtrera på `Debug: Select and Start Debugging` och välj `Starta webbgränssnitt`. Den kommer automatiskt att ladda om alla ändringar du gör i React-filerna.

För ett manuellt arbetsflöde kan du gå in i mappen `react-client` och köra `yarn` för att ladda ner nödvändiga beroenden. Sedan är det bara att köra `yarn dev` som ska öppna webbspelaren i webbläsaren och automatiskt kompilera eventuella kodändringar du gör.

För webbinställningsgränssnittet kan du öppna `react-client/package.json` och ändra proxyporten från `9002` till `9001`. Nu ska `yarn dev` tjäna webbinställningarna istället för webbspelaren.

### [Eclipse](http://www.eclipse.org/downloads/)

- Installera plugin-programmet m2e Eclipse (http://eclipse.org/m2e/)

- Installera plugin-programmet EGit Eclipse (http://eclipse.org/egit/)

- I Eclipse väljer du menyn "Fönster > Visa vy > Git Repositories". Sedan
  välj "Fönster > Navigation > Visa vymeny", välj "Lägg till ett arkiv".
  Bläddra efter katalogen där du klonade ditt arkiv och tryck på
  "Sök"-knappen. Välj ditt gaffelförråd och tryck på "OK".
  Förvaret bör visas i Git Repositories-vyn.

- Tryck på höger musknapp på förvaret och välj "Importera Maven
  Projekt" från menyn. Välj projektet "/pom.xml" och tryck på "Slutför".

  Obs: om ett projekt med samma namn redan finns, klicka på "Avancerat" och
  ställ in "Namnmall" till `[artifactId]-DITT NAMN` (ersätt DITT NAMN med
  ditt GitHub-namn). Tryck sedan på "Slutför".

Du ser nu källorna i Eclipse, men projektet saknar fortfarande "Git"
naturen. Det är med andra ord inte bundet till det lokala förvaret ännu. Detta betyder
du kan inte utföra några Git-åtgärder från Eclipse ännu. Lägg till den saknade anslutningen
genom att dela projektet:

- Tryck på höger musknapp på det nyskapade projektet och välj
  menyn "Team > Dela projekt...". Välj "Git" och tryck på "Nästa >".
  Markera kryssrutan "Använd eller skapa arkiv i projektets överordnade mapp"
  och se till att projektet är valt. Tryck sedan på "Slutför".

Verifiera att ditt projekt nu är under Git-kontroll. Tryck på höger mus
knappen på projektet och under "Team" ser du nu alla alternativ att arbeta med
Git.

Du kan bygga UMS från Eclipse:

- Skapa en ny körkonfiguration under "Kör > Kör konfigurationer...", höger
  musknapp på "Maven Build", välj "New", Namn: `Build UMS`, Mål:
  `paket`. Välj fliken "JRE" och lägg till följande VM-argument
  `-Xmx1500m -XX:MaxPermSize=256m`. Tryck slutligen på knappen "Ansök".

Du kommer att vilja köra UMS från Eclipse medan du utvecklar. Så här gör du:

- Skapa en ny körkonfiguration under "Kör > Kör konfigurationer...", höger
  musknapp på "Maven Build", välj "Ny", Namn: `Kör UMS`, Base
  katalog: `${project_loc}`, Mål: "test", Profiler: `run-from-eclipse`.
  Välj fliken "JRE" och lägg till VM-argument `-Xmx1500m -XX:MaxPermSize=256m`.
  Tryck slutligen på knappen "Ansök".

Du är nu redo att börja utvecklas!

När du är nöjd med dina ändringar kan du överlåta dem till din lokala
repository från Eclipse med höger musknapp, "Team > Commit...".

När du är nöjd med dina åtaganden och vill publicera dem till din
repository på GitHub kan du trycka på höger musknapp på projektet och
välj "Team > Push to Upstream".

## Bidrar med din förändring till oss

Om du vill bidra till UMS-projektet kan du skicka en "Pull Request" till utvecklingsteamet. Se [Creating a Pull Request](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request) för mer information.