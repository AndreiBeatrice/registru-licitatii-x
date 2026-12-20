# Registru licitații – Compania „X” (asistent AI)

Aplicație web simulată, creată cu Claude pentru lucrarea practică „Implementarea inteligenței artificiale în cadrul companiei X pentru optimizarea unui proces intern”, la cursul Utilizarea inteligenței artificiale (APSAP).

**Procesul optimizat:** centralizarea și sortarea licitațiilor (domeniul Administrativ).

## Ce face

- Încadrează 40 de anunțuri simulate în *Relevant*, *De verificat* sau *Nerelevant*, cu motiv.
- Rulează analiza pe lot, cu progres animat, și permite adăugarea unui anunț nou.
- Arată de ce a fost încadrat fiecare anunț și permite modificarea criteriilor firmei.
- Oferă filtre, căutare, sortare, grafice (distribuție, termene) și butoane de aprobare umană.
- Generează sinteza zilnică (ciornă) și evidența în format CSV.

AI-ul propune, omul decide: aplicația nu trimite și nu șterge nimic.

## Cum se deschide

Deschide fișierul `index.html` într-un browser. Nu are nevoie de instalare sau de server.

## Conținut

- `index.html` – aplicația
- `data/licitatii_simulate.csv` – cele 40 de anunțuri simulate
- `PROMPT.md` – promptul folosit pentru construirea aplicației

## Limitări

Datele și autoritățile sunt inventate, iar încadrarea se face după reguli simple, nu cu un model AI real. Valorile KPI (120 → 20 min, 6 → 1 erori, 100 → 25 lei) sunt un scenariu simulat.
