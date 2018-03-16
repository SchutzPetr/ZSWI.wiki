## Home
###  Prvotní zadání docházkového systému 
- funkční, graficky přívětivý systém pro zaznamenávání docházky    
- možnost vytvořit osobu s typem úvazku (počet smluvních hodin + historie předchozích úvazků) a s projekty a výzkumem, na kterých pracuje+ zadání pracovní doby, včetně přestávek + možnost editace (celým sekretariátem)
- automatické generování počtu odpracovaných hodin (celkem + v jednotlivých výzkumech) po vložení dovolené (i půldenní) a služebních cest (prací mimo pracoviště)
- možnost zvolit, zda zaměstnán v rámci KIV, nebo NTIS, příp. obojí
- přenos pracovních dní a víkendů v závislosti na kalendáři daného roku
- při vygenerování příslušného dokumentu pro daný měsíc konkrétního pracovníka
předvyplněné jméno, včetně titulů a ponechat prostor pro podpis pracovníka a nadřízeného, včetně prostoru pro vyplnění data podpisu

### Způsob implementace
Systém bude implementován jako webová aplikace, konkrétně jako SPA([Single-page application](https://en.wikipedia.org/wiki/Single-page_application)). Tento web poběží na serveru KIV.

### Použité technologie
- Backend PHP
- Frontend HTML5, CSS3, Javaccript, ReactJS
- Databáze MySQL