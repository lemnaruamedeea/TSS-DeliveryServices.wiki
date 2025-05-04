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




## Termeni Cheie
- **Fixture**: Set de obiecte/variabile pregătite înainte de testare.
- **Aserțiune (assert)**: Verificarea dacă un rezultat obținut este cel așteptat.
- **Mock / Stub**: Obiecte simulate pentru înlocuirea componentelor externe în testare.
- **CI (Continuous Integration)**: Practica de a rula automat testele la fiecare modificare în cod.

## Bibliografie
- [The Crucial Role of Unit Tests in Software Development (ResearchGate)](https://www.researchgate.net/publication/379508034_The_Crucial_Role_of_Unit_Tests_in_Software_Development)
