# Use Case: Finanční plán pro Vendor Marketing

## 1. Základní přehled a Cíle

Tento use-case popisuje proces tvorby, správy a vyhodnocování finančního plánu pro Vendor Marketing (prodej mediálního prostoru a obsahu). Cílem je efektivně plánovat náklady a výnosy z mediálních aktivit, sledovat jejich plnění a porovnávat plán s realitou.

	
- **Klíčový princip:** Plánování nákladů (nákupní ceny) vs. predikce prodeje (prodejní ceny).
    

## 2. Plánovací proces (Workflow)

### Fáze 1: Strategický plán (Top-down)

1. **Board:** Definuje strategický plán (High-level).
    
2. **Finanční rámec:** Plán musí sedět vůči celkovému finančnímu plánu společnosti.
    
3. **Roční přehled:** Plánuje se na kalendářní rok s převodem na fiskální rok.
    

### Fáze 2: Detailní plánování (Bottom-up)

1. **Rozpad na média:** Plán se ukládá do systému na úrovni typů médií (Plochy, Reklama, Video atd.).
    
    - Objem: Cca 800 typů médií.
        
    - Ceník: Tisíce ceníkových položek.
        
2. **Kampaňový manažer:** Připravuje detail kampaně.
    
3. **Marketing:** Dodává content (obsah) podle schváleného plánu.
    
4. **Geografie:** Media produkty jsou definovány "per country" (cena se mění dle země).
    

### Fáze 3: Rezervace a Exekuce

1. **Rezervační proces:** Média fungují na bázi rezervací (co, kdy a jak se může dělat).
    
2. **Časové omezení:** Vendor může rezervovat nebo rušit mediální prostor pouze do určitého času (deadline).
    
3. **Segmentace:** Na úrovni aktivity se přiřazují produkty/segmenty dle analytického produktového stromu.
    

## 3. Funkční požadavky na systém

### Správa verzí (Versioning)

- **Dynamika:** Plán se v čase vyvíjí a mění se podle situace (změní se vícekrát za rok).
    
- **Identifikace:** Musí být jasné, který plán je aktuálně platný (Jednotný plán).
    
- **Porovnávání:** Možnost porovnání aktuálního plánu s jinými verzemi (historickými nebo alternativními).
    
- **Schvalování:** Existuje formální proces schvalování plánu.
    

### Finanční logika

- **Ceny:**
    
    - Sleduje se **Nákupní cena** (Náklad) – primární pro plán.
        
    - Sleduje se **Prodejní cena** (Výnos) – rozdíl tvoří marži.
        
    - Požadavek na predikci prodeje.
        
- **Fakturace a Čas:**
    
    - Faktura se rozděluje podle měsíců.
        
    - Datum aktivity vs. Datum claimu (nároku) vs. Datum plánu (principiálně by mělo sedět, řeší se offsety).
        
    - Princip: "Platím to, co mám zaplatit".
        

## 4. Datový model a Reporting

### Fakta (Měřitelné údaje)

- Plan (Plán)
    
- Run-rate (Průběžný stav)
    
- Realita (Skutečnost)
    
- Forecast nákladů (Předpověď)
    
- Objem dat: 40–60 tisíc jednotek práce.
    

### Dimenze (Pohledy)

- **Čas:** Rok, Kvartál, Měsíc, Týden (stejná granularita pro datum nákladu).
    
- **Média:** Media typ 1, Media typ 2.
    
- **Produkt/Segment:** Dle produktového stromu.
    
- **Verze:** Verze plánu vs. Realita.
    

### Reporting a KPI

- **Plan vs. Realita:** Pohledy na různé granularitě v čase.
    
- **Stav kanálu:** Identifikace pře-investovaných nebo pod-investovaných kanálů.
    

## 5. Systémová architektura a Integrace
    

        
- **Historie dat:**
    
    - Celková historie: 20 let.
        
    - Aktivní pohled: 5–7 let zpátky.
        

        

## 6. Governance a Bezpečnost

- **Citlivost dat:** Data jsou citlivá (finanční a strategická).
    
- **Role a Oprávnění:**
    
    - Nutnost definovat role s omezeným pohledem (View rules).
        
    - Řízení pravidel pro zpracování dat.