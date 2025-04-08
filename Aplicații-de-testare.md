# 📊 Analiză Comparativă: Framework-uri și Tool-uri de Testare în Java

Această analiză evaluează un set de framework-uri și librării de testare, pe baza următorilor factori critici:

- ⚙️ Funcționalitate oferită
- 🧪 Tipul testelor suportate (unitar, integrare, UI, mutation)
- 📈 Metrici & rapoarte generate
- 🔧 Ușurință în integrare
- 📚 Comunitate & documentație
- 📌 Relevanță pentru aplicația de livrări

---

| Tool / Framework | Funcționalitate | Tipuri de Teste | Avantaje Cheie | Limitări Semnificative | Util în Proiectul de Livrări? |
|------------------|------------------|------------------|----------------|-------------------------|------------------------------|
| **JUnit 5** | Executare de teste unitare | ✅ Teste unitare<br>⚠️ Teste de integrare cu extensii | - Standard Java<br>- Integrare IDE<br>- Teste parametrizate<br>- Lifecycle control | - Nu oferă metrici de acoperire<br>- Fără mutation testing | ✅ Da. Teste de bază pentru `ServiciuLivrare` |
| **TestNG** | Alternativă la JUnit cu mai mult control | ✅ Teste unitare<br>✅ Integrare<br>✅ Teste paralelizate | - Grupare & prioritizare<br>- Suport pentru suite XML | - Comunitate mai mică<br>- Nu este default în Java 11+ | ⚠️ Opțional. Alternativă la JUnit |
| **PIT** | Mutation testing | ✅ Mutation testing | - Detectează lipsuri logice în teste<br>- Vizualizare mutanți supraviețuitori<br>- Integrare Maven/Gradle | - Timp de execuție mare<br>- Poate da falsuri cu mutanți echivalenți | ✅ Da. Folosit pentru evaluarea testelor scrise |
| **JaCoCo** | Acoperire cod | ✅ Code coverage<br>⚠️ Linia, ramură, clasă | - Rapoarte HTML detaliate<br>- Integrare în CI pipelines | - Nu analizează calitatea testelor<br>- Nu evidențiază zone neacoperite logic | ✅ Da. Măsurare acoperire pentru testele noastre |
| **Mockito** | Mocking & testare izolată | ✅ Unit testing cu dependențe | - Ușor de folosit<br>- Stabilește comportamentul dependențelor externe | - Poate ascunde lipsuri logice<br>- Necesită design clar pentru a fi eficient | ⚠️ Util dacă vom introduce clase dependente (ex: `NotificatorLivrare`) |
| **Selenium** | Testare UI (automatizare) | ❌ Nu pentru teste unitare<br>✅ Teste E2E | - Testează flow real în browser<br>- Suportă multiple platforme | - Nu e relevant pentru testare logică<br>- Fragilitate mare la schimbări UI | ❌ Nu. Aplicația este back-end logic |
| **AssertJ** | Asserții fluente | ✅ Unit testing | - Cod mai expresiv<br>- Ușor de citit pentru testare comportamentală | - Doar assertions, fără execuție sau mocking | ✅ Da. Crește claritatea în testele JUnit |
| **Spock** (Groovy) | BDD + testare data-driven | ✅ Specificații<br>✅ Teste unitare/integration | - Sintaxă BDD<br>- Teste cu tabele de date<br>- Puternic pentru cazuri complexe | - Necesită Groovy<br>- Integrare Java parțială | ⚠️ Doar dacă echipa are experiență cu Groovy |

## Concluzie

Pentru proiectul nostru, am ales:
- **JUnit 5** – pentru testarea de bază
- **PIT** – pentru mutation testing
- **JaCoCo** – pentru raportarea acoperirii codului

Această combinație asigură atât funcționalitate, cât și calitate în procesul de testare unitară.
