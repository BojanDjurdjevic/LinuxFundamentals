# Nastavak Mini Projekta

Kasnije ćemo učiti moderniji način za izvršavanje bash skripta.

Za sada preporuka da otvorimo dva terminala, jedan za ispis a drugi za pokretanje skripti.

![Terminal Linux Commands - terminals](./screenshots/terminals.png)

Sada ćemo sa auth.log fajlom koji skripta kreira dodati i neki ispis u njega pomoću:

```bash
cat > "$LOG_FILE" << EOF
neki text
EOF
```

Napomena: NE SME nikako biti razmaka nakon EOF-a!

```bash
#!/bin/bash

LOG_FILE="auth.log"

if [ ! -f "$LOG_FILE" ]
then
    if touch "$LOG_FILE"
    then
        echo "Log file created."
        cat > "$LOG_FILE" << EOF
        Test 123
        EOF
    else
        echo "Failed to create log file."
    fi
else
    echo "File already exists."
fi
```

EOF znači -> End Of File

![Terminal Linux Commands - pro](./screenshots/pro.png)
------
![Terminal Linux Commands - pro2](./screenshots/pro2.png)

### Za potrebe vežbe, upisaćemo u auth.log sledeće logove:

[2026-12-26] [08:10:15] [server01]: marko 192.168.1.101 LOGIN SUCCESS
[2026-12-26] [08:15:22] [server01]: jelena 192.168.1.102 LOGIN SUCCESS
[2026-12-26] [08:20:34] [server02]: admin 192.168.1.105 LOGIN FAILED
[2026-12-26] [08:21:10] [server02]: admin 192.168.1.105 LOGIN FAILED
[2026-12-26] [08:22:45] [server02]: admin 192.168.1.105 LOGIN FAILED
[2026-12-26] [08:30:12] [server01]: bojan 192.168.1.103 LOGIN SUCCESS
[2026-12-26] [09:05:48] [server03]: marko 192.168.1.101 FILE_UPLOAD SUCCESS
[2026-12-26] [09:12:33] [server01]: unknown 192.168.1.110 LOGIN FAILED
[2026-12-26] [09:13:15] [server01]: unknown 192.168.1.110 LOGIN FAILED
[2026-12-26] [09:25:42] [server02]: jelena 192.168.1.102 PASSWORD_RESET SUCCESS
[2026-12-26] [10:02:18] [server03]: bojan 192.168.1.103 ACCESS_REQUEST DENIED
[2026-12-26] [10:15:56] [server02]: admin 192.168.1.105 LOGIN SUCCESS
[2026-12-26] [11:20:09] [server01]: marko 192.168.1.101 LOGOUT SUCCESS
[2026-12-26] [11:35:27] [server03]: unknown 192.168.1.110 LOGIN FAILED
[2026-12-26] [12:00:01] [server02]: petar 192.168.1.108 LOGIN SUCCESS

-----

