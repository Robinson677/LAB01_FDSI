# 🐧 OverTheWire Bandit: Progreso

![Bandit](https://img.shields.io/badge/OverTheWire-Bandit-2e7d32?style=for-the-badge&logo=linux&logoColor=white)

Este repositorio documenta el avance resolviendo el wargame **Bandit** de OverTheWire, un entorno de práctica para aprender comandos básicos de Linux y conceptos de seguridad en sistemas.

🔗 Sitio oficial: https://overthewire.org/wargames/bandit/

---

👨‍💻 Developers
- 👨‍💻 Oscar Andrés Sanchez 
- 👨‍💻 Robinson Steven Nuñez

---

## 📋 Tabla de contenido

- [Cómo funciona Bandit](#-cómo-funciona-bandit)
- [Progreso por nivel](#-progreso-por-nivel)
- [Detalle de cada nivel](#-detalle-de-cada-nivel)
- [Recursos](#-recursos)

---

## 🎮 Cómo funciona Bandit

Cada nivel entrega una contraseña que se usa para conectarse por SSH al **siguiente** nivel. Dentro de cada sesión hay que resolver un pequeño reto usando comandos de Linux para encontrar la contraseña del nivel que sigue.

```bash
ssh banditN@bandit.labs.overthewire.org -p 2220
```

---

## ✅ Progreso por nivel

| Nivel | Estado | Comando clave | Contraseña obtenida |
|:-----:|:------:|----------------|----------------------|
| 0 → 1 | ✅ | `cat ./readme` | `6y2kwnwK6grgvwvpvLaa2T1cpFEKOhNR` |
| 1 → 2 | ✅ | `cat ./-` | `PK8fYLZg2hnHSz83plBL1iEPKdD3QToB` |
| 2 → 3 | ✅ | `cat "./nombre con espacios"` | `7ZZ2LFrykP2zEyvBl4m3clcL7tGYJPME` |
| 3 → 4 | ✅ | `ls -la inhere/` + `cat inhere/.archivo_oculto` | `xzTXq1rDJQVVAzdv5cHq1TQytTWufAMq` |
| 4 → 5 | ✅ | `file ./*` + `cat ./archivo` | `6C7h9GD8M6ai5nr7wo1RonrzFjj9yIrG` |
| 5 → 6 | ✅ | `find inhere/ -type f -size 1033c ! -executable` | `pXa26xhMWaC2SvDotA4r9EgZkulOeSBW` |
| 6 → 7 | ✅ | `find / -user bandit7 -group bandit6 -size 33c 2>/dev/null` | `Bmnnvf82KzQlfxgAI2d1zYbr1u9pr3E3` |
| 7 → 8 | ✅ | `grep "millionth" data.txt` | `VR1ljMayciFxbnUokuQmJFw6QC9VKtub` |
| 8 → 9 | ✅ | `sort data.txt \| uniq -u` | `EjmOSvuAu7sGAHqHVcBDPirRe9T03kxl` |
| 9 → 10 | ✅ | `strings data.txt \| grep '=='` | `B0s2khmbT9u0geKuOoVGW3JZKhndE3BG` |
| 10 → 11 | ✅ | `base64 -d data.txt` | `pYfOY6HwUsDj5rL9UvyhU7MCmv8vN5Ro` |
| 11 → 12 | ✅ | `tr 'A-Za-z' 'N-ZA-Mn-za-m' < data.txt` | `GROozWPO8QyN0mGrjUkID0WCYkZiQxrN` |
| 12 → 13 | ✅ | Descompresión en capas: `xxd`, `gzip`, `bzip2`, `tar` | `qQYQiHOBPR8zR61qxYqX45quvihF2uzk` |
| 13 → 14 | ✅ | Login con llave SSH privada | `aaWecNkG4FhxJQxz07uiwzVP6bJiYS65` |
| 14 → 15 | ✅ | `nc localhost 30000` | `pbLYuZtTg4MgaqfJx8jbA9gKKGqM68A7` |
| 15 → 16 | ✅ | `openssl s_client -connect localhost:30001` | `kS0Hf0u5HiXFwKMKFqXvPdOTNGGa0X8V` |
| 16 → 17 | ✅ | `ssh -i bandit16.key.private bandit17@bandit.labs.overthewire.org -p 2220` | `pWXMAZoxGC8JmDMfmT5MGEsobMM3vnj2` |
| 17 → 18 | ✅ | `diff passwords.old passwords.new` | `OQxXZjELndr90zuhOTDYBEomI0SZITXI` |
| 18 → 19 | ✅ | `cat readme` | `KpsOfPkcP7i1FlIExk2QEjyt6dw8dxZI` |
| 19 → 20 | ✅ | `ssh bandit20@bandit.labs.overthewire.org -p 2220` | `4pIjcunZ0fK2vmp3IwfG8Vf7VhxD6pOA` |
| 20 → 21 | ✅ | `echo -n '4pIjcunZ0fK2vmp3IwfG8Vf7VhxD6pOA' \| nc -l -p 4455` | `bW9kBv5WC3P4yoDyf12LSdGuNz5ka6hY` |
| 21 → 22 | ✅ | `cat /usr/bin/cronjob_bandit22.sh` | `RYVux2rHEm9tiXHmLFzuR7Vhx6AZQMEz` |
| 22 → 23 | ✅ | `echo "I am user bandit23" \| md5sum` | `gKXDTAXnIz3OBxiPjRZ2uqutUlPZrBsw` |
| 23 → 24 | ✅ | `cat /tmp/tmp.B3z3Efai49/password` | `hVQMk3lJNsmQ7VF3ubyrNNBom7BOgVXv` |
| 24 → 25 | ✅ | `cat passwd.txt \| nc localhost 30002` | `SoHfqMOEqIX2IYKVciZxvgpR9a2Djx4P` |
| 25 → 26 | ✅ | `ssh -i bandit26.sshkey bandit26@bandit.labs.overthewire.org -p 2220` | `jHdv2ELQhT22BkprMNDjybZDAkw1zeBJ` |
| 26 → 27 | ✅ | `./bandit27-do cat /etc/bandit_pass/bandit27` | `STJLJBRRphMxKB392CT4iOr5CbzPU9ER` |
| 27 → 28 | ✅ | `git clone ssh://bandit27-git@bandit.labs.overthewire.org:2220/home/bandit27-git/repo` | `y8Yd2ssKcpHpud7UvOSOxwamRMzIGIeQ` |
| 28 → 29 | ✅ | `git clone ssh://bandit28-git@bandit.labs.overthewire.org:2220/home/bandit28-git/repo` | `Em7eGtqaMySwNFjCpwzzHhLhospOcdt0` |
| 29 → 30 | ✅ | `git clone ssh://bandit29-git@bandit.labs.overthewire.org:2220/home/bandit29-git/repo` | `jq9Dfg2rXsfYsWMgFuKlXhphjdH7USgX` |

---

## 🔍 Detalle de cada nivel

<details>
<summary><strong>Nivel 0 → 1</strong></summary>

**🎯 Objetivo**

Leer un archivo llamado `readme` ubicado en el directorio home.

```bash
ls -la
cat ./readme
```

</details>

<details>
<summary><strong>Nivel 1 → 2</strong></summary>

**🎯 Objetivo**

Leer un archivo cuyo nombre es un solo guion `-`, lo que obliga a usar una ruta explícita para que la terminal no lo interprete como una opción.

```bash
cat ./-
```

</details>

<details>
<summary><strong>Nivel 2 → 3</strong></summary>

**🎯 Objetivo**

Leer un archivo cuyo nombre contiene espacios.

```bash
cat "./nombre con espacios"
```

</details>

<details>
<summary><strong>Nivel 3 → 4</strong></summary>

**🎯 Objetivo**

Encontrar un archivo oculto dentro del directorio `inhere`.

```bash
ls -la inhere/
cat inhere/.archivo_oculto
```

</details>

<details>
<summary><strong>Nivel 4 → 5</strong></summary>

**🎯 Objetivo**

Entre varios archivos, identificar el único que es texto legible por humanos.

```bash
file ./*
cat ./archivo_correcto
```

</details>

<details>
<summary><strong>Nivel 5 → 6</strong></summary>

**🎯 Objetivo**

Encontrar un archivo con un tamaño exacto y que no sea ejecutable, entre muchos directorios anidados.

```bash
find inhere/ -type f -size 1033c ! -executable
```

</details>

<details>
<summary><strong>Nivel 6 → 7</strong></summary>

**🎯 Objetivo**

Buscar en todo el sistema un archivo según su dueño, grupo y tamaño.

```bash
find / -user bandit7 -group bandit6 -size 33c 2>/dev/null
```

</details>

<details>
<summary><strong>Nivel 7 → 8</strong></summary>

**🎯 Objetivo**

Dentro de un archivo con muchas líneas, buscar la que está junto a la palabra clave `millionth`.

```bash
grep "millionth" data.txt
```

</details>

<details>
<summary><strong>Nivel 8 → 9</strong></summary>

**🎯 Objetivo**

El archivo `data.txt` tiene muchas líneas repetidas, salvo una que aparece una sola vez. Esa es la contraseña.

```bash
sort data.txt | uniq -u
```

📖 **Referencia:** https://ryanstutorials.net/linuxtutorial/piping.php

</details>

<details>
<summary><strong>Nivel 9 → 10</strong></summary>

**🎯 Objetivo**

El archivo `data.txt` mezcla datos binarios con texto legible. Hay que extraer las cadenas imprimibles y filtrar la que está precedida por varios signos `=`.

```bash
strings data.txt
strings data.txt | grep '=='
```

</details>

<details>
<summary><strong>Nivel 10 → 11</strong></summary>

**🎯 Objetivo**

El archivo `data.txt` contiene datos codificados en base64. Hay que decodificarlos para obtener el texto original.

```bash
cat data.txt
base64 -d data.txt
```

📖 **Referencia:** https://en.wikipedia.org/wiki/Base64

</details>

<details>
<summary><strong>Nivel 11 → 12</strong></summary>

**🎯 Objetivo**

El archivo `data.txt` contiene texto cifrado con ROT13, cada letra rotada 13 posiciones en el alfabeto.

```bash
cat data.txt
cat data.txt | tr 'A-Za-z' 'N-ZA-Mn-za-m'
```

📖 **Referencia:** https://en.wikipedia.org/wiki/ROT13

</details>

<details>
<summary><strong>Nivel 12 → 13</strong></summary>

**🎯 Objetivo**

El archivo `data.txt` es un hexdump de un archivo comprimido varias veces en cadena (gzip, bzip2, tar). Hay que revertir el hexdump y luego ir descomprimiendo capa por capa, identificando el tipo de archivo en cada paso con `file`.

```bash
mktemp -d
cd /tmp/tmp.A5c5X12oPF
xxd -r data.txt > data.bin

mv data.bin data.gz
gunzip data.gz
file data

mv data data.bz2
bunzip2 data.bz2
file data

mv data data.gz
gunzip data.gz
file data

mv data data.tar
tar -xf data.tar
ls -la

file data.txt data5.bin
cat data.txt

mv data5.bin data5.tar
tar -xf data5.tar
ls -la

file data6.bin
mv data6.bin data6.bz2
bunzip2 data6.bz2
file data6

mv data6 data6.tar
tar -xf data6.tar
ls -la

file data8.bin
mv data8.bin data8.gz
gunzip data8.gz
file data8
```

📖 **Referencia:** https://en.wikipedia.org/wiki/Hex_dump

</details>

<details>
<summary><strong>Nivel 13 → 14</strong></summary>

**🎯 Objetivo**

En vez de una contraseña, se entrega una llave SSH privada `sshkey.private` para entrar directo como `bandit14`.

Este nivel se resolvió desde PowerShell; los demás niveles se resolvieron desde PuTTY.

```bash
ls -la
file sshkey.private
cat sshkey.private
```

Con el contenido de la llave copiado en un archivo local `bandit14key.txt`, la conexión se hizo desde la propia máquina hacia el servidor real, evitando el bloqueo de saltos vía `localhost` entre niveles.

```powershell
ssh -i bandit14key.txt bandit14@bandit.labs.overthewire.org -p 2220
cat /etc/bandit_pass/bandit14
```

📖 **Referencia:** https://help.ubuntu.com/community/SSH/OpenSSH/Keys · https://help.ubuntu.com/community/SSH/TransferFiles

</details>

<details>
<summary><strong>Nivel 14 → 15</strong></summary>

**🎯 Objetivo**

Enviar la contraseña actual al puerto 30000 en localhost para recibir la siguiente.

```bash
nc localhost 30000
```

📖 **Referencia:** https://en.wikipedia.org/wiki/Port_(computer_networking) · https://en.wikipedia.org/wiki/IP_address · https://en.wikipedia.org/wiki/Localhost

</details>

<details>
<summary><strong>Nivel 15 → 16</strong></summary>

**🎯 Objetivo**

Igual que el nivel anterior, pero el servicio en el puerto 30001 requiere una conexión cifrada con SSL/TLS.

```bash
openssl s_client -connect localhost:30001
```

📖 **Referencia:** https://en.wikipedia.org/wiki/Transport_Layer_Security · https://www.feistyduck.com/library/openssl-cookbook/online/testing-with-openssl/index.html

</details>

<details>
<summary><strong>Nivel 16 → 17</strong></summary>

**🎯 Objetivo**

Encontrar el único puerto que ofrece un servicio SSL/TLS válido entre el rango 31000 y 32000. Al autenticarse correctamente, el servicio devuelve una llave SSH privada para acceder al siguiente nivel.

```bash
nmap -p 31000-32000 localhost
openssl s_client -ign_eof --connect localhost:31790
```

El servidor devuelve una llave SSH privada. Guardarla en un archivo local, asignarle permisos adecuados y utilizarla para iniciar sesión como `bandit17`.

```bash
nano bandit16.key.private
chmod 600 bandit16.key.private
ssh -i bandit16.key.private bandit17@bandit.labs.overthewire.org -p 2220
cat /etc/bandit_pass/bandit17
```

📖 **Referencia:** https://nmap.org/ · https://www.openssl.org/docs/manmaster/man1/openssl-s_client.html

</details>

<details>
<summary><strong>Nivel 17 → 18</strong></summary>

**🎯 Objetivo**

Comparar dos archivos y encontrar la única línea diferente, que corresponde a la contraseña del siguiente nivel.

```bash
diff passwords.old passwords.new
```

📖 **Referencia:** https://man7.org/linux/man-pages/man1/diff.1.html

</details>

<details>
<summary><strong>Nivel 18 → 19</strong></summary>

**🎯 Objetivo**

El archivo `.bashrc` cierra automáticamente la sesión al iniciar. Para evitarlo, se inicia una shell sin cargar la configuración del usuario.

```bash
ssh bandit18@bandit.labs.overthewire.org -p 2220 "bash --norc"
cat readme
```

📖 **Referencia:** https://www.gnu.org/software/bash/manual/bash.html

</details>

<details>
<summary><strong>Nivel 19 → 20</strong></summary>

**🎯 Objetivo**

Utilizar el programa con permisos especiales `bandit20-do` para ejecutar comandos como el usuario `bandit20`.

```bash
./bandit20-do id
./bandit20-do cat /etc/bandit_pass/bandit20
```

📖 **Referencia:** https://en.wikipedia.org/wiki/Setuid

</details>

<details>
<summary><strong>Nivel 20 → 21</strong></summary>

**🎯 Objetivo**

El programa `suconnect` envía la contraseña al conectarse a un puerto TCP donde exista un servicio escuchando.

En la primera terminal se inicia un servidor con Netcat.

```bash
echo -n '4pIjcunZ0fK2vmp3IwfG8Vf7VhxD6pOA' | nc -l -p 4455
```

En una segunda terminal se ejecuta:

```bash
./suconnect 4455
```

El servicio responde con la contraseña del siguiente nivel.

📖 **Referencia:** https://en.wikipedia.org/wiki/Netcat

</details>

<details>
<summary><strong>Nivel 21 → 22</strong></summary>

**🎯 Objetivo**

Revisar las tareas programadas mediante cron para descubrir dónde se almacena la contraseña.

```bash
ls -l /etc/cron.d/
cat /usr/bin/cronjob_bandit22.sh
cat /tmp/t7O6lds9S0RqQh9aMcz6ShpAoZKF7fgv
```

📖 **Referencia:** https://en.wikipedia.org/wiki/Cron

</details>

<details>
<summary><strong>Nivel 22 → 23</strong></summary>

**🎯 Objetivo**

Analizar otro cron job que genera un nombre de archivo utilizando un hash MD5.

```bash
ls -l /etc/cron.d/
cat /etc/cron.d/cronjob_bandit23
cat /usr/bin/cronjob_bandit23.sh
echo "I am user bandit23" | md5sum
cat /tmp/8ca319486bfbbc3663ea0fbe81326349
```

📖 **Referencia:** https://en.wikipedia.org/wiki/MD5

</details>

<details>
<summary><strong>Nivel 23 → 24</strong></summary>

**🎯 Objetivo**

Crear un script que será ejecutado automáticamente por un cron job con los permisos del usuario `bandit24`.

Se crea un directorio temporal y el script.

```bash
mktemp -d
cd /tmp/tmp.B3z3Efai49
nano sc.sh
chmod 777 sc.sh
chmod 777 /tmp/tmp.B3z3Efai49
cp sc.sh /var/spool/bandit24/foo/
```

Contenido del script:

```bash
#!/bin/bash
cat /etc/bandit_pass/bandit24 > /tmp/tmp.B3z3Efai49/password
```

Se espera aproximadamente un minuto para que Cron ejecute el script y luego se lee el resultado.

```bash
sleep 60
cat /tmp/tmp.B3z3Efai49/password
```

📖 **Referencia:** https://en.wikipedia.org/wiki/Cron

</details>

<details>
<summary><strong>Nivel 24 → 25</strong></summary>

**🎯 Objetivo**

Descubrir el PIN correcto entre 0000 y 9999 mediante fuerza bruta y enviarlo junto con la contraseña actual al servicio.

Se crea el archivo con todas las combinaciones posibles.

```bash
mktemp -d
cd /tmp/tmp.vRcbo8ccq2
nano scb.sh
```

Contenido del script:

```bash
#!/bin/bash

for a in {0000..9999}; do
    echo "hVQMk3lJNsmQ7VF3ubyrNNBom7BOgVXv $a"
done > passwd.txt
```

Se ejecuta:

```bash
chmod +x scb.sh
./scb.sh
cat passwd.txt | nc localhost 30002
```

📖 **Referencia:** https://en.wikipedia.org/wiki/Brute-force_attack

</details>

<details>
<summary><strong>Nivel 25 → 26</strong></summary>

**🎯 Objetivo**

Acceder al usuario `bandit26`, cuyo shell impide una sesión interactiva normal.

Se inspecciona la configuración.

```bash
cat /etc/passwd | grep bandit26
cat /usr/bin/showtext
cat bandit26.sshkey
```

Se conecta utilizando la llave privada.

```bash
ssh -i bandit26.sshkey bandit26@bandit.labs.overthewire.org -p 2220
```

Nota: fue necesario reducir el tamaño de la ventana del terminal para que apareciera el editor `more`.

Dentro de `more`:

```text
v
:e /etc/bandit_pass/bandit26
```

Para obtener una shell interactiva:

```vim
:set shell=/bin/bash
:shell
```

Finalmente:

```bash
./bandit27-do id
./bandit27-do cat /etc/bandit_pass/bandit27
```

📖 **Referencia:** https://linuxcommand.org/lc3_man_pages/more1.html · https://vimhelp.org/

</details>

<details>
<summary><strong>Nivel 26 → 27</strong></summary>

**🎯 Objetivo**

Utilizar el binario con privilegios `bandit27-do` para leer la contraseña del siguiente usuario.

```bash
./bandit27-do id
./bandit27-do cat /etc/bandit_pass/bandit27
```

📖 **Referencia:** https://en.wikipedia.org/wiki/Setuid

</details>

<details>
<summary><strong>Nivel 27 → 28</strong></summary>

**🎯 Objetivo**

Clonar un repositorio Git privado y encontrar la contraseña almacenada en el archivo `README`.

```bash
git clone ssh://bandit27-git@bandit.labs.overthewire.org:2220/home/bandit27-git/repo
cd repo
cat README
```

📖 **Referencia:** https://git-scm.com/docs/git-clone

</details>

<details>
<summary><strong>Nivel 28 → 29</strong></summary>

**🎯 Objetivo**

Revisar el historial del repositorio para recuperar información eliminada en un commit anterior.

```bash
rm -rf repo
git clone ssh://bandit28-git@bandit.labs.overthewire.org:2220/home/bandit28-git/repo
cd repo
git log
git show e2e1de5396037bafb23e9bb37c12ebea9b911cfd
```

📖 **Referencia:** https://git-scm.com/docs/git-show

</details>

<details open>
<summary><strong>Nivel 29 → 30</strong></summary>

**🎯 Objetivo**

Explorar las ramas remotas del repositorio para encontrar una contraseña almacenada fuera de la rama principal.

```bash
rm -rf repo
git clone ssh://bandit29-git@bandit.labs.overthewire.org:2220/home/bandit29-git/repo
cd repo
git branch -r
git show origin/dev
```

📖 **Referencia:** https://git-scm.com/docs/git-branch

</details>

---

## 📚 Recursos

- Bandit, OverTheWire: https://overthewire.org/wargames/bandit/
- Referencia de comandos de Linux: https://overthewire.org/wargames/bandit/bandit0.html
- Piping en Linux: https://ryanstutorials.net/linuxtutorial/piping.php
- Base64: https://en.wikipedia.org/wiki/Base64
- ROT13: https://en.wikipedia.org/wiki/ROT13
- Hex dump: https://en.wikipedia.org/wiki/Hex_dump
- SSH Keys: https://help.ubuntu.com/community/SSH/OpenSSH/Keys
- Transferencia de archivos SSH: https://help.ubuntu.com/community/SSH/TransferFiles
- Puertos e IP: https://computer.howstuffworks.com/web-server5.htm · https://computer.howstuffworks.com/web-server8.htm
- SSL/TLS: https://en.wikipedia.org/wiki/Transport_Layer_Security
- OpenSSL Cookbook: https://www.feistyduck.com/library/openssl-cookbook/online/testing-with-openssl/index.html
- Setuid: https://en.wikipedia.org/wiki/Setuid
- Cron: https://en.wikipedia.org/wiki/Cron
- MD5: https://en.wikipedia.org/wiki/MD5
- Netcat: https://en.wikipedia.org/wiki/Netcat
- Fuerza bruta: https://en.wikipedia.org/wiki/Brute-force_attack
- Nmap: https://nmap.org/
- OpenSSL s_client: https://www.openssl.org/docs/manmaster/man1/openssl-s_client.html
- diff: https://man7.org/linux/man-pages/man1/diff.1.html
- Bash manual: https://www.gnu.org/software/bash/manual/bash.html
- more: https://linuxcommand.org/lc3_man_pages/more1.html
- Vim: https://vimhelp.org/
- Git clone: https://git-scm.com/docs/git-clone
- Git show: https://git-scm.com/docs/git-show
- Git branch: https://git-scm.com/docs/git-branch