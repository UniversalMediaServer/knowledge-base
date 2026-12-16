# Docker

Vissa av dessa steg kanske inte gäller din installation.  Läs igenom vad varje steg gör och hoppa över eller anpassa det vid behov.

## Förberedelser

För stöd för operativsystemet och nödvändiga tjänstepaket.

### Debian Linux

Installera Docker Engine: https://docs.docker.com/engine/install/debian/

### Fedora Linux

Installera Docker Engine: https://docs.docker.com/engine/install/fedora/

#### Extra instruktioner

```
sudo usermod -a -G docker <username>;
```

Logga ut och in igen eller starta om datorn.

```
sudo su -;
mkdir /srv/UMS;
chcon -t svirt_sandbox_file_t /srv/UMS;
chgrp docker /srv/UMS;
chmod -R g+w /srv/UMS;
```

Montera lagringsutrymmet på värdsystemet och länka in det i katalogen, helst med enbart läsåtkomst. `mount <Videos-Share> '/srv/UMS/Videos'`

Testexempel: En symbolisk länk till en annan sökväg på värdsystemet kanske inte fungerar. Docker-containern kommer inte åt sökvägar utanför den monterade volymen.  Prova att kopiera filerna till katalogen i stället.

## Konfigurera containern

Montera följande volymer:
- Mapp för mediefiler: `/root/media`
- Profilmapp med UMS.conf: `/root/.config/UMS`

Gör följande portar tillgängliga från värdsystemet: 1044, 5001 och 9001.

Följande skript gör detta i kommandoskalet fish:
```
sudo su -;
set rootDir "$HOME/.config/UMS";
mkdir -p "$rootDir/data";

docker pull universalmediaserver/ums;

docker create --name UMS \
  -p 1044:1044 -p 5001:5001 -p 9001:9001 \
  -v /srv/UMS:/root/media \
  -v "$HOME/.config/UMS":/root/.config/UMS \
  universalmediaserver/ums \
;

docker start UMS;
```

## Felsökning

### Allmänt

```
docker ps -a;
#docker attach [--no-stdin] UMS; # Containern stannar fortfarande oavsiktligt när du är klar med inspektionen.
hamnare container loggar [-f] UMS;
docker exec -it UMS /bin/sh;
docker diff UMS;
```

För detaljerade loggar i terminalen: `echo -e '\nlog_level=ALL' >> UMS.conf`

```
docker cp <containerName>:/var/log/UMS/root/debug.log ./;
```

### Problem med montering

När jag använde bindmonteringar i Fedora CoreOS nekades jag åtkomst.

Ett alternativ är att låta Docker hantera namngivna volymer. Jag ville undvika det extra arbetet och fick i stället containern att kunna skriva till filerna på värdsystemet genom att lägga till suffixet `:Z` i bindmonteringens volymangivelse. Du kan även använda `:z` för att dela resurser mellan miljöer. Av säkerhetsskäl kan det dock vara bättre att hålla resurserna för olika program och tjänster åtskilda.

Felmeddelandena i journalctl visar att problemet har med SELinux att göra. En annan lösning är att köra `chcon -Rt svirt_sandbox_file_t` host_dir, men den metoden brukar också avrådas från.

Jag har inte stött på problemet i Fedora Workstation. Det kan bero på att den manuella installationen lade till ett paket som hanterar detta. Det verkar vara paketet container-selinux.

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
