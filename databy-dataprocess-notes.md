# airflow

ubuntu, docker

portainery

bi, dev, marko, cobra (manual power bi), dev (z lokalnich disku)

dokument remote workstation

git proces bez branches

dag-

adverity

schedued query

logy jsou na sitovem  disku

github copilot na analytics@databy.io

### extractory

- historicky fabrik, deprecated - pipeline a dataflows

- keboola, bq, pbi - drahé

- adverity - primárně pro mkt zdroje - marko projekt

- minoritně direct inport do bq od klienta

- někdo sype data do gcs

- historicky pbi datagateway

- obecně skoro nic custom

### todo

- auto cert renewal

- one man army

- git workflow

- secret a conf manager

- napojeni katalogu

- generator dokumentace

- přepracovat pythony, hoisting variables aka scheduler

- spamování slacku notifikacema

- start date v airflow (není state management)

- neni incremental load, jen full loady

- šifrování mašiny na lokálním serveru - https

- backupy

### migrace do cloudu

- obavy z ceny

### pain

- observability

- network issues

## Přístupy

btw obecně by všude měl být přístup přes [analytics@databy.io](mailto:analytics@databy.io) takže přes to si můžeš případně udělit přístupy / oprávnění ![:smile:](https://a.slack-edge.com/production-standard-emoji-assets/14.0/google-medium/1f604@2x.png) ... ještě k BigQuery - tam jsem vás oba nechal přidat do skupiny "BI tým" ([bi@databy.io](mailto:bi@databy.io)) a v každém BigQuery projektu nastavujeme přístupy owner na tuto skupinu + owner na [analytics@databy.io](mailto:analytics@databy.io) (je sice součástí skupiny ale pro jistotu ![:smile:](https://a.slack-edge.com/production-standard-emoji-assets/14.0/google-medium/1f604@2x.png) ) ... pak případně když napojujeme Google Sheety do BigQuery tak taky rovnou dávám stejně přístupy ... v MS prostředí používáme jen [analytics@databy.io](mailto:analytics@databy.io) kvůli PBI licenci, nicméně do klientských tenantů máme zřízené i "interní účty" - ne všechno lze dobře nastavit s účtem hosta ([analytics@databy.io](mailto:analytics@databy.io))
