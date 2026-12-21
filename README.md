# WCF Wind Turbine Telemetry & Analytics

Predmet: **Virtuelizacija procesa (VP)**, FTN Novi Sad (PSI / E3).  
Originalni timski repozitorijum: [dimitrijeninkovic/Virtualizacijaprojrepopr8485](https://github.com/dimitrijeninkovic/Virtualizacijaprojrepopr8485)

![System Architecture](Skica%20sistema.png)

## Opis

C# WCF aplikacija za slanje CSV merenja sa vetrogeneratora ka serveru, čuvanje sesija prenosa na serveru, slanje događaja o toku prenosa i upozorenja kada vrednosti pređu definisane pragove.

## Tim

- Dimitrije Ninković (PR84/2023) - čitanje i izbor CSV fajlova, parsiranje zaglavlja, dijagram sistema
- Mladen Kovačević (PR85/2023) - struktura WCF projekta, čuvanje sesija na serveru, događaji prenosa i upozorenja analitike

## Projekti

- `Common/` - WCF ugovor (`IWindTurbineTransfer`), DTO modeli i fault ugovori (`DataFormatFault`, `ValidationFault`)
- `Service/` - WCF host (`WindTurbineTransferService`), `ServerSessionStorage`, `WindTurbineAnalytics` i događaji
- `Client/` - `CsvSampleReader` i klijent za slanje podataka

## Pokretanje

Otvoriti `Vetrogenerator.sln` u Visual Studio-u (Windows, .NET Framework sa WCF podrškom). Prvo pokrenuti `Service`, zatim `Client`.
