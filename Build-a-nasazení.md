# Vytvoření databáze
Ze všeho nejprve je zapotřebí vytvořit databázi. SQL skript pro vytvoření databáze neobsahuje definici databáze. Proto je potřeba nejprve zvolit databázi, do které se má skript naimportovat. Např. pomocí `USE <DB_NAME>;`.

# Frontend
## Build frontendu
Frontendovou část aplikace je nejprve zapotřebí sestavit. Ve složce **ui** v projektu zadáme příkaz `npm run build`. To nám vytvoří ve složce **ui/build** soubory, které je třeba nakopírovat do umístění aplikace na webserveru.
 
**POZOR!**
Sestavená aplikace obsahuje konfigurační soubor, který je zapotřebí vynechat při nahrávání aplikace na webserver. Ztratili by jsme tak nastavení konfigurace. 

## Konfigurace frontendu
Konfigurační soubor frontendu je config.js a je možné jej najít ve složce ui/src.

**index.html**
Pro správné načtení konfiguračního souboru je zapotřebí nadefinovat `<base href="">` v sestaveném index.html Jako hodnotu pro href dosadíme cestu k index.html. Např. http://students.kiv.zcu.cz/~schutzp/

**Konfigurační soubor:**
 
`{
  "API_URL": "http://localhost/backend/api/v1",
  "VERSION": "0.0.1",
  "APP_DIRECTORY": ""
}`

<table>
<thead>
<tr><td>Konfigurační parametr</td><td>Popis</td></tr>
</thead>
<tbody>
<tr><td>API_URL</td><td>Základní cesta do API aplikace</td></tr>
<tr><td>VERSION</td><td>Verze aplikace</td></tr>
<tr><td>APP_DIRECTORY</td><td>V tuto chvíli se jedná o redundantní parametr. Vzhledem k použití hash routeru není nutné tuto hodnotu vyplňovat. Bude odebrán.</td></tr>
</tbody>
</table>

# Backend
Backendovou část aplikace není nutné sestavovat. Stačí pouze nahrát na příslušné umístění na webserveru.

**POZOR!**
Je zapotřebí dát pozor, aby nedošlo k přepsání konfiguračního souboru při nahrávání na server, aby jsme nemuseli znovu nastavovat připojení k DB

## Konfigurace backendu
Ke konfiguraci backendové části slouží soubor DB_conf.php a je možné jej nalézt ve složce backend/database. V tomto souboru nastavujeme pouze připojení k DB

# Přihlášení do aplikace
Po nainstalování aplikace je heslo nastavené na admin.
Pro změnu hesla je zapotřebí nahrát nový hash do tabulky user_authentication. Heslo se vygeneruje pomocí http://students.kiv.zcu.cz/~schutzp/backend/api/v1/tools/generatePassword.php?password={PASSWORD} 
