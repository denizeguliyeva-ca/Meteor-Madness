mkdir .\static 
copy app.js diag.html index.html styles.css worker_kepler.js

Open PowerShell

mkdir .\static\vendor -Force
Invoke-WebRequest https://unpkg.com/leaflet@1.9.4/dist/leaflet.js -OutFile .\static\vendor\leaflet.js
Invoke-WebRequest https://unpkg.com/leaflet@1.9.4/dist/leaflet.css -OutFile .\static\vendor\leaflet.css
Invoke-WebRequest https://unpkg.com/three@0.152.2/build/three.min.js -OutFile .\static\vendor\three.min.js
Get-ChildItem .\static\vendor | Select Name,Length

Or copy from Github
