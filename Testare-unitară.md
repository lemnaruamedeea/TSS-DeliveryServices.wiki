# 📈 Testare Unitară – Cuprins

- [Definiții esențiale](Definitii)
- [Articole științifice și pagini web relevante](Articole-Web)
- [Identificarea serviciilor și resurselor disponibile](Servicii-și-resurse)
- [Aplicații de testare](Aplicații-de-testare)

Această pagină oferă o privire de ansamblu asupra tehnicilor moderne de testare unitară în Java, aplicate pe un proiect de livrări reunind o serie de articole științifice, ghiduri și resurse online relevante pentru testarea sistemelor software.











# ✅ Testare aplicație: Calcul cost livrare

Acest proiect testează o aplicație care calculează costul unei livrări pe baza greutății, distanței și opțiunii de livrare prioritară.

<details>
<summary>📄 Detalii testare la nivel de instrucțiune</summary>

## 📌 Cerințe aplicație

- Greutatea trebuie să fie **mai mare decât 0**
- Distanța trebuie să fie **mai mare decât 0**
- Costul este calculat în funcție de greutate, distanță și dacă este prioritar
- Se aplică o **reducere** dacă livrarea este ușoară (<2kg) și **neprioritară**
- Costul total este **plafonat la 200**

---

## 🧪 Domeniul de intrări

Aplicația primește:

- `greutate`: număr real pozitiv
- `distanta`: număr real pozitiv
- `prioritara`: boolean (true/false)

### Clase de echivalență

#### Greutate
- **G1**: 0 < greutate ≤ 2 (ușoară)
- **G2**: 2 < greutate ≤ 10 (medie)
- **G3**: greutate > 10 (grea)
- **G4**: greutate ≤ 0 (invalidă)

#### Distanță
- **D1**: 0 < distanță ≤ 20 (scurtă)
- **D2**: distanță > 20 (lungă)
- **D3**: distanță ≤ 0 (invalidă)

#### Prioritate
- **P1**: true
- **P2**: false

---

## 🧾 Domeniul de ieșiri

- Cost calculat corect (pozitiv)
- Cost cu reducere aplicată
- Cost plafonat la 200
- Excepții pentru date invalide

---

## 🔄 Clase de echivalență combinate

| Cod     | Descriere                                              |
|---------|--------------------------------------------------------|
| C_111   | G1, D1, P2 – cu reducere                               |
| C_112   | G1, D1, P1 – prioritar                                 |
| C_121   | G2, D2, P2 – cost standard                             |
| C_122   | G2, D2, P1 – cost crescut                              |
| C_131   | G3, D2, P1 – plafonare cost                            |
| C_141   | G4, D1, P2 – excepție greutate                         |
| C_142   | G2, D3, P2 – excepție distanță                         |

---

## 🧩 Set de date de test (exemple concrete)

| Clasă   | Apel                            | Rezultat Așteptat                     |
|---------|----------------------------------|----------------------------------------|
| c_111   | Livrare(1.5, 10.0, false)        | reducere aplicată, cost sub 10        |
| c_112   | Livrare(1.5, 10.0, true)         | fără reducere, cost mai mare          |
| c_121   | Livrare(4.0, 30.0, false)        | cost normal                           |
| c_122   | Livrare(4.0, 30.0, true)         | cost mai mare                         |
| c_131   | Livrare(100.0, 500.0, true)      | cost plafonat la 200                  |
| c_141   | Livrare(0.0, 10.0, false)        | excepție: greutate invalidă           |
| c_142   | Livrare(3.0, 0.0, false)         | excepție: distanță invalidă           |

---

## 🧪 Acoperire la nivel de instrucțiune

Testele din clasa `TesteInstructiune` acoperă:

- toate instrucțiunile ramificate (`if`, `throw`, calcule, return)
- cazuri normale și excepționale
- aplicarea reducerii și a plafonării costului

</details>

<details>
<summary>✅ Tabel pentru acoperirea instrucțiunilor</summary>

| ID  | Instrucțiune verificată                                                       | Tip logică          | Test(e) care o acoperă                           | Comportament testat                                           |
|-----|--------------------------------------------------------------------------------|---------------------|--------------------------------------------------|--------------------------------------------------------------|
| I1  | `if (livrare.greutate <= 0 || livrare.distanta <= 0)`                         | Validare date       | `testGreutateZero()`, `testDistantaZero()`        | Validare date corespunzătoare livrării                       |
| I2  | Calcul cost de bază (`greutate * distanta`)                                    | Inițializare cost   | `testCostLivrare_usor_neprioritar`, `testCalculeazaCostLivrare_Prioritara` | Cost de bază corect calculat                                  |
| I3  | `if (livrare.greutate > 10)`                                                   | Decizie condițională | `testCostLivrare_greu_prioritar_lunga`           | Cost suplimentar pentru greutate mare                         |
| I4  | `if (livrare.distanta > 20)`                                                  | Decizie condițională | `testCalculeazaCostLivrare_GreutateMica_DistantaLunga_FaraFor`, `testCalculeazaCostLivrare_MaxPlafon` | Cost suplimentar pentru distanță mare |
| I5  | Buclă `for` pentru adăugare cost suplimentar distanță mare                     | Buclă               | `testCostLivrare_greu_prioritar_lunga`           | Repetarea suplimentului per 10 km peste 20 km                 |
| I6  | `if (prioritar)`                                                              | Decizie prioritate  | `testCalculeazaCostLivrare_Prioritara`           | Aplicare multiplicator prioritar (ex: *1.2)                    |
| I7  | `else` pentru prioritate                                                       | Ramură alternativă  | `testCalculeazaCostLivrare_NonPrioritara`        | Aplicare reducere 5%                                          |
| I8  | `if (cost > 200)`                                                             | Limită superioară   | `testCalculeazaCostLivrare_MaxPlafon`            | Cost limitat la maxim 200                                     |
| I9  | `return cost;`                                                                | Returnare rezultat  | Toate testele de cost                             | Costul final e returnat                                       |
| I10 | `if (cost < 50)`                                                              | Clasificare ieftină | `testClasificare_Ieftina`, `testClasificaLivrare_Ieftina` | Returnează „Ieftina”                                           |
| I11 | `else if (cost <= 150)`                                                       | Clasificare medie   | `testCalculeazaCostLivrare_NonPrioritara`        | Returnează „Standard”                                         |
| I12 | `else` pentru clasificare                                                     | Clasificare scumpă  | `testCalculeazaCostLivrare_MaxPlafon`            | Returnează „Scumpă”                                          |
| I13 | `if (livrare.greutate < 2 && !livrare.prioritar)`                             | Reducere eligibilă  | `testReducere_eligibil`, `testEsteEligibilaReducere_Adevarat` | Returnează `true`                                             |
| I14 | `else` reducere neeligibilă                                                   | Ramură alternativă  | `testReducere_neeligibil_prioritara`, `testEsteEligibilaReducere_Fals` | Returnează `false`                                            |
| I15 | Formula timp estimat livrare                                                  | Calcul timp         | `testEstimeazaTimp_prioritara`, `testEstimeazaTimp_neprioritara` | Calculează numărul de zile                                   |
| I16 | Timp estimat minim 1 zi (`Math.max(...)`)                                     | Protecție minim     | `testEstimeazaTimp_minim1`, `testEstimeazaTimpLivrare_Minim1` | Returnează minim 1 zi                                         |
| I17 | `return timp;` din estimare timp                                              | Returnare timp      | Toate testele de estimare timp                    | Returnează timpul estimat                                    |

</details>








<details>
<summary>🔀 Acoperire la nivel de decizie (ramuri)</summary>

## 🎯 Ce acoperim aici?

Verificăm că fiecare **ramură** din structura de control (`if`/`else`, `throw`, etc.) este parcursă cel puțin o dată.

## ✅ Ramuri acoperite

1. `if (greutate <= 0 || distanta <= 0)` – se testează atât ramura **true** (excepție), cât și **false** (execuție normală)
2. `if (prioritara)` – ambele ramuri:
   - `true` → costul se dublează
   - `false` → costul rămâne neschimbat
3. `if (greutate < 2 && !prioritara)` – reducere se aplică doar dacă:
   - greutate < 2 (**true**)
   - prioritara == false (**true**)
4. `if (cost > 200)` – testăm atât plafonarea, cât și lipsa ei

## 🧪 Date de test relevante

| Test        | Ramură testată                          |
|-------------|------------------------------------------|
| greutate = 0 | aruncă excepție (`if` true)             |
| prioritara = true | dublează costul (`if (prioritara)`) |
| greutate = 1.5, prioritara = false | aplică reducere  |
| cost > 200  | plafonare la 200                         |

</details>

<details>
<summary>✅ Tabel pentru acoperirea deciziilor (ramuri)</summary>

| ID  | Decizie testată                                    | Tip logică         | Clase acoperite             | Exemplu test                 | Rezultat așteptat              |
|-----|----------------------------------------------------|---------------------|------------------------------|------------------------------|-------------------------------|
| D1  | Aruncă excepție dacă greutate sau distanță invalidă| if (g <= 0 || d <= 0)| C₁, C₂                       | testGreutateZero()           | Excepție aruncată             |
| D2  | Cost suplimentar dacă g > 10 și d > 20             | if în `for`         | C₃, C₄                       | testDistantaSiGreutateMare() | Cost crescut                  |
| D3  | Nu intră în supliment dacă d ≤ 20                  | ramură else         | C₆, C₇, C₈                   | testDistantaMaiMicaDe20()    | Cost neschimbat               |
| D4  | Aplică +20% dacă prioritar                         | if (prioritara)     | C₃, C₅, C₇, C₉               | testLivrarePrioritara()      | Cost cu 20% mai mare          |
| D5  | Aplică -5% dacă neprioritar                        | else                | C₄, C₆, C₈, C₁₀              | testLivrareNonPrioritara()   | Cost cu 5% mai mic            |
| D6  | Clasificare „Ieftină”                              | decizie clasificare | —                            | testCostLivrareIeftina()     | Etichetă: Ieftină             |

</details>



<details>
<summary>🔍 Acoperire la nivel de condiție (condiții atomice)</summary>

## 🧠 Ce este acoperirea pe condiții?

Verificăm că fiecare **condiție individuală** (ex: `greutate <= 0`, `distanta <= 0`, `prioritara == true`) influențează comportamentul codului în ambele direcții (adevărat/fals), indiferent de rezultatul întregii expresii compuse.

## ✅ Condiții testate individual

### 1. `greutate <= 0 || distanta <= 0`
- Test `greutate = 0, distanta = 10` → prima condiție **adevărată**
- Test `greutate = 2, distanta = 0` → a doua condiție **adevărată**
- Test `greutate = 2, distanta = 10` → ambele **false**

### 2. `prioritara`
- Test `prioritara = true` → cost se dublează
- Test `prioritara = false` → cost rămâne nemodificat

### 3. `greutate < 2 && !prioritara`
- Test `greutate = 1.5, prioritara = false` → ambele **adevărate**
- Test `greutate = 3.0, prioritara = false` → prima condiție **falsă**
- Test `greutate = 1.5, prioritara = true` → a doua condiție **falsă**

## ✅ Rezultate

Toate condițiile au fost testate cu valori care le fac atât **adevărate**, cât și **false**, acoperind complet comportamentul funcției.

</details>

<details>
<summary>✅ Tabel pentru acoperirea condițiilor (condiții atomice)</summary>

| ID  | Condiție testată        | Tip condiție        | Clasă echivalență | Exemplu test         | Rezultat așteptat                         |
|-----|--------------------------|----------------------|--------------------|----------------------|-------------------------------------------|
| C1  | `greutate <= 0`         | validare/negativă    | G₃                | (0, 10, false)       | Excepție: „Greutatea și distanța…”       |
| C2  | `distanta <= 0`         | validare/negativă    | D₃                | (5, 0, false)        | Excepție: „Greutatea și distanța…”       |
| C3  | `greutate > 10`         | limită pozitivă      | G₁                | (12, 15, false)      | Cost suplimentar                          |
| C4  | `distanta > 20`         | limită pozitivă      | D₁                | (5, 25, false)       | Cost suplimentar                          |
| C5  | `prioritar == true`     | bifurcare            | P₁                | (8, 30, true)        | Cost +20%                                 |
| C6  | `prioritar == false`    | bifurcare            | P₂                | (8, 30, false)       | Cost -5%                                  |

</details>

