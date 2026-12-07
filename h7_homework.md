# h7 SecuDream

## a) SecuDream(tm): the cyber security course of my dreams

### The idea

Every student gets their own copy of the same vulnerable web application on day one. During the course, they turn it from a sieve into something they would dare to put on the internet. Not every session is about the app, because security is also about people, processes and communication.

**The target app, SaunaSlot,** is a fictional booking service for public saunas with a small webshop. It has login, a booking calendar, a shopping cart, a REST API, file upload and an admin panel. Vulnerabilities such as injection, broken access control, price manipulation and secrets in the code are planted on purpose. Each student runs their own instance in an isolated lab, so attacking it is always legal.

### Goals

After the course, the student...

1. can threat model a web application and explain what can go wrong and why
2. can find, exploit and fix common application vulnerabilities, and prove that the fix works
3. understands that security also depends on people, dependencies, infrastructure and logging
4. can act in the first hours of a security incident and write a clear vulnerability report

### Outline

| # | Theme | Role of SaunaSlot |
|---|---|---|
| 1 | Ethics, law and threat modelling | Getting to know the app, mapping the attack surface |
| 2 | OSINT and social engineering | Phishing the SaunaSlot admin |
| 3 | Authentication and sessions | Break it, fix it |
| 4 | Injections and input handling | Break it, fix it |
| 5 | Encryption and key management | Find and protect the app's secrets |
| 6 | Supply chain: dependencies, containers, CI/CD | Harden the build |
| 7 | Logging and detection | Would you notice the attack? |
| 8 | AI as an attacker and a defender | Mostly outside the app |
| 9 | Incident response | Tabletop: SaunaSlot is leaking customer data |
| 10 | Final: attack-defense day | Everyone attacks everyone else's hardened app |

### Exercises

- **Weekly hands-on labs:** break it, fix it, prove the fix. The git history becomes the learning diary.
- **Roleplay:** talking a busy sauna manager into resetting an admin password over the phone.
- **Product manager twist:** mid-course, a rushed new feature arrives with a hidden vulnerability. Who notices before shipping?
- **Bug report writing:** reporting a vulnerability found in a classmate's app, bug bounty style.
- **Tabletop exercise and attack-defense final** (sessions 9 and 10).

**Scoreboard:** an automated scanner checks every student's app weekly. Points for fixed vulnerabilities, minus points if booking or buying stops working. The scanner shows how many issues remain, not which ones.

### How the course helps students succeed

- **Hint ladder:** three hints per vulnerability, from general to specific.
- **Local test:** students can run the same check on their own machine before the weekly scan.
- **Model fix walkthrough:** after each deadline, a good fix is shown and compared to common mistakes. A fixed checkpoint version is published, so nobody gets stuck because of an earlier week.
- **Two levels per fix:** the basic level blocks the attack and is enough to pass. The advanced level removes the whole class of bug and raises the grade.
- **The scoreboard is not the grade:** it motivates, but grading is based on the learning diary and on explaining one's own fixes.

### Models and frameworks

- **OWASP Top 10** as the shared vocabulary for web application risks
- **OWASP ASVS** as the measuring stick for "secure enough", also behind the scoreboard
- **STRIDE** for threat modelling and **MITRE ATT&CK** for describing attacks
- **CVSS** for scoring the severity of reported vulnerabilities
- **Wouldn't-it-be-nice: "Fix Quality Index"**, grading not only whether a vulnerability was fixed, but how well

### Visiting lecturers and special events

- **Bug bounty hunter:** how they would approach an app like SaunaSlot in real life, from reconnaissance to staying inside the program rules and writing a report that gets paid. Real, publicly disclosed cases and what happened after the report.
- **A developer whose application was really breached:** what went wrong and what they would do differently.
- **Visit to the National Cyber Security Centre Finland** and an **excursion to Disobey**, the Finnish hacker conference.

### Rationale

- **One app through the whole course:** at work you rarely build from scratch. You inherit a system with problems and make it better piece by piece. One app also makes the learning cumulative.
- **Booking service with a webshop:** everyone understands what it should do, and it contains what attackers care about: money, personal data and availability.
- **Break it, fix it, prove it:** I learn best when I first see an attack work and then make it stop working.
- **Bug bounty hunter as a visitor:** they live between attacking and responsible reporting, which is the mindset this course tries to build.

### References

- Karvinen, T. 2026: Cyber Security - 2026 late autumn. https://terokarvinen.com/cyber-security/
- OWASP Foundation: OWASP Top Ten. https://owasp.org/www-project-top-ten/
- OWASP Foundation: OWASP Application Security Verification Standard (ASVS). https://owasp.org/www-project-application-security-verification-standard/
- Shostack, A. 2014: Threat Modeling: Designing for Security. Wiley.
- MITRE: MITRE ATT&CK. https://attack.mitre.org/
- FIRST: Common Vulnerability Scoring System (CVSS). https://www.first.org/cvss/
- Traficom: National Cyber Security Centre Finland. https://kyberturvallisuuskeskus.fi/en/
- Disobey: Disobey, the Nordic security event. https://disobey.fi/

**AI assistance disclosure:** Claude assisted with brainstormingthis report. The course concept and key choices are my own.
