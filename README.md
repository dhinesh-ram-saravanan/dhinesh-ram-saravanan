<p align="center"><a href="https://www.linkedin.com/in/dhinesh-ram-saravanan-1634b91ab"><img src="assets/card.svg" width="100%" align="top" alt="Wondering if AI or a system could do that job for you? It probably can. Dhinesh Ram Saravanan: I build AI agents, voice agents, automations and business apps that real businesses run on every day. Open to freelance work."></a><a href="https://www.linkedin.com/in/dhinesh-ram-saravanan-1634b91ab"><img src="assets/dock-linkedin.svg" width="99.95%" align="top" alt="Connect on LinkedIn"></a></p>

<img src="assets/hook-1.svg" width="100%" alt="Your whole business in one system. Live in weeks. Custom systems and AI agents, built end to end by one person. 16 days: dental clinic, live. 3 weeks: tannery billing, live.">

<a href="#in-production"><img src="assets/now.svg" width="100%" alt="Where my clients are now. Dental clinic: run the clinic from numbers, not memory. Leather tannery: see who owes you, and chase it in a tap. Food factory: every pallet accounted for, to the door. Estate, farm and dryer: sell when the market is right."></a>

<img src="assets/agents.svg" width="100%" alt="AI agents, built into the same system. Fulfilment agent: finds the few meals holding up the most customer boxes and tells the team what to make next. Planning agent, in trial: runs the planning engine and asks a manager to approve the plan in Slack.">

<a href="https://www.linkedin.com/in/dhinesh-ram-saravanan-1634b91ab"><img src="assets/omnio.svg" width="100%" alt="Omnio, in development: an AI voice agent that answers your phone and takes the booking when reception is busy or closed. A prototype."></a>

<a href="https://dhinesh-ram-saravanan.github.io/srn-prototype/"><img src="assets/srn.svg" width="100%" alt="Websites that get found, and get remembered. SRN Automobiles, a car service centre in Chennai, built for local search with an animated brand intro. Live prototype. Also: digital marketing."></a>

## In production

### Venus Tanners · job work and billing for a leather tannery in Chennai

<img src="assets/flow-venus.svg" alt="Material in, job register, priced from the client's own rates, invoice locked once issued, payment and balance." width="100%">

- Replaced Excel and Tally with one web and Android app, **live in about 3 weeks** and now in use.
- Every job is priced from that client's own rates, and the invoice, payment and balance follow.
- Managers enter work but can never see rates, invoices or payments. **The database enforces this**, not the screen.
- Next.js, Supabase (Postgres, row-level security), all billing logic in Postgres functions, 83 automated tests.

### Dental clinic system · Pari Dental Hospital, Chennai

<a href="https://pari-dental-demo.vercel.app"><img src="assets/pari-front-desk.jpg" alt="Front desk screen of the dental clinic system: today's queue, patients waiting to pay, pending dues." width="100%"></a>

- Replaced paper registers and case sheets with QR check-in, a live queue, calendar, tooth chart, prescriptions, lab work, billing, stock and reports.
- **Live at the clinic 16 days after the first line of code**, with 260 automated tests.
- Reception and doctor screens stay in sync in real time.
- React, Supabase, Playwright. [Try the demo →](https://pari-dental-demo.vercel.app) (sample data)

### Outbound · warehouse dispatch for a UK meal-prep business

<img src="assets/flow-outbound.svg" alt="Meal counts, pallets, labels, trailer loading with every pallet logged, shipping notice sent automatically." width="100%">

- Takes the day's meals from count to pallet, label, loaded trailer and an automatic shipping notice.
- Found and fixed hidden data loss: the team could see **6% of pallet loads in the logs. Now they see 100%.**
- Built and maintained alone: 230+ commits. React, Supabase (Postgres), Vercel.

### Production planning engine

<img src="assets/flow-planning.svg" alt="Demand for the week, rules for capacity and shelf life, HiGHS optimiser, plan by line, shift and quantity, manager approves versioned plans." width="100%">

- Plans a full week of food production: what to make, how much, on which line and in which shift.
- Solved as an optimisation problem with the HiGHS solver. It weighs line and shift capacity, shelf life, allergen rules, trailer deadlines and changeover cost.
- A manager approves every plan. Plans are versioned, and Slack alerts and a planner bot collect end-of-shift updates.
- TypeScript, Next.js, Supabase, HiGHS.

## Live systems

### Farm ERP · estate, farm and dryer

<a href="https://chinram-demo.vercel.app"><img src="assets/chinram-01-home-owner-light-en.jpg" alt="Owner home screen: net profit, weather, estate spend and earnings, dry stock, cardamom auction price." width="48%"></a> <a href="https://chinram-demo.vercel.app"><img src="assets/chinram-02b-home-farm-manager-light-ta.jpg" alt="Farm manager screen in Tamil: milk sales, expenses, recent entries." width="48%"></a>

One phone app for three businesses: attendance, wages, harvest, stock, dryer jobs, sales and profit for each. Every role has its own view, in **English and Tamil**, with live cardamom and pepper auction prices and spraying advice from the weather. Passed **all 19** of the owner's test scenarios.

[Open it →](https://chinram-demo.vercel.app)

## How I build for production

- **Money maths lives in the database**, in Postgres functions, never in the browser.
- **Each role sees only its own data**, enforced with row-level security.
- **Billing records are locked** and change only through set database functions.
- **Tested like it's live**: unit tests, end-to-end browser tests, and a run through every role before launch.
- **Phone-first** for people on the shop floor, in their own language.

## Working with me

1. Tell me what is slow, manual or losing you money.
2. I reply with a clear plan, a fixed price and a date.
3. You see a working version early, and we improve it together.
4. I hand over with simple instructions, and **you own the code, the data and the accounts**.

<p>
  <img src="https://skillicons.dev/icons?i=ts,react,nextjs,supabase,postgres,python,vercel,docker" alt="TypeScript, React, Next.js, Supabase, PostgreSQL, Python, Vercel, Docker">
</p>

Also: n8n, Claude and OpenAI APIs, Make, Zapier, MySQL, Playwright.

<details>
<summary><b>Background</b></summary>
<ul>
<li>MSc Artificial Intelligence (Merit), Royal Holloway, University of London</li>
<li>BE Electrical, Electronics and Communications Engineering, First Class with Distinction</li>
<li>Databricks: Generative AI Fundamentals. Docker Foundations Professional Certificate.</li>
<li>Earlier machine learning work: <a href="https://github.com/dhinesh2728/Credit-Card-Fraud-Detection">credit card fraud detection</a>, <a href="https://github.com/dhinesh2728/Detection-of-COVID-19-from-Cough-Sounds">COVID-19 from cough sounds</a>, <a href="https://github.com/dhinesh2728/Breast-Cancer-Detection-Using-Machine-Learning">breast cancer detection</a>, <a href="https://github.com/dhinesh2728/Detection-of-Change-Points-in-Data-Stream">change points in data streams</a></li>
</ul>
</details>

---

**Have something slow, manual or losing you money?** Send me two lines about it. I'll tell you honestly whether it can be done, how I'd do it and how long it would take.

<a href="https://www.linkedin.com/in/dhinesh-ram-saravanan-1634b91ab"><img src="https://img.shields.io/badge/Message_me-LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="Message me on LinkedIn"></a>
