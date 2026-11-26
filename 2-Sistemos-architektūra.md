# 2. Sistemos architektūra

**Sistemos sudedamosios dalys:**
- Kliento pusė (Front-End) – React su TypeScript (Vite), talpinama Azure Static Web Apps
- Serverio pusė (Back-End) – ASP.NET Core 10 Minimal API su EF Core ir JWT autentifikacija, talpinama Azure App Service
- Duomenų bazė – Azure SQL Database (MSSQL)

2.1 paveikslėlyje pavaizduota sistemos diegimo diagrama. Sistemos talpinimui naudojamas Microsoft Azure debesis, resursų grupė `glazeaudio-rg`. Kiekviena sistemos dalis diegiama į atskirą Azure paslaugą. Internetinė aplikacija naršyklei pateikiama per HTTPS protokolą. Aplikacija per HTTPS kreipiasi į GlazeAudio API, siųsdama JWT prieigos žetoną. GlazeAudio API vykdo duomenų mainus su duomenų baze – tam naudojama EF Core ORM sąsaja (TDS protokolas, 1433 prievadas).

<p align="center"><img src="images/diegimo-diagrama.png" alt="Diegimo diagrama" width="900"><br><em>2.1 pav. Sistemos GlazeAudio diegimo diagrama</em></p>

Duomenų bazės schema atnaujinama automatiškai paleidus API ir pritaikius naujas EF Core migracijas. Slapti duomenys (duomenų bazės prisijungimas, JWT parašo raktas) saugomi App Service nustatymuose ir GitHub paslaptyse, kad nebūtų lengvai prieinami.


---

← [[1. Sprendžiamo uždavinio aprašymas|1 Sprendžiamo uždavinio aprašymas]]  ·  [[3. Naudotojo sąsajos projektas|3 Naudotojo sąsajos projektas]] →
