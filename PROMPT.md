# Prompt folosit pentru construirea aplicației

Prompt de copiat în Claude (conversație nouă). Este structurat pe contextul, sarcina, regulile și formatul cerute în curs.

---

**Context.** Lucrez în departamentul administrativ al companiei „X”, o firmă fictivă din industria echipamentelor speciale, care participă la proceduri de achiziție publică. Procesul pe care vreau să-l optimizez cu AI este centralizarea și sortarea anunțurilor de licitație: azi se face manual, durează aproximativ 2 ore pentru 40 de anunțuri și apar erori de transcriere și termene ratate.

**Sarcină.** Construiește o aplicație web dintr-un singur fișier HTML (fără server, fără cont), în limba română, care simulează un asistent AI pentru acest proces. Aplicația trebuie să permită:

1. Listarea a 40 de anunțuri simulate (autoritate contractantă, obiect, cod CPV, valoare estimată, termen de depunere, cerință eliminatorie opțională).
2. Încadrarea fiecărui anunț în Relevant / De verificat / Nerelevant, cu motivul scris.
3. Rularea animată a analizei pe lot, cu bară de progres.
4. Adăugarea unui anunț nou printr-un formular, cu încadrare imediată.
5. Un detaliu pe fiecare anunț, cu verificarea fiecărui criteriu (CPV, valoare, termen, cerințe).
6. Criterii editabile (valoare minimă, zile minime, coduri CPV), cu recalcularea imediată.
7. Filtre, căutare și sortare, un grafic al distribuției și unul al termenelor din următoarele 14 zile.
8. Butoane de Aprobă / Respinge pentru fiecare anunț și o bară cu numărul deciziilor.
9. O sinteză zilnică generată ca ciornă și copierea evidenței în format CSV.
10. Un tabel cu KPI înainte și după AI (timp, erori, volum, cost), marcat ca simulat.

**Reguli.**
- AI-ul propune, omul decide: aplicația nu trimite și nu șterge nimic, iar orice acțiune cu efect cere aprobarea utilizatorului.
- Datele sunt inventate și trebuie să fie marcate ca simulate; nu folosi numele unei firme reale.
- Încadrarea se face doar pe baza criteriilor din aplicație, fără presupuneri; la cifre și termene, motivul trebuie să arate valoarea verificată.
- Interfața trebuie să fie ușor de folosit pe telefon, cu contrast bun și mod întunecat.

**Format.** Un singur fișier `index.html`, cu stilurile și scripturile incluse, plus un fișier CSV cu cele 40 de anunțuri simulate. La final, spune-mi în trei rânduri ce face aplicația și ce limitări are.

---

## Prompturi de rafinare (feedback specific)

- „Adaugă un grafic cu termenele din următoarele 14 zile și marchează cu roșu pe cele din ultimele 7 zile.”
- „La fiecare anunț, arată bifat sau nebifat fiecare criteriu, ca să înțeleg de ce a fost încadrat așa.”
- „Adaugă un formular pentru anunț nou și încadrează-l imediat, cu motiv.”

## Prompt pentru agent zilnic (în proiect Claude, cu sarcină programată)

„În fiecare zi lucrătoare, la 8:00, analizează anunțurile noi din [sursă], extrage autoritatea, obiectul, codul CPV, valoarea și termenul, încadrează-le după criteriile firmei X și pregătește o sinteză de o pagină cu urgențele (termen în 7 zile). Format: listă cu buline, ton neutru. Nu trimite și nu șterge nimic; pregătește doar sinteza pentru mine.”
