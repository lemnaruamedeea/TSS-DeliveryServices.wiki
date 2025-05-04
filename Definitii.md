# Testarea Unitară în dezvoltarea software

Testarea unitară este o practică fundamentală în dezvoltarea modernă de software, asigurând corectitudinea, fiabilitatea și mentenabilitatea codului.

## Avantaje
- **Detectarea timpurie a erorilor** – Prinde bug-uri devreme și reduce costurile de remediere.
- **Încredere în cod** – Permite refactorizarea în siguranță.
- **Calitate crescută a codului** – Încurajează un cod curat, modular și bine structurat.
- **Documentație activă** – Testele oferă o înțelegere clară a comportamentului codului.

## Principii-cheie în Testarea Unitară
- **Izolare** – Codul testat trebuie separat de dependențe externe.
- **Independență** – Testele nu trebuie să depindă unele de altele.
- **Execuție rapidă** – Testele trebuie să ruleze rapid pentru a susține dezvoltarea agilă.

## Bune Practici
- **Acoperire bună a codului** – Teste pentru cazuri critice și de margine.
- **Claritate** – Nume explicite și organizare logică a testelor.
- **Mentenabilitate** – Testele trebuie refactorizate odată cu codul.
- **Integrare continuă (CI)** – Automatizarea rulării testelor la fiecare commit.

## Tipuri de testare

1. **Testare unitară**: Testarea individuală a unei metode sau clase pentru a verifica funcționalitatea acestora în izolare.
2. **Testare de integrare**: Verificarea modului în care mai multe componente ale aplicației funcționează împreună.
3. **Testare funcțională**: Verificarea respectării cerințelor funcționale ale aplicației.
4. **Testare automatizată**: Teste scrise în cod care se pot rula automat pentru a verifica aplicația rapid și frecvent.

## Operator de Mutație

Un **operator de mutație** creează mutanți prin modificarea programului, incluzând:
- Înlocuirea, adăugarea sau ștergerea unor operanzi
- Ștergerea unor instrucțiuni

Mutanții trebuie să fie validați sintactic.

### Operatorii de Mutație în Java
- **Traditional Mutation Operators**: Aplicați la nivel de metodă.
- **Class Mutation Operator**: Specifice paradigmei orientate pe obiect, incluzând:
  - **Încapsularea**
  - **Moștenirea**
  - **Polimorfism și dynamic binding**
  - **Suprascrierea metodelor**

##Circuite Independente

Graful de flux de control   - calculeazaCostLivrare
N1: Start
N2: Validare greutate și distanță (if (greutate <= 0 || distanta <= 0))
N3: Aruncare excepție
N4: Inițializare costBaza = 10.0
N5: if (greutate > 5)
N6: costBaza += (greutate - 5) * 2
N7: if (distanta > 20 && greutate > 10)
N8: kmSuplimentari = (distanta - 20)/10
N9: if (kmSuplimentari > 0)
N10: costBaza += kmSuplimentari * 1.5
N11: if (prioritar)
N12: costBaza *= 1.25
N13: else: costBaza *= 0.95
N14: Return Math.min(costBaza, 200)
N15: End

e =muchii = 16
n =noduri= 15     => V(G) = 16 - 15 + 2 = 3

Circuite independente:

N1 → N2(false) → N4 → N5(false) → N7(false) → N11(true) → N12 → N14
N1 → N2(false) → N4 → N5(true) → N6 → N7(true) → N8 → N9(true) → N10 → N11(false) → N13 → N14
N1 → N2(true) → N3


Cauze:
C1: greutate <= 0
C2: distanță <= 0
C3: greutate > 5
C4: distanță > 20
C5: greutate > 10
C6: kmSuplimentari > 0
C7: livrare este prioritară

Efecte:
E1: Excepție IllegalArgumentException
E2: costBaza += (greutate - 5) * 2
E3: costBaza += kmSuplimentari * 1.5
E4: costBaza *= 1.25
E5: costBaza *= 0.95
E6: return min(cost, 200)

| C1 | C2 | C3 | C4 | C5 | C6 | C7 | E1 | E2 | E3 | E4 | E5 | E6 |
| -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
| 1  | 0  | -  | -  | -  | -  | -  | 1  | 0  | 0  | 0  | 0  | 0  |
| 0  | 1  | -  | -  | -  | -  | -  | 1  | 0  | 0  | 0  | 0  | 0  |
| 0  | 0  | 0  | 0  | 0  | 0  | 1  | 0  | 0  | 0  | 1  | 0  | 1  |
| 0  | 0  | 1  | 1  | 1  | 1  | 0  | 0  | 1  | 1  | 0  | 1  | 1  |

Relații:
C1 ∨ C2 ⇒ E1
C3 ⇒ E2
(C4 ∧ C5 ∧ C6) ⇒ E3
C7 ⇒ E4
¬C7 ⇒ E5
→ E6 întotdeauna
![ts](https://github.com/user-attachments/assets/06cbd7bd-b46b-42ff-bb21-3fb3d0595c79)



## Termeni Cheie
- **Fixture**: Set de obiecte/variabile pregătite înainte de testare.
- **Aserțiune (assert)**: Verificarea dacă un rezultat obținut este cel așteptat.
- **Mock / Stub**: Obiecte simulate pentru înlocuirea componentelor externe în testare.
- **CI (Continuous Integration)**: Practica de a rula automat testele la fiecare modificare în cod.

## Bibliografie
- [The Crucial Role of Unit Tests in Software Development (ResearchGate)](https://www.researchgate.net/publication/379508034_The_Crucial_Role_of_Unit_Tests_in_Software_Development)
