##	REST API

- Badatel se musí nejprve autentifikovat, tj. přihlásit prostřednictvím volání `/api/login`. Pro vyhledání relevantních publikací slouží koncový bod `/api/search`.
- Koncové body na adrese `/api/publications/{id}` slouží k získání přehledu o publikacích, popř. jejich součástí (čísel u periodik, konkrétních stran) dostupných v systému Kramerius+.
- Koncové body na adrese `/api/exports/` slouží pro 
  - získání přehledu o exportovaných publikacích (`/api/exports/list`), 
  - pro spuštění procesu exportování s požadovanými parametry (`/api/exports/{id}/csv` apod.) 
  - nebo ke stažení souboru, který na základě exportu publikace vznikl (`/api/exports/download/{id}`).

Podrobnější a aktuální informace o programovém rozhraní REST API jsou dostupné z URL adresy pro dokumentaci pomocí OpenAPI ve tvaru `https://{DL4DH-Feeder-instance-url}/swagger-ui/index.html?configUrl=/v3/api-docs/swagger-config`
