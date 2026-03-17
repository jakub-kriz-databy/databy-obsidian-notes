**Účastníci:** Martin Černý, DM, Mirek Kolařík, Jakub Kříž

**Projekt:** Propojení on-premise ERP (ESO9) do datového skladu (BigQuery)

### 1. Business Kontext a Rozsah (Scope)

- **Geografický zásah:** Česko (CZE) a Slovensko (SK).    
- **Objemy dat**    
    - **Subjekty:** cca 16 000 záznamů.        
    - **Objednávky:** cca 4 000 měsíčně.        
    - **Produkty (SKUs):** cca 10 000 záznamů.        
- **Schvalovatel dat:** Pan Malík.   

### 2. Technická Specifikace API

- **Typ rozhraní:** REST API (custom řešení na míru).    
- **Metody:** Striktně **POST** pro všechny dotazy.    
- **Formát dat:** Čistý **JSON**     
- **Dokumentace:** Dostupný **SWAGGER**    
- **Omezení:** API vrací max 100 záznamů
- **Throttling:** Implementována ochrana proti přetížení (Throttling) - 429 STATUS CODE. 
- **Read-only:** Požadován je přístup **pouze pro čtení**.   
### 3. Infrastruktura a Bezpečnost

- **Umístění:** On-premise server (vystaveno na IP, Portu a Endpointu).    
- **IT Kontakt:** Pan Kapičák (it@medplus.cz).    
- **Konektivita:** Řeší se otázka VPN (bude upřesněno).    
- **Autentizace:**    
    1. **Basic Auth** pro získání tokenu.        
    2. **Bearer Token** pro následnou komunikaci (platnost tokenu zatím neznámá).        
- **Ochrana dat:** V datech se vyskytují **PII** (osobní údaje – e-maily, telefonní čísla), které bude nutné v BigQuery adekvátně zabezpečit nebo maskovat.    
### 4. Datová Architektura a Inkrementalita

- **Databáze:** Relační schéma na pozadí.    
- **Unikátnost:** Každý záznam má interní ID, které je unikátní v rámci celé databáze, ale už ne nutně napříč více databázemi, regiony.    
- **Inkrementální nahrávání:** Jako "Cursor" bude sloužit **poslední záznam** vrácený z API. Skript tedy bude stahovat data od posledního známého ID/času dále.    
### Poznámky

1. **Swagger** dobrý pro `dlt` (data load tool)     
2. Jelikož jsou všechny požadavky typu POST, budeme muset parametry filtrů (např. časové rozmezí pro inkrementální sync) posílat v těle (body) požadavku, nikoliv v URL.    
3. Server on-premise a za firewallem, bude Cloud Run potřebovat buď **Serverless VPC Access** (pokud se připojíme přes VPN/Interconnect), nebo budeme muset na straně IT povolit (whitelist) odchozí IP adresy z Google Cloudu.    
4. **Zpracování PII:** V BigQuery tato pole (emaily, tel.) označit pomocí **Policy Tags**, aby k nim měli přístup jen vybraní uživatelé.