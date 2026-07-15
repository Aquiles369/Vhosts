<h1 align="center">𓆩⚜𓆪 Vhosts 𓆩⚜𓆪</h1>	


<br>


<p align="center">
 <img  height="470rem" alt="GIF" src="https://media1.giphy.com/media/v1.Y2lkPTc5MGI3NjExNGVobTlmc2NtcXhsZ3VsMmhoMWI2M3VsOWNsc3Y2cnJqdmM4aTYyYSZlcD12MV9pbnRlcm5hbF9naWZfYnlfaWQmY3Q9Zw/2vqbf0XLqVv5dQt6m8/giphy.gif"/>
</p>

##

### <picture> <img src = "https://media0.giphy.com/media/v1.Y2lkPTc5MGI3NjExZXYxYXo2cnQwZnpuMXZtM3FodzE4anc1eGd3NG1lbmdsZGZsYzhoayZlcD12MV9pbnRlcm5hbF9naWZfYnlfaWQmY3Q9Zw/JvUKU9HG4qaM2kQDgc/giphy.gif" width = 75px>  </picture> ༒︎ Vhosts  ༒︎

<br>

 𓆩⚜𓆪  En esta sección encontrarás información sobre Virtual Hosts (vHosts) y las vulnerabilidades que pueden ocultar dentro de un programa de Bug Bounty. Aprenderás a identificar aplicaciones, paneles, APIs y servicios no documentados mediante la manipulación del encabezado Host y el análisis de las respuestas del servidor. Una correcta enumeración de vHosts permite ampliar la superficie de ataque y descubrir activos ocultos donde pueden existir vulnerabilidades como IDOR, SSRF, RCE, exposición de información, fallos de autenticación y configuraciones inseguras.<br><br>

✦ Es la colección de informes más completa que pude lograr, buscando en diferentes rincones de Internet.<br><br>

<b> ✦ Tip:</b> en caso de que FreeMedium esté caído, casi siempre aparece algún mirror o alternativa similar.<br><br>

✦ Las técnicas y patrones generales de cada informe me los reservo, al menos hasta el momento de publicar mi tool web, anteriormente llamada <b>Excalibur</b> y hoy en 
  día llamada <b>  ❦ Lanza del Cielo Invertida ❦ </b>.<br><br>

𓆩⚜𓆪 Saludos 𓆩⚜𓆪


<br>
<picture> <img src="https://user-images.githubusercontent.com/74038190/212284115-f47cd8ff-2ffb-4b04-b5bf-4d1c14c0247f.gif" width ="1050" > </picture>
<br>

### <picture> <img src = "https://media3.giphy.com/media/v1.Y2lkPTc5MGI3NjExdm90d252ZWdlbHhlOWcyaDJxang5eHV3aXNudnR2bXdhNXdpMWNsdiZlcD12MV9pbnRlcm5hbF9naWZfYnlfaWQmY3Q9Zw/Bs5HuZNtjL0UHgFBPv/giphy.gif" width = 80px>  </picture> ༒︎ Vhosts  ༒︎

<br><br>

**✦ En esta sección encontrarás 14 informes reales sobre Vhosts y casos generales de bug bounty que leí, estudié y guardé en mi gestor personal de informes para bug bounty.**
<br><br>


## ꧁ Lista de informes link directo ꧂
```yam
https://hamidcyberr.medium.com/subdomain-vs-vhost-5c16e8acb7bd
https://freedium-mirror.cfd/https://medium.com/@mrclimp/virtual-host-enumeration-a-comprehensive-walkthrough-73d92dd74c16
https://msnrasel1.medium.com/vhost-discovery-for-bug-bounty-hunters-8ad2f1caa83d
https://medium.com/r3d-buck3t/virtual-host-enumeration-for-uncovering-hidden-subdomains-e800625c2b8f
https://medium.com/@Abdox11/from-misconfigured-virtual-host-routing-to-internal-source-code-disclosure-8ef3e7c86788
https://medium.com/@hello.cybeague/unleashing-gobuster-advanced-recon-enumeration-for-professionals-9af46f16f3fa
https://medium.com/@vivekbhatt2002/gobuster-enumeration-tools-1-d3c15e2009e5
https://medium.com/@ayushlucky/ffuf-fuzz-webapp-faster-4efc1cc81b72
https://medium.com/@tarpeg007/web-penetration-tester-web-fuzzing-assignment-skills-assessment-7645610261ee
https://medium.com/@RaunakGupta1922/how-to-use-seclists-for-bug-bounty-what-to-use-when-to-use-and-exact-commands-fb25651ff03e
https://coffsec.medium.com/top-10-web-directory-fuzzing-tools-every-red-teamer-must-know-ec1a033ac21d
https://medium.com/@digistam/enumerating-b2cc23f8efb9
https://freedium-mirror.cfd/https://hossamshady.medium.com/advanced-recon-methodology-part-2-66c85acc9d4a
http://medium.com/@C0smicPrince/htb-analytics-by-ashbo3n-de9e510f7ff4
```
<br>



<br>
<picture> <img src="https://user-images.githubusercontent.com/74038190/212284115-f47cd8ff-2ffb-4b04-b5bf-4d1c14c0247f.gif" width ="1050" > </picture>
<br>

### <picture> <img src = "https://media3.giphy.com/media/v1.Y2lkPTc5MGI3NjExNmlieW1wZmNoenptenFhbThvNTV4Zm1lODQ1cnRkbmtuMjlzYW5uMCZlcD12MV9pbnRlcm5hbF9naWZfYnlfaWQmY3Q9Zw/3oFzmgLs92TmEDrO6I/giphy.gif" width = 80px>  </picture> “Analizar cientos de técnicas no te da más payloads, te da otra forma de observar aplicaciones.” <img src = "https://media3.giphy.com/media/v1.Y2lkPTc5MGI3NjExNmlieW1wZmNoenptenFhbThvNTV4Zm1lODQ1cnRkbmtuMjlzYW5uMCZlcD12MV9pbnRlcm5hbF9naWZfYnlfaWQmY3Q9Zw/3oFzmgLs92TmEDrO6I/giphy.gif" width = 80px>
<br><picture> <img src="https://user-images.githubusercontent.com/74038190/212284115-f47cd8ff-2ffb-4b04-b5bf-4d1c14c0247f.gif" width ="1050" > </picture>
