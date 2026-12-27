## Spectra-chess

This is a simple BASIC game for the ZX Spectrum that allows to play chess using the Spectranet interface.

<img src="images\screen.png" alt="loading screen" width="300" />

<img src="images/spectra-chess.png" alt="front" width="300">

It works using a proxy like this on an public internet server:

```
root@tuxe:~# cat /etc/rc.local
...
# spectra-chessserver
/usr/bin/screen -dmS spectra-chess-1 bash -c "/root/spectra-chess-server-1.sh"
/usr/bin/screen -dmS spectra-chess-2 bash -c "/root/spectra-chess-server-2.sh"
```

```
root@tuxe:~# cat /root/spectra-chess-server-1.sh
#!/bin/bash

mkfifo /tmp/a2b
mkfifo /tmp/b2a

while true; do
  echo ">>> restarting port 2500" >> /tmp/spectra-chess-server.log
  ncat -nlkv --max-conns 1 --idle-timeout 10 2500 < /tmp/b2a | tee /tmp/a2b >> /tmp/spectra-chess-server.log
done
root@tuxe:~#
```

```
root@tuxe:~# cat /root/spectra-chess-server-2.sh
#!/bin/bash

mkfifo /tmp/a2b
mkfifo /tmp/b2a

while true; do
  echo ">>> restarting port 2501" >> /tmp/spectra-chess-server.log
  ncat -nlkv --max-conns 1 --idle-timeout 10 2501 < /tmp/a2b | tee /tmp/b2a >> /tmp/spectra-chess-server.log
done
root@tuxe:~#
```

## How to play

1. Open "spectranet_setPandReset.szx" with FUSE
2. Configure your local network (IP addresse & Gateway). Note that DHCP does not work with FUSE.
3. Apply a hard reset, you should see a NTFS server screen. Come back to BASIC and load the tape "chess.tap"
4. One peer should choose whites and the other blacks.

## Credits

The loading screen has been designed by DOkky. It is shown in the "chess_with_ping_pong_protocol" version only.