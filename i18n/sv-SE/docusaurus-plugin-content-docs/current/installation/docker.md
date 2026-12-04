# Docker

Vissa av dessa steg kanske inte gäller din installation.  Förstå vad de gör och ignorera eller anpassa efter behov.

## Förberedelse

För operativsystemsupport och servicepaket.

### Debian Linux

Installera Docker (motor): https://docs.docker.com/engine/install/debian/

### Fedora Linux

Installera Docker (motor): https://docs.docker.com/engine/install/fedora/

#### Extra instruktioner

```
sudo usermod -a -G docker <username>;
```

Logga in igen eller starta om maskinen.

```
sudo su -;
mkdir /srv/UMS;
chcon -t svirt_sandbox_file_t /srv/UMS;
chgrp docker /srv/UMS;
chmod -R g+w /srv/UMS;
```

Montera lagring till värd och länka till den katalogen, förmodligen skrivskyddad. `mount <Videos-Share> '/srv/UMS/Videos'`

Testexempel: Enkel symbolisk länkning till en annan sökväg på värdsystemet kanske inte fungerar, eftersom det inte kommer att finnas åtkomst till den utanför den monterade volymsökvägen för docker-behållaren.  Försök att kopiera filer på den här platsen istället.

## Behållarinställningar

Montera följande volymer:
- Mediamapp `/root/media`
- Profilmapp som innehåller UMS.conf `/root/.config/UMS`

Exponera/vidarebefordra dessa portar från värden: 1044, 5001, 9001.

Följande skript åstadkommer det (med hjälp av fiskskalet):
```
sudo su -;
ställ in rootDir "$HOME/.config/UMS";
mkdir -p "$rootDir/data";
.
docker pull universalmediaserver/ums;
.
docker skapa --namn UMS \
  -p 1044:1044 -p 5001:5001 -p 9001:9001 \
  -v /srv/UMS:/root/media \
  -v "$HOME/.config/UMS":/root/.config/UMS \
  universalmediaserver/ums \
;
.
hamnarbetare starta UMS;
```

## Undersöka problem/frågor

### Allmänt

```
hamnare ps -a;
#docker bifoga [--no-stdin] UMS; # Stoppar fortfarande oavsiktligt behållaren när inspektionen är klar..
hamnare container loggar [-f] UMS;
docker exec -it UMS /bin/sh;
docker diff UMS;
```

För detaljerade loggar i terminalen: `echo -e '\nlog_level=ALL' >> UMS.conf`

```
docker cp <containerName>:/var/log/UMS/root/debug.log ./;
```

### Montera problem

När jag använde Fedora CoreOS fick jag tillgång/behörighet nekad problem när jag försökte använda bindmontering.

Det kan rekommenderas att använda Docker-hanterade, namngivna volymer istället, men för att undvika den komplexiteten, fann jag att den extra `:Z` som suffix till bindmonteringens deskriptoralternativvärde tillät containerskrivåtkomst till värdfiler. `:z` kan också användas istället, men säkerhetsråd kan föreslå att resurserna ska hållas mer isolerade mellan applikations-/tjänstmiljöer snarare än att delas.

Matchande felmeddelanden kan ses med journalctl, så det är ett SELinux-problem. Lösningen för det skulle vara att köra `chcon -Rt svirt_sandbox_file_t` host_dir, men det verkar också avskräckt.

Konstigt nog är detta inte ett problem på Fedora Workstation, men jag antar att installationen manuellt lade till ett paket för att hantera detta. Verkar vara container-selinux.

## Referenser

- https://docs.docker.com/storage/bind-mounts/#configure-the-selinux-label
- https://drive.google.com/file/d/1ORNc113a8is1K1ZZtp1r3iz44uzJDeRp/view
- https://fedora.pkgs.org/36/docker-ce-x86_64/docker-ce-20.10.16-3.fc36.x86_64.rpm.html#Install_HowTo
- https://github.com/UniversalMediaServer/UniversalMediaServer/blob/master/docker/Dockerfile
- https://github.com/UniversalMediaServer/UniversalMediaServer/issues/1841
- https://github.com/UniversalMediaServer/UniversalMediaServer/issues/1841#issuecomment-672849793
- https://github.com/UniversalMediaServer/UniversalMediaServer/pull/1599
- https://github.com/UniversalMediaServer/UniversalMediaServer/tree/master/src/main/external-resources
- https://hub.docker.com/r/universalmediaserver/ums
- https://hub.docker.com/r/atamariya/ums/
- https://pkgs.org/download/docker-ce
- https://support.universalmediaserver.com/
- https://www.universalmediaserver.com/download/#docker
- https://www.universalmediaserver.com/forum/viewtopic.php?t=12922
- https://www.universalmediaserver.com/forum/viewtopic.php?t=14580
- https://www.universalmediaserver.com/forum/viewtopic.php?p=47952
