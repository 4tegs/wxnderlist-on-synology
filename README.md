# Self-host Wxnderlist on Synology
Dated: 19 Dec 2026

## Tested scenario
* Synology
	* DS224+ with 18GB of memory
	* DSM 7.4.1-90080 Update 2 installed
* wxnderlist 
	* wx for Linux, 2026-12-16
	* Postgres 17.12

### Prerquisites for your installation:
* you should be familiar handling docker on Synology. 
* Container Manager running
* at least 10 GB of free Disk storage
* enough free memory, recommended > 4GB

## Limitations

| wxnderlist install | Use instead on Syno |
| --- | --- |
| unzip | Unzip missing in Synology, use TAR.GZ-Archive instead|
| Docker compose supporting Garage | Docker compose in Synology uses Version 2.20.1, the compose.yaml provided by Wxnderlist uses configs: content:, that's available from Version 2.23.1. onward. 
| Uses Port 9000| Port 9000 is used by Synology itself. Use an alternative port e.g. 9939 |

## Deploy

* Install NO folder in your Synology docker file structure by now. This will be done later by the script.
* There is no docker-compose.yml available for installing wxnderlist on Synology. We need to run certain scripts. This can be done either by SSH on the machine, or by using the Task Manager. Task manager is the preferred method, as each step can be replicated easyly.

### Download wxnderlist

*There are some screenshots at the end of the document showing how to use the task manager.*

* Create a task and name it Wxnderlist_Download
* User = root
* Active - Unchecked
* Fill "Task settings - Command Execution":

```
#!/bin/bash

set -e

BASE="/volume1/docker/wxnderlist"
TMP="/volume1/docker/wxnderlist-tmp"
ARCHIVE="/volume1/docker/wxnderlist-main.tar.gz"
LOG="$BASE/wxnderlist-download.log"

exec > "$LOG" 2>&1
echo "=== WXNDERLIST DOWNLOAD ==="
date

mkdir -p "$BASE"
if [ -n "$(ls -A "$BASE" 2>/dev/null)" ]; then
    echo "ABBRUCH: Zielordner ist nicht leer!"
    exit 1
fi

rm -rf "$TMP"
mkdir -p "$TMP"

echo "Lade Wxnderlist herunter..."
curl -fL --retry 3 -o "$ARCHIVE" "https://codeload.github.com/myobie/wxnderlist/tar.gz/refs/heads/main"
echo "Download abgeschlossen."
echo "Entpacke Archiv..."
tar -xzf "$ARCHIVE" -C "$TMP"
echo "Kopiere Dateien..."
cp -a "$TMP/wxnderlist-main/." "$BASE/"

rm -rf "$TMP"
rm -f "$ARCHIVE"

echo "=== BIN VERZEICHNIS ==="
ls -lah "$BASE/bin"

echo "=== DOWNLOAD ERFOLGREICH ==="
date
```
* Save task
* **Run manually**
* When task finishes, you should find a logfile **wxnderlist-download.log** in your /volume1/docker/wxnderlist install folder. Check if the download has finished without errors.

### Install wxnderlist
The neccessary fiiles have now been downloadad to your synology. The next step is to install the 3 container running the provided script **/bin/self-host**.

In Task Manager:
* Create a task and name it Wxnderlist_Install
* User = root
* Active - Unchecked
* Fill "Task settings - Command Execution - User defined script":

```
#!/bin/bash
set -eo pipefail

BASE="/volume1/docker/wxnderlist"
LOG="$BASE/wxnderlist-install.log"
COMPOSE_VERSION="v2.29.7"

export PATH="/var/packages/ContainerManager/target/usr/bin:/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin"
export HOME="/root"

exec > "$LOG" 2>&1

echo "=== WXNDERLIST INSTALLATION ==="
date
cd "$BASE"

echo
echo "=== Neueres Docker Compose für root einrichten ==="
PLUGIN_DIR="$HOME/.docker/cli-plugins"
FILE="docker-compose-linux-$(uname -m)"
URL="https://github.com/docker/compose/releases/download/$COMPOSE_VERSION/$FILE"

mkdir -p "$PLUGIN_DIR"
TMP=$(mktemp -d)
curl -fsSL -o "$TMP/$FILE" "$URL"
curl -fsSL -o "$TMP/$FILE.sha256" "$URL.sha256"
(cd "$TMP" && sha256sum -c "$FILE.sha256")
mv "$TMP/$FILE" "$PLUGIN_DIR/docker-compose"
chmod 755 "$PLUGIN_DIR/docker-compose"
rm -rf "$TMP"

echo
echo "=== Voraussetzungen ==="
docker --version
docker compose version
openssl version

if ! docker compose version | grep -qF "$COMPOSE_VERSION"; then
    echo "ABBRUCH: Docker nutzt noch die alte Compose-Version."
    exit 1
fi

echo
echo "=== Starte offizielles Setup ==="
# Eine vorhandene .env ist in Ordnung: setup behält die Passwörter.
# Use your local IP instead of the example IP: 192.168.158.70
# Use your port instead of the example port: 9939
./bin/self-host setup --yes --address 192.168.158.70 --https off --email todo@your-email.com --storage-port 9939

echo
echo "=== INSTALLATION BEENDET ==="
date

```
* Save task
* Run manually
* Wait at least 10 Minutes. You should find 3 new container in your Synology **Container Manager**. 
* Check the wxnderlist-install.log 
* Start wxnderlist by http://your-local-ip:4000

## Editing your .env file
Wxnderlist is now up & running. You may now change some personal settings. Read carefully: [wxnderlist github documentation - self-hosting](https://github.com/myobie/wxnderlist/blob/main/docs/self-hosting.md )
<br/>

<h3 id="email_setup">eMail Setup</h3>
Making sure you can send emails, you need to change the .env in your docker folder.

<h3 id="https_setup">Access via https</h3>
While the official documentation recommends VPN, I prefer to access via https. The setup is somewhat tricky. See comment in the .env example.

<h3 id="env_example">Example .env file</h3>

```
# Wxnderlist's settings (docs/self-hosting.md). This file holds passwords: keep it private.
# ----- http installation --------
# WX_HOST=your_local_ip
# WX_PORT=4000
# ----- https installation --------
# in this example https is secured via NGINX Proxy Manager
# Doing so, wxnderlist needs 2 different dyndns addresses
# For both proxy hosts, enable WebSockets support and SSL with a Let’s Encrypt certificate, including ‘Force SSL’. 
# For the files host, you must also enter ‘client_max_body_size 100m;’ (or more) under 
# ‘Advanced’, otherwise larger uploads will fail.
# ---------------------------------
WX_HOST=your_dyndns_address
WX_SCHEME=https
WX_PORT=443
WX_OTHER_HOSTS=your_local_ip
STORAGE_PUBLIC_URL=https://your_second_dnydns_address
WX_STORAGE_PORT=9939
WX_APP_PORT=4000
# ----- EMAIL --------
MAIL_FROM=your_email_address
SMTP_HOST=smtp.your_host.com
SMTP_PORT=465
SMTP_USERNAME=your_smtp_user_name
SMTP_PASSWORD=your_smtp_password
# ----- End of EMAIL --------
SECRET_KEY_BASE=*******************************************************
POSTGRES_PASSWORD=*******************************************************
STORAGE_ACCESS_KEY_ID=*******************************************************
STORAGE_SECRET_ACCESS_KEY=*******************************************************
```

<h3 id="env_enable">Enabling your changes to the .env file</h3>

In Task Manager:
* Create a task and name it Wxnderlist_Setup
* User = root
* Active - Unchecked
* Fill "Task settings - Command Execution - User defined script":

```
#!/bin/bash

# Use after setup changes
set -eo pipefail

BASE="/volume1/docker/wxnderlist"
LOG="/volume1/docker/wxnderlist/wxnderlist-Setup-Change.log"
LOG="$BASE/wxnderlist-Setup-Change.log"
export PATH="/var/packages/ContainerManager/target/usr/bin:/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin"
export HOME="/root"

exec > "$LOG" 2>&1
cd "$BASE"
date
./bin/self-host setup --yes
date
```

* Save task
* Run manually
* You should find an updated **wxnderlist-app:latest*** container in your Synology **Container Manager**. 
* Check the wxnderlist-Setup-Change.log

## Finishing
As mentioned before, read carefully: [wxnderlist github documentation - self-hosting](https://github.com/myobie/wxnderlist/blob/main/docs/self-hosting.md )

Keep in mind that your installation & data should be backed up regulary. Hyperbackup will not be enough. Use the task manager instead and run the routines provided by wxnderlist.

## Task Manager

Here is an example of how to use the Synology Task Manager to run scripts.

<img width="1572" height="720" alt="task_manager01" src="https://github.com/user-attachments/assets/af1b9254-009c-42a7-8684-b5192498948d" />
<img width="758" height="761" alt="task_manager02" src="https://github.com/user-attachments/assets/46fe3893-5027-4e08-850e-ad12c056bc29" />
<img width="693" height="748" alt="task_manager03" src="https://github.com/user-attachments/assets/e350f05f-7dff-4777-86d5-152adf1c4c0c" />

When you press OK, you must confirm to use the script as user root by entering your Synology's password.

To run the script, mark it in the list and click "run".
