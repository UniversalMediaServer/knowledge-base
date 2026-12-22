# Bygginstruktioner

Här beskrivs hur du bygger Universal Media Server från källkoden.

_Viktigt:_
Om du bara vill använda Universal Media Server behöver du inte följa stegen nedan. Du kan ladda ner en färdig version från http://www.universalmediaserver.com/

Följande programvarupaket krävs:

- The Java JDK 25 (the JRE is not enough)
- Git
- Maven
- [MediaInfo](https://mediaarea.net/en/MediaInfo/Download)

# Korta instruktioner

När de nödvändiga paketen är installerade kan du hämta den senaste källkoden
och bygga UMS med följande kommandon:

```bash
git clone https://github.com/UniversalMediaServer/UniversalMediaServer.git universalmediaserver
cd universalmediaserver
mvn package -P PACKAGENAME
```

Ersätt `PACKAGENAME` med målplattformen: `windows`, `macos`, `macos-arm`, `macos-pre1015` eller `linux-*`. För Linux ersätter du `*` med processorarkitekturen: `x86`, `x86_64`, `arm64`, `armel` eller `armhf`.

De färdiga filerna finns i katalogen ”target”:

- Windows: `UMS-setup.exe`
- Linux: `UMS-linux-generic-x.xx.x.tar.gz`
- macOS: `UMS-setup-macosx-x.xx.x.tar.gz`

# Fullständiga instruktioner

Först måste all nödvändig programvara installeras:

## 1. Set up Java

### Windows & Linux

Install the relevant JDK from https://bell-sw.com/pages/downloads/?version=java-25&vtabs=true

### macOS

Install the relevant JDK **and** JRE from https://bell-sw.com/pages/downloads/?version=java-25&vtabs=true

## 2. Ladda ner och installera Git

Se https://git-scm.com/

## 3. Ladda ner och packa upp Maven

Se http://maven.apache.org/

## 4. Ange miljövariabler

### Windows

Skapa nya variabler eller lägg till värdet om variabeln redan finns:

- Systemvariabeln `JAVA_HOME`: ange sökvägen till katalogen där JDK är installerat
- Användarvariabeln `M2_HOME`: ange sökvägen till katalogen där du packade upp Maven
- Användarvariabeln `M2`: ange värdet `%M2_HOME%\bin`
- Användarvariabeln `PATH`: lägg till `%M2%`

### Linux

Inget att göra.

### macOS

Inget att göra.

## 5. Ladda ner UMS-källkoden

```bash
git clone https://github.com/UniversalMediaServer/UniversalMediaServer.git universalmediaserver
cd universalmediaserver
```

## 6. Uppdatera till den senaste källkoden (valfritt)

```bash
git pull
```

## 7. Kompilera den senaste versionen av UMS

```bash
mvn package -P PACKAGENAME
```

Where `PACKAGENAME` is the name of the target operating system: `windows`, `macos`, `macos-arm`, `macos-pre1015` or `linux-*`, where `*` is the architecture; one of: `x86_64`, `arm64`

Du kan lägga till en flagga för att hoppa över nedladdningen av binärfiler. Det kan förkorta byggtiden, särskilt på Windows och Linux:

```bash
mvn package -P PACKAGENAME -Doffline=true
```

De färdiga binärfilerna finns i katalogen ”target”:

- Windows: `UMS-setup.exe`
- Linux: `UMS-linux-generic-x.xx.x.tar.gz`
- macOS: `ums-x.xx.x-SNAPSHOT-distribution/Universal Media Server.app`

## Automatiska byggen

Du kan automatisera de två sista kommandona med ett skript, till exempel:

### Windows

```bash
rem build-UMS.bat
start /D universalmediaserver /wait /b git pull
start /D universalmediaserver /wait /b mvn package
```

### Linux, macOS med flera

```bash
#!/bin/sh
# build-UMS.sh
cd universalmediaserver
git pull
mvn paket
```

# Paketering och korskompilering

Här beskrivs hur du kompilerar och paketerar UMS för ett annat operativsystem än det du själv använder.

## Bygg binärfilerna för Windows

Du kan bygga både installationsprogrammet för Windows (`UMS-setup.exe`) och programfilen (`UMS.exe`) på andra plattformar.

Installera först programmet `makensis`. På Debian och Ubuntu
kan du använda följande kommando:

```bash
sudo apt-get install nsis
```

Ange därefter den **absoluta sökvägen** till katalogen `nsis`
som värde för miljövariabeln `NSISDIR`. Du kan ange variabeln för ett enskilt kommando:

```bash
NSISDIR=$PWD/src/main/external-resources/third-party/nsis mvn ...
```

Alternativ:

- Tillfälligt i det aktuella skalet:
    ```bash
    export NSISDIR=$PWD/src/main/external-resources/third-party/nsis
    mvn...
    ```
- Eller permanent:
    ```bash
    # De här två kommandona behöver bara köras en gång
    echo "export NSISDIR=$PWD/src/main/external-resources/third-party/nsis" >> ~/.bashrc
    source ~/.bashrc
    
    mvn...
    ```

I de följande exemplen förutsätter vi att variabeln redan är inställd.

Windows-installationsprogrammet kan nu byggas med ett av följande kommandon:

### På Linux och macOS

```bash
mvn-paketet -P system-makensis, windows
```

## Bygg ett tar-arkiv för Linux

### På Windows och macOS

```bash
mvn-paket -P linux-*
```

där `*` står för x86, x86_64, arm64, armel eller armhf

## Bygg en skivavbild för macOS

### På Windows och Linux

```bash
mvn-paket -P macos
hdiutil create -volname "Universal Media Server" -srcfolder target/ums-*-distribution UMS.dmg
```

## Bygg installationsguiden för macOS

1. Bygg UMS
2. Installera http://s.sudre.free.fr/Software/Packages/about.html
3. Ange sökvägen till mappen med distributionsfilen i en variabel, till exempel:

```bash
export UMS_DIST_FOLDER="/Users/dev/ums/target/ums-7.3.1-SNAPSHOT-distribution/Universal Media Server.app"
export UMS_LOGO_FILE="/Users/dev/ums/src/main/external-resources/third-party/nsis/Contrib/Graphics/Wizard/win.png"
```

4. Byt ut sökvägen i .pkgproj-filen mot den du vill använda

```bash
sed -i '' "s#UMS_DIST_FOLDER#$UMS_DIST_FOLDER#g" src/main/assembly/osx-installer.pkgproj
sed -i '' "s#UMS_LOGO_FILE#$UMS_LOGO_FILE#g" src/main/assembly/osx-installer.pkgproj
```

5. Bygg installationspaketet i .pkg-format. Det färdiga paketet sparas i `/target/Universal Media Server.pkg`

```bash
/usr/local/bin/packagesbuild src/main/assembly/osx-installer.pkgproj
```

# Snabba byggen

Under utvecklingen rekommenderar vi skripten för snabbbyggen.
Med dem kan du snabbt prova dina ändringar. Skripten kompilerar Java-koden, lägger den i den vanliga installationsmappen
och startar programmet. En eventuell tidigare instans av UMS stängs.

Det borde fungera för 64-bitars Windows och macOS. Det går enkelt att lägga till stöd för fler plattformar vid behov.

```bash
mvn verify -P quickrun-* -DskipTests
```

Där `*` är `macos` eller `windows`
