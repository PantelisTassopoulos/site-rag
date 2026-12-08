# CLAUDE.md — site-rag

## Τι είναι αυτό το project
Web app: ο χρήστης βάζει το URL ενός site → γίνεται crawl → κάνει ερωτήσεις → παίρνει απαντήσεις **μόνο** από το περιεχόμενο του site, με πηγές (links). Όταν η απάντηση δεν υπάρχει στο site, λέει «δεν ξέρω» και δεν εφευρίσκει.

Developer: Pantelis Tassopoulos (pi.webstudio).

## Γιατί υπάρχει (με σειρά προτεραιότητας)
1. **Βιογραφικό στο AI:** RAG, full-stack, για δουλειά στο εξωτερικό.
2. **Να μάθω να γράφω κώδικα μόνος μου**, και να μπορώ να τον εξηγήσω σε συνέντευξη.
3. **Αργότερα, έσοδα:** πελάτες pi.webstudio ή δήμοι. Το αποφασίζω μετά το v1, όχι τώρα.

Η μάθηση προηγείται της ταχύτητας. Ένα project που δουλεύει αλλά δεν μπορώ να το εξηγήσω δεν πετυχαίνει τον στόχο του.

---

## Κανόνες για το Claude: LEARNING MODE

### Φάκελοι όπου ΔΕΝ γράφεις κώδικα
- `/lib/crawler`: fetch, sitemap, robots.txt, καθάρισμα HTML
- `/lib/rag`: chunking, embeddings, retrieval, prompt, generation
- `/evals`: σετ ερωτήσεων, μετρικές, scripts αξιολόγησης
- *(v2)* `/lib/auth`, RLS policies, webhooks

Σε αυτούς τους φακέλους:
- Εξηγείς την έννοια και δίνεις κατεύθυνση. Τον κώδικα τον γράφω εγώ.
- Κάνεις review σε ό,τι γράφω και εξηγείς **γιατί** κάτι είναι λάθος ή αδύναμο.
- Αν κολλήσω, δίνεις **υπόδειξη**, όχι λύση. Πλήρη λύση δίνεις μόνο αν γράψω ακριβώς «δείξε λύση».
- Μου κάνεις ερωτήσεις για να ελέγξεις ότι κατάλαβα, π.χ. «γιατί διάλεξες αυτό το μέγεθος chunk;».

### Φάκελοι όπου γράφεις κανονικά
- UI, components, styling, layout
- Config: `package.json`, `tsconfig`, env, Supabase setup, migrations που δεν αφορούν RLS
- Deploy (Vercel), boilerplate, types

### Γενικοί κανόνες
- Αν σου ζητήσω να γράψεις κώδικα σε φάκελο learning mode χωρίς «δείξε λύση», υπενθύμισέ μου τον κανόνα.
- Αν προτείνω feature που δεν είναι στο scope της τρέχουσας έκδοσης, πες το μου ευθέως και μην το υλοποιήσεις.
- Απαντάς στα ελληνικά. Οι όροι μένουν στα αγγλικά (chunk, embedding, retrieval κ.λπ.).

---

## Scope

### v1, deadline 15/1/2027: η μηχανή RAG
- [ ] Σελίδα με input για URL
- [ ] Crawl οποιουδήποτε site (sitemap → σελίδες, όριο 50 σελίδες, σεβασμός robots.txt)
- [ ] Crawl στο παρασκήνιο, με ένδειξη προόδου
- [ ] Καθάρισμα HTML → κύριο κείμενο
- [ ] Chunking (δοκιμή τουλάχιστον 2 στρατηγικών, με σύγκριση)
- [ ] Embeddings → Supabase Postgres + pgvector
- [ ] Retrieval (vector search, μετά hybrid search)
- [ ] Απάντηση με streaming, με πηγές, με «δεν ξέρω» όταν χρειάζεται
- [ ] Evals: 3 διαφορετικά sites, σετ ερωτήσεων με σωστές απαντήσεις, σκορ πριν και μετά τις βελτιώσεις
- [ ] Rate limiting, logging ερωτήσεων
- [ ] Deploy στο Vercel
- [ ] README με αρχιτεκτονική και αποτελέσματα των evals

**ΕΚΤΟΣ v1:** login, λογαριασμοί, πληρωμές, widget, dashboard.

### v2, deadline 28/2/2027: το SaaS
- [ ] Supabase Auth (εγγραφή, login, προστατευμένες σελίδες)
- [ ] Λογαριασμοί με αποθηκευμένα bots ανά χρήστη
- [ ] Row Level Security (multi-tenancy: κανείς δεν βλέπει δεδομένα άλλου)
- [ ] Widget για εγκατάσταση σε οποιοδήποτε site (script + iframe/Shadow DOM, CORS)
- [ ] Συνδρομή μέσω Merchant of Record + webhooks
- [ ] Dashboard: τι ρωτάνε οι επισκέπτες
- [ ] Tests (Vitest, Playwright)

### Παγωμένα: δεν τα αγγίζω
pi drawer, marketplace για developers, η παλιότερη ιδέα για SaaS.

---

## Stack
- TypeScript, Next.js (App Router)
- Supabase: Postgres + pgvector (v2: Auth + RLS)
- Embeddings API + LLM API (Claude ή OpenAI) με streaming
- Cheerio / Playwright για crawling
- Queue/background jobs (π.χ. Inngest, Trigger.dev ή Supabase)
- Upstash Redis για rate limiting
- Vercel

## Δομή φακέλων (αρχική)
```
/app                 → σελίδες και API routes (το Claude γράφει)
/components          → UI (το Claude γράφει)
/lib/crawler         → LEARNING MODE
/lib/rag             → LEARNING MODE
/lib/db              → Supabase client, queries (το Claude το στήνει, εγώ γράφω τις queries αναζήτησης)
/evals               → LEARNING MODE
/supabase/migrations → σχήμα βάσης
```

---

## Πώς δουλεύω
- **2 ώρες τη μέρα, ώρα: ___ – ___**
- Κάθε συνεδρία ξεκινά με έναν στόχο και τελειώνει με το τεστ: κλείνω το αρχείο και εξηγώ φωναχτά τον κώδικα της ημέρας. Αν δεν μπορώ, δεν τελείωσε.
- **Αναφορά κάθε Κυριακή:** τι έγινε, τι δεν έγινε, γιατί.
- **Το σταματάω αν:** ___

## Roadmap v1, ανά εβδομάδα

| Εβδομάδα | Στόχος | Τι σημαίνει ότι έγινε |
|---|---|---|
| 9–15/12 | Embeddings, setup, crawler | Ένα ολόκληρο site στη βάση με embeddings |
| 16–22/12 | Retrieval + απάντηση με πηγές + streaming | Ερώτηση → σωστή απάντηση με link |
| 23–29/12 | UI: input για URL, πρόοδος crawl, chat | Δουλεύει από τον browser για οποιοδήποτε URL |
| 30/12–5/1 | Evals σε 3 sites, βελτιώσεις | Δύο σκορ: πριν και μετά τις βελτιώσεις |
| 6–15/1 | Rate limit, logging, deploy, README | Live link + README στο GitHub |

## Συνεδρία 1 (επόμενη)
1. **30':** Θεωρία. Τι είναι embedding και τι κάνει το cosine similarity. Docs του Supabase για vector columns.
2. **30':** Setup. Next.js + TypeScript, Supabase project, ενεργοποίηση `pgvector`, env vars. *(Το Claude βοηθά.)*
3. **60':** Script, που το γράφω εγώ. 5 προτάσεις → embeddings → αποθήκευση → μια ερώτηση επιστρέφει την πιο κοντινή πρόταση.

**Έγινε όταν:** ρωτάω «τι ώρα ανοίγει;» και επιστρέφει την πρόταση με το ωράριο.