
# System Architecture Overview

Tämä järjestelmä on jaettu neljään kerrokseen, jotka varmistavat sen skaalautuvuuden ja ylläpidettävyyden. Järjestelmän eri kerrokset tekevät prosessista modulaarisen ja helpon laajentaa tarpeen mukaan.

## 1. **Ingestion Layer (ingest_to_vector_db.py)**
- **Tarkoitus:** Käsittelee datan elinkaaren raakamuodoista (ClickUp, PDF, Wiki) aina prosessointiputkeen saakka.
- **Suunnittelupäätös:** Rakennettu modulaarisilla liitännöillä, jotka mahdollistavat helpon integroinnin yrityksen ITSM-työkaluihin.

## 2. **AI & Transformation Layer (embeddings_generator.py)**
- **Tarkoitus:** Muuntaa luonnollisen kielen 1536-ulotteisiksi vektoreiksi, jotta se voidaan tallentaa ja käsitellä vektoritietokannassa.
- **Compliance-ominaisuus:** Sisältää validointipisteet, jotka varmistavat datan eheyden ennen sen tallentamista.

## 3. **Storage Layer (vector_store.py & vector_db_init.py)**
- **Tarkoitus:** Hallitsee pysyvän vektoritietokannan, joka tallentaa muunnetut datat.
- **Infrastruktuuri:** Suunniteltu "Idempotent Initialization" -mallilla, joka tekee siitä soveltuvan CI/CD-käyttöön.

## 4. **Governance Layer (GitHub Actions)**
- **Tarkoitus:** Automaattinen validointi dokumentaation standardeille ja koodin laadulle.

---

# Compliance & Security Features

Tämä järjestelmä on rakennettu **Security by Design** -periaatteiden mukaan ja täyttää tiukat tietoturvavaatimukset:

- **Data Isolation:** Vektoritietokanta on irrotettu logiikasta, mikä mahdollistaa helpon salauksen levossa ja parantaa turvallisuutta.
- **Audit Trails:** Kaikki sisäänkäyntitapahtumat tallennetaan metadatan kanssa (ISO-tunnisteet, versiointi, aikaleimat), mikä takaa jäljitettävyyden.
- **Environment Safety:** Käytetään `.env`-abstraktiota estämään salaisuuksien ja henkilökohtaisten tietojen (PII) vuotaminen ympäristömuuttujista.

---

# Roadmap & Scalability

Järjestelmän kehitys etenee vaiheittain:

- **Vaihe 1 (Nykyinen):** Paikallinen vektoritietokannan PoC (Proof of Concept) Python-pohjaisella sisäänkäynnillä.
- **Vaihe 2:** Suora API-integraatio ClickUpin ja Jira Service Managementin kanssa, mikä tuo lisää skaalautuvuutta.
- **Vaihe 3:** Reaaliaikainen compliance-valvonta AI-agenttien avulla, jotka tunnistavat vanhentuneen ja epäyhtenäisen dokumentaation.

---





