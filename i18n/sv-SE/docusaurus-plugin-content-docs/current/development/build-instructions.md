# Bygg instruktioner

Det här dokumentet beskriver hur man bygger Universal Media Server från källfilerna.

_Viktig notering:_
Förbyggda Universal Media Server-versioner kan laddas ner från: http://www.universalmediaserver.com/ så du behöver INTE köra dessa steg som en allmän användare.

Följande programvarupaket krävs:

- Java JDK 17 (JRE räcker inte)
- Git
- Maven
- [MediaInfo](https://mediaarea.net/en/MediaInfo/Download)

# Korta instruktioner

Om alla nödvändiga programpaket är installerade kommer följande kommandon att göra det
ladda ner de senaste källorna och bygg UMS:

```bash
git-klon https://github.com/UniversalMediaServer/UniversalMediaServer.git
cd universalmediaserver
mvn-paket -P PACKAGENAME
```

Där `PACKAGENAME` är namnet på måloperativsystemet: `windows`, `macos`, `macos-arm`, `macos-pre1015` eller `linux-*`, där `*` är arkitekturen; en av: "x86", "x86_64", "arm64", "armel" eller "armhf"

Resultatet kommer att byggas i "target"-katalogen:

- Windows: `UMS-setup.exe`
- Linux: `UMS-linux-generic-x.xx.x.tar.gz`
- macOS: `UMS-setup-macosx-x.xx.x.tar.gz`

# Fullständiga instruktioner

Först måste all nödvändig programvara installeras:

## 1. Ladda ner och installera Java JDK 17

Se https://bell-sw.com/pages/downloads/#/java-17-lts

## 2. Ladda ner och installera Git

Se https://git-scm.com/

## 3. Ladda ner och extrahera Maven

Se http://maven.apache.org/

## 4. Ställ in miljövariabler

### Windows

Skapa nya variabler eller lägg till värdet om variabeln redan finns:

- Nivå: System, variabel: `JAVA_HOME`, värde: JDK-installationsplats
- Nivå: Användare, variabel `M2_HOME`, värde: Maven extrahera plats
- Nivå: Användare, variabel `M2`, värde: `%M2_HOME%\bin`
- Nivå: Användare, variabel 'PATH', värde '%M2%'

### Linux

Inget att göra.

### macOS

Inget att göra.

## 5. Ladda ner UMS-källkoden

```bash
git-klon https://github.com/UniversalMediaServer/UniversalMediaServer.git
cd universalmediaserver
```

## 6. Uppdatera till den senaste källan (valfritt)

```bash
git pull
```

## 7. Kompilera den senaste versionen av UMS

```bash
mvn-paket -P PACKAGENAME
```

Där `PACKAGENAME` är namnet på måloperativsystemet: `windows`, `macos`, `macos-arm`, `macos-pre1015` eller `linux-*`, där `*` är arkitekturen; en av: "x86", "x86_64", "arm64", "armel" eller "armhf"

Du kan också ange en valfri flagga om du vill hoppa över nedladdning av binärer, vilket kan vara användbart för att påskynda byggtiden, särskilt på Windows och Linux:

```bash
mvn-paket -P PACKAGENAME -Doffline=true
```

De resulterande binärfilerna kommer att byggas i "target"-katalogen:

- Windows: `UMS-setup.exe`
- Linux: `UMS-linux-generic-x.xx.x.tar.gz`
- macOS: `ums-x.xx.x-SNAPSHOT-distribution/Universal Media Server.app`

## Automatiska byggen

Dessa två sista kommandon kan enkelt automatiseras med hjälp av ett skript, t.ex.:

### Windows

```bash
rem build-UMS.bat
starta /D universalmediaserver /wait /b git pull
starta /D universalmediaserver /wait /b mvn-paket
```

### Linux, macOS &c.

```bash
#!/bin/sh
# build-UMS.sh
cd universalmediaserver
git pull
mvn paket
```

# Förpackning och korssammanställning

Det här avsnittet förklarar hur det är möjligt att kompilera och paketera för ett system på ett annat.

## Bygga Windows-binärfiler

Windows-installationsprogram (`UMS-setup.exe`) och Windows körbara (`UMS.exe`) kan byggas på icke-Windows-plattformar.

Först och främst måste du ha `makensis`-binären installerad. På Debian/Ubuntu,
detta kan göras med:

```bash
sudo apt-get installera nsis
```

Sedan måste `NSISDIR`-miljön ställas in på den **absoluta sökvägen** till
`nsis` katalog. Detta kan antingen ställas in per kommando:

```bash
NSISDIR=$PWD/src/main/external-resources/third-party/nsis mvn ...
```

Antingen:

- Tillfälligt i det nuvarande skalet:
    ```bash
    export NSISDIR=$PWD/src/main/external-resources/third-party/nsis
    mvn...
    ```
- Eller permanent:
    ```bash
    # dessa två kommandon behöver bara köras en gång
    echo "export NSISDIR=$PWD/src/main/external-resources/third-party/nsis" >> ~/.bashrc
    källa ~/.bashrc
    
    mvn...
    ```

För korthetens skull antar följande exempel att den redan har ställts in.

Windows-installationsprogrammet kan nu byggas med ett av följande kommandon:

### På Linux och macOS

```bash
mvn-paketet -P system-makensis, windows
```

## Att bygga en Linux-tarball

### På Windows och macOS

```bash
mvn-paket -P linux-*
```

där "\*" är en av: x86, x86_64, arm64, armel eller armhf

## Bygger macOS-diskavbildningen

### På Windows och Linux

```bash
mvn-paket -P macos
hdiutil create -volname "Universal Media Server" -srcfolder target/ums-*-distribution UMS.dmg
```

## Bygger installationsprogrammet för macOS-guiden

1. Bygg UMS
2. Installera http://s.sudre.free.fr/Software/Packages/about.html
3. Ställ in en variabel som lagrar katalogsökvägen för byggdistributionsfilen, t.ex.

```bash
export UMS_DIST_FOLDER="/Users/dev/ums/target/ums-7.3.1-SNAPSHOT-distribution/Universal Media Server.app"
export UMS_LOGO_FILE="/Users/dev/ums/src/main/external-resources/third-party/nsis/Contrib/Graphics/Wizard/win.png"
```

4. Ersätt önskad sökväg inuti .pkgproj-filen

```bash
sed -i '' "s#UMS_DIST_FOLDER#$UMS_DIST_FOLDER#g" src/main/assembly/osx-installer.pkgproj
sed -i '' "s#UMS_LOGO_FILE#$UMS_LOGO_FILE#g" src/main/assembly/osx-installer.pkgproj
```

5. Bygg .pkg installationsprogram. Detta kommer att matas ut till `/target/Universal Media Server.pkg`

```bash
/usr/local/bin/packagesbuild src/main/assembly/osx-installer.pkgproj
```

# Snabba byggen

Vi har snabbbyggda skript som rekommenderas under utveckling för snabb
iteration. Skripten kommer att kompilera Java-koden, placera den i standardinstallationen
katalogen och kör programmet, vilket stänger alla befintliga instanser av UMS.

Det borde fungera för 64-bitars Windows och macOS. Kan enkelt utökas för andra om så önskas.

```bash
mvn verify -P quickrun-* -DskipTests
```

Där `*` är `macos` eller `windows`
