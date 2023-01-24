##	API Guide  

- The researcher must first authenticate, i.e. log in via the `/api/login` call. The `/api/search` endpoint is used to search for relevant publications.
- The endpoints at `/api/publications/{id}` are used to get an overview of the publications or their components (issues of periodicals, specific pages) available in the Kramerius+ system.
- Endpoints at `/api/exports/` are used to 
  - to get an overview of exported publications (`/api/exports/list`), 
  - to start the export process with the required parameters (`/api/exports/{id}/csv`, etc.). 
  - or to download the file that was created by exporting a publication (`/api/exports/download/{id}`).

More detailed and up-to-date information about the REST API is available from the OpenAPI documentation URL of the form `https://{DL4DH-Feeder-instance-url}/swagger-ui/index.html?configUrl=/v3/api-docs/swagger-config`

### Examples

The tutorial for working with the DL4DH Feeder REST API is in Postman [public repository](https://www.postman.com/dl4dh-tests/workspace/dl4dh-feeder).

##	Návod k použití API 

- Badatel se musí nejprve autentifikovat, tj. přihlásit prostřednictvím volání `/api/login`. Pro vyhledání relevantních publikací slouží koncový bod `/api/search`.
- Koncové body na adrese `/api/publications/{id}` slouží k získání přehledu o publikacích, popř. jejich součástí (čísel u periodik, konkrétních stran) dostupných v systému Kramerius+.
- Koncové body na adrese `/api/exports/` slouží pro 
  - získání přehledu o exportovaných publikacích (`/api/exports/list`), 
  - pro spuštění procesu exportování s požadovanými parametry (`/api/exports/{id}/csv` apod.) 
  - nebo ke stažení souboru, který na základě exportu publikace vznikl (`/api/exports/download/{id}`).

Podrobnější a aktuální informace o programovém rozhraní REST API jsou dostupné z URL adresy pro dokumentaci pomocí OpenAPI ve tvaru `https://{DL4DH-Feeder-instance-url}/swagger-ui/index.html?configUrl=/v3/api-docs/swagger-config`

### Ukázky

Ukázky práce s REST API aplikace Feeder je ve [veřejném repozitáři](https://www.postman.com/dl4dh-tests/workspace/dl4dh-kramerius) programu Postman.