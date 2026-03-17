Ahoj,

tvůj GCP sandbox projekt je připraven. Máš v něm nastavena plná oprávnění, což ti dává maximální svobodu při experimentování, ale zároveň na tebe přenáší plnou odpovědnost za generované náklady. Prosím o dodržování následujících pravidel:

**1. Monitoring nákladů a budget** V projektu je nastaven budget alert na 40 USD. Tento alert tě pouze informuje e-mailem, **neobsahuje žádný automatický killswitch**. Pokud dojde k prudkému nárůstu nákladů, služby zůstanou aktivní až do tvého manuálního zásahu. Průběžně proto kontroluj sekci Billing přímo v konzoli.

**2. Kritické služby (High Spend)** Tyto služby dokáží vyčerpat budget během několika hodin nebo mají vysoké fixní náklady:

- **Vertex AI:** Pozor na běžící Endpoints a GPU instance. Účtují se za každou hodinu běhu, i když jsou neaktivní.
    
- **Cloud Spanner & GKE:** Tyto služby stojí peníze už jen tím, že existují. Neškálují na nulu, takže je po testování ihned smaž.
    
- **Dataflow & Dataproc:** Analytické joby mohou díky autoscalingu nekontrolovaně narůst. Vždy definuj maximální počet workerů.    


**3. Pravidla pro efektivitu a bezpečnost**

- **BigQuery:** Před spuštěním každého dotazu zkontroluj v pravém horním rohu konzole odhadovaný objem dat (Query dry run). Vyhýbej se dotazům „SELECT *“ nad velkými nepartitionovanými tabulkami.
    
- **Gemini API:** Pokud si vytvoříš API klíč pro CLI, nikdy jej neukládej (necommituj) do repozitáře. Platba probíhá za tokeny, proto „prompt wisely“.
    
- **Firebase & Cloud Run:** Jsou bezpečné, dokud se držíš v rámci standardního testovacího provozu a Free tieru.


**4. Prevence „tichých nákladů“ (Cleanup)** Sandbox není určen pro trvalý běh služeb. Jakmile s experimentem skončíš, odstraň všechny resources. Dej si pozor zejména na:

- **Unattached Disks:** Smazání VM automaticky nesmaže disk, pokud to explicitně nenastavíš.
    
- **Unused Static IPs:** Rezervovaná, ale nepřiřazená statická IP adresa je účtována vyšší sazbou.
    
- **Idle Endpoints:** Vždy smaž nepoužívané modely a endpointy ve Vertex AI.
    

Díky, že se chováš jako dobrý hospodář a hlídáš společné prostředky.

