# Quick Start
# Deploy geome-db
cd /home/consultant/code/geome-db
git pull
gradle war
sudo cp /home/consultant/code/geome-db/build/libs/geome-db.war /usr/share/jetty9/webapps.off/geome-db.war
sudo chown jetty /usr/share/jetty9/webapps/geome-db.war

# Deploy bcid
cd /home/consultant/code/geome-db
git pull
gradle war
sudo su
cp /home/consultant/code/bcid/build/libs/bcid.war /usr/share/jetty9/webapps.off/bcid.war
chown jetty /usr/share/jetty9/webapps/bcid.war

# Installing postgres
See instructions in README
User biscicol
Install under user postgres
store incoming data under /media/volumes

restore bcid, then network_1, then public

copy swagger files to /opt/swagger

# Jetty 9 Setup More Detailed Instructions
1) Directory layout (target state)
/usr/share/jetty9/                 # JETTY_HOME and JETTY_BASE (per your service)
├─ start.jar
├─ start.ini                       # <-- use the one below
├─ etc/...
├─ lib/...
├─ contexts/                       # (unused for these apps)
│    (empty)
├─ webapps/                        # Context XMLs only (Jetty deploy provider watches here)
│  ├─ geome-db.xml                 # <-- context file (points to WAR in webapps.off)
│  └─ bcid.xml                     # <-- context file (points to WAR in webapps.off)
├─ webapps.off/                    # <-- actual WAR files (monitoredDir)
│  ├─ geome-db.war
│  └─ bcid.war
└─ work/ ...                       # Jetty’s volatile work dirs (do not manage)


Persistent temp (extraction) directories (owned by jetty:jetty):

/var/lib/jetty9/webapps/
├─ geome-db/
└─ bcid/

2) Files
/usr/share/jetty9/start.ini
#===========================================================
# Jetty Startup
#
# Starting Jetty from this {jetty.home} is not recommended.
# A proper {jetty.base} directory should be configured, instead
# of making changes to this {jetty.home} directory.
#===========================================================

--module=home-base-warning

# Classpath and core server
--module=ext
--module=server

# JSP / JSTL (needed by your apps)
--module=jsp
--module=jstl

# Resources (optional but harmless)
--module=resources

# Deployment provider (watches a directory for WARs / context XMLs)
--module=deploy

# WebSockets (your stack includes javax.websocket)
--module=websocket

# HTTP connector
--module=http

### HTTP Connector Configuration
# jetty.http.host=0.0.0.0
# jetty.http.port=8080

### Deploy provider settings
# Default would be "webapps", but we intentionally point to "webapps.off"
# so that ONLY the context XMLs in /usr/share/jetty9/webapps are active,
# and the WARs themselves sit in /usr/share/jetty9/webapps.off.
jetty.deploy.monitoredDir=webapps.off

# (Optional, defaults shown)
# jetty.deploy.scanInterval=1
# jetty.deploy.extractWars=true


Your systemd unit already starts Jetty with --ini=/usr/share/jetty9/start.ini.
Verify: sudo -u jetty java -Djetty.home=/usr/share/jetty9 -Djetty.base=/usr/share/jetty9 -jar /usr/share/jetty9/start.jar --list-config | grep -i monitoredDir

/usr/share/jetty9/webapps/geome-db.xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE Configure PUBLIC "-//Jetty//Configure//EN" "http://www.eclipse.org/jetty/configure_9_3.dtd">
<Configure class="org.eclipse.jetty.webapp.WebAppContext">
  <!-- URL context -->
  <Set name="contextPath">/geome-db</Set>

  <!-- Point at the WAR in webapps.off -->
  <Set name="war"><SystemProperty name="jetty.base"/>/webapps.off/geome-db.war</Set>

  <!-- Persist extracted artifacts (JSP compiles, etc) across restarts -->
  <Set name="persistTempDirectory">true</Set>
  <Set name="tempDirectory">/var/lib/jetty9/webapps/geome-db</Set>
</Configure>

/usr/share/jetty9/webapps/bcid.xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE Configure PUBLIC "-//Jetty//Configure//EN" "http://www.eclipse.org/jetty/configure_9_3.dtd">
<Configure class="org.eclipse.jetty.webapp.WebAppContext">
  <!-- URL context -->
  <Set name="contextPath">/bcid</Set>

  <!-- Point at the WAR in webapps.off -->
  <Set name="war"><SystemProperty name="jetty.base"/>/webapps.off/bcid.war</Set>

  <!-- Persist extracted artifacts (JSP compiles, etc) across restarts -->
  <Set name="persistTempDirectory">true</Set>
  <Set name="tempDirectory">/var/lib/jetty9/webapps/bcid</Set>
</Configure>


Note: we keep context XMLs in webapps/ (so you can tweak config without touching WARs), while the WARs live in webapps.off/ because start.ini sets jetty.deploy.monitoredDir=webapps.off.

3) One-time setup commands
# As root (or with sudo) on the Jetty host

# Create the monitoredDir for WARs
mkdir -p /usr/share/jetty9/webapps.off
chown -R jetty:jetty /usr/share/jetty9/webapps.off

# Create persistent temp/extraction dirs
mkdir -p /var/lib/jetty9/webapps/geome-db /var/lib/jetty9/webapps/bcid
chown -R jetty:jetty /var/lib/jetty9/webapps

# Put WARs in webapps.off
cp /path/to/geome-db.war /usr/share/jetty9/webapps.off/
cp /path/to/bcid.war     /usr/share/jetty9/webapps.off/
chown jetty:jetty /usr/share/jetty9/webapps.off/*.war

# Drop the context XMLs
tee /usr/share/jetty9/webapps/geome-db.xml >/dev/null <<'XML'
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE Configure PUBLIC "-//Jetty//Configure//EN" "http://www.eclipse.org/jetty/configure_9_3.dtd">
<Configure class="org.eclipse.jetty.webapp.WebAppContext">
  <Set name="contextPath">/geome-db</Set>
  <Set name="war"><SystemProperty name="jetty.base"/>/webapps.off/geome-db.war</Set>
  <Set name="persistTempDirectory">true</Set>
  <Set name="tempDirectory">/var/lib/jetty9/webapps/geome-db</Set>
</Configure>
XML

tee /usr/share/jetty9/webapps/bcid.xml >/dev/null <<'XML'
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE Configure PUBLIC "-//Jetty//Configure//EN" "http://www.eclipse.org/jetty/configure_9_3.dtd">
<Configure class="org.eclipse.jetty.webapp.WebAppContext">
  <Set name="contextPath">/bcid</Set>
  <Set name="war"><SystemProperty name="jetty.base"/>/webapps.off/bcid.war</Set>
  <Set name="persistTempDirectory">true</Set>
  <Set name="tempDirectory">/var/lib/jetty9/webapps/bcid</Set>
</Configure>
XML

chown jetty:jetty /usr/share/jetty9/webapps/*.xml

# Ensure systemd uses the start.ini we expect
systemctl cat jetty9 | sed -n '1,160p'    # confirm ExecStart has --ini=/usr/share/jetty9/start.ini
# If not, create /etc/systemd/system/jetty9.service.d/override.conf with the proper ExecStart and then:
# systemctl daemon-reload

# Restart Jetty
systemctl restart jetty9

4) How to deploy / update WARs
# Put new WARs into the monitoredDir
cp geome-db.war /usr/share/jetty9/webapps.off/
cp bcid.war     /usr/share/jetty9/webapps.off/
chown jetty:jetty /usr/share/jetty9/webapps.off/*.war

# Bounce Jetty (safe and simple)
systemctl restart jetty9


Because the contexts are static XML files, you rarely need to touch them when deploying a new WAR—just replace the WAR and restart. (Hot redeploy will often work too, but a restart is cleaner.)

5) Verifications

Jetty is listening:

ss -ltnp | grep :8080


Deploy provider points to webapps.off:

sudo -u jetty java -Djetty.home=/usr/share/jetty9 -Djetty.base=/usr/share/jetty9 \
  -jar /usr/share/jetty9/start.jar --list-config | grep -i monitoredDir
# Expect: jetty.deploy.monitoredDir = webapps.off


Basic app checks:

# geome-db will often return 403 at "/" due to DefaultServlet settings; hit a known API path if you have one.
curl -i http://127.0.0.1:8080/geome-db/

# bcid exposes OAuth at /oAuth2/token
curl -i -X OPTIONS http://127.0.0.1:8080/bcid/oAuth2/token
# Expect 200/204/405 (anything but 404 indicates the context is mounted)


Logs (look for webapp deployment / errors):

journalctl -u jetty9 -n 300 --no-pager

6) About the persistent temp directory

With persistTempDirectory=true and tempDirectory=/var/lib/jetty9/webapps/<app>, Jetty keeps extracted/transient artifacts across restarts (e.g., compiled JSPs).

It may not always fill up immediately—if the app doesn’t need to extract much (no JSPs, no unpack-needed libs), you might see the directory stay sparse/empty. That’s normal.

You’ll still see Jetty’s own volatile work dirs under /usr/share/jetty9/work/jetty-*—that’s expected and separate from your per-app tempDirectory.

That’s it. If you want this bundled as files (start.ini + both XMLs + this readme), I can spit out a tarball too.
