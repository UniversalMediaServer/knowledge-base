# Docker

Alcuni di questi passaggi potrebbero non applicarsi alla vostra installazione.  Capisci cosa fanno e ignorali o personalizzali come necessario.

## Preparazione

Per il supporto del sistema operativo e pacchetti di servizi.

### Debian Linux

Installa Docker (Engine): https://docs.docker.com/engine/install/debian/

### Fedora Linux

Installa Docker (Engine): https://docs.docker.com/engine/install/fedora/

#### Istruzioni Extra

```
sudo usermod -a -G docker <username>;
```

Rilogga o riavvia la macchina.

```
sudo su -;
mkdir /srv/UMS;
chcon -t svirt_sandbox_file_t /srv/UMS;
chgrp docker /srv/UMS;
chmod -R g+w /srv/UMS;
```

Monta l'archivio su host e collega quella directory, probabilmente in sola lettura. `mount <Videos-Share> '/srv/UMS/Videos'`

Esempio di prova: Il collegamento symlink ad un altro percorso del sistema host potrebbe non funzionare, poiché non ci sarà alcun accesso ad esso al di fuori del percorso del volume montato per il contenitore docker.  Prova a copiare i file all'interno di questa posizione.

## Container Setup

Monta i seguenti volumi:
- Cartella multimediale `/root/media`
- Cartella del profilo contenente UMS.conf `/root/.config/UMS`

Esposizione / avanti questi porti dal host: 1044, 5001, 9001.

I seguenti script compiono questo (usando il fish shell):
```
sudo su -;
imposta rootDir "$HOME/. onfig/UMS";
mkdir -p "$rootDir/data";
<unk>
docker pull universalmediaserver/ums;
<unk>
docker create --name UMS \
  -p 1044:1044 -p 5001:5001 -p 9001:9001 \
  -v /srv/UMS:/root/media \
  -v "$HOME/. onfig/UMS":/root/.config/UMS \
  universalmediaserver/ums \
;
<unk>
docker start UMS;
```

## Troubleshooting

### Generale

```
docker ps -a;
#docker allega [--no-stdin] UMS; # Ferma ancora involontariamente il contenitore quando è finita l'ispezione..
docker container logs [-f] UMS;
docker exec -it UMS /bin/sh;
docker diff UMS;
```

Per i log dettagliati nel terminale: `echo -e '\nlog_level=ALL' >> UMS.conf`

```
docker cp <containerName>:/var/log/UMS/root/debug.log ./;
```

### Problemi di mounting

Utilizzando Fedora CoreOS, ho avuto problemi di accesso/permesso negati nel tentativo di usare i bind mounts.

Si può raccomandare di utilizzare invece la capacità Docker-managed con il nome di volumi; ma per evitare quella complessità ho trovato che l'ulteriore `:Z` come un suffisso per il valore dell'opzione del descrittore del bind consente al contenitore di scrivere l'accesso ai file host. `:z` può anche essere utilizzato al contrario, ma i consigli sulla sicurezza possono suggerire di mantenere le risorse più isolate tra ambienti applicativi e servizi, piuttosto che condivise.

I messaggi di errore corrispondenti possono essere visti usando journalctl, quindi è un problema SELinux. La soluzione per questo sarebbe quella di eseguire `chcon -Rt svirt_sandbox_file_t` host_dir, ma anche questo sembra scoraggiato.

Stranamente questo non è un problema su Fedora Workstation, ma immagino installandolo manualmente ha aggiunto un pacchetto per affrontare questo problema. Sembra essere container-selinux.

## Referenze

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
