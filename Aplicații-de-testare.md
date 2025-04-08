# Aplicații Similare pentru Testare Unitară în Java

| Aplicație / Tool       | Avantaje                                                                 | Dezavantaje                                                            |
|------------------------|---------------------------------------------------------------------------|------------------------------------------------------------------------|
| **JUnit 5**            | ✅ Standard în Java<br>✅ Ușor de învățat și integrat<br>✅ Suportă teste parametrizate și lifecycle hooks | ❌ Nu oferă rapoarte de acoperire cod<br>❌ Nu face mutation testing    |
| **TestNG**             | ✅ Suportă paralelizare<br>✅ Configurare flexibilă a testelor (grupuri, priorități) | ❌ Comunitate mai mică<br>❌ Sintaxă ușor diferită față de JUnit       |
| **PIT (Mutation Testing)** | ✅ Detectează lipsuri în teste<br>✅ Generează mutanți automat<br>✅ Rapoarte detaliate | ❌ Build mai lent<br>❌ Dificultăți în identificarea mutanților echivalenți |
| **JaCoCo**             | ✅ Rapoarte grafice de acoperire cod<br>✅ Integrare ușoară cu Maven/Gradle | ❌ Nu oferă insight-uri despre calitatea testelor                     |
| **Mockito**            | ✅ Ideal pentru mock-uri<br>✅ Integrare bună cu JUnit/TestNG             | ❌ Poate masca probleme reale dacă e folosit excesiv                  |
| **Selenium (cu Java)** | ✅ Automatizare end-to-end<br>✅ Simulează acțiuni reale în browser       | ❌ Nu este pentru testare unitară<br>❌ Testele sunt lente și fragile  |
| **AssertJ**            | ✅ Asserții fluente și clare<br>✅ Ușor de citit și înțeles               | ❌ Este doar o librărie de assertions, nu framework complet           |
| **Spock (Groovy)**     | ✅ Sintaxă expresivă<br>✅ Suport pentru teste parametrizate și mocking    | ❌ Necesită cunoștințe de Groovy<br>❌ Nu este Java pur                |


## Concluzie

Pentru proiectul nostru, am ales:
- **JUnit 5** – pentru testarea de bază
- **PIT** – pentru mutation testing
- **JaCoCo** – pentru raportarea acoperirii codului

Această combinație asigură atât funcționalitate, cât și calitate în procesul de testare unitară.
