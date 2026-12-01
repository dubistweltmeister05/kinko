[[RhyGen]]
I looked at where the established players have deployed, what has changed in India this year, and where you could find 3–5 logging sites around Pune. Some of the findings affect how you should frame the pitch, so those come first.

## Where Aggreko, EBOSS and others have deployed

**Aggreko** works mostly in construction, events and oil & gas.
- **Tower cranes:** With Sir Robert McAlpine in the UK, five live tower cranes powered by smaller generators plus BESS cut fuel and emissions by 85% overall, and by 93% on one crane.
- **Remote camp:** On a remote US site, a 300 kW Tier 4 generator with a 250 kW / 575 kWh battery powered 15 office trailers, 15 living units and a fuel depot, and the generator ran only about a quarter of the time.
- **Small site:** A customer that had run a generator 24/7 moved to a 30 kVA battery with the generator running 2–5 hours a day. Fuel spend dropped from over $9,000 to $2,400 a month, and maintenance stretched from every two weeks to every nine.
- **Fleet claim:** 40–50% average fuel reduction, up to 90% in specific applications.

**EBOSS** is now sold by ANA.
- **Field test:** In a year-long test with DPR Construction, EBOSS cut generator runtime by 91% and fuel by 83%. A separate generator plus BESS managed 65%, and a competing hybrid only 14%.
- **Film and TV:** Up to 93% fuel reduction, on the very low load profiles typical of lighting and set operations.

**Ampd Energy** (Hong Kong) built its business almost entirely on construction cranes, with over 130 units live across sites in Hong Kong, Singapore and Australia. The Hong Kong utility CLP's guideline says the ideal loads are intermittent, high-current equipment such as hoists, tower cranes, welders, desanders and bar benders; a tower crane draws little power most of the time.

**Drilling rigs** sit at the other end. On a land rig, 30 days of logged data showed about 12% fuel reduction from rule-based generator scheduling plus BESS. Industry analyses cite up to 26% lower operating costs for hybrid land rigs.

What this means for you:
- **The 80–95% figures come from switching the engine off at idle-dominated sites, not from better BSFC.** Your series design (35 kVA engine near 75% load, ~30 kWh pack) mainly captures the BSFC gain. That gain is real but smaller. At a 28 kW average, the pack holds well under an hour of usable energy, so long engine-off periods aren't available. For each logged site, simulate both "always-on downsized DG" and "start-stop", because very low-average sites may need a different battery/DG ratio.
- **Control strategy matters as much as hardware.** The 83% vs 14% gap in the DPR test was between two hybrids.
- **The drilling-rig numbers are the right benchmark for factory loads.** Factories are high-average loads, so expect results closer to 12–26% than to the crane numbers.

## India context for your pitch

- **Kirloskar confirms your thesis, and it's a competitor.** KOEL's IoT data from over 60,000 gensets shows 90% run below the efficient load threshold for most of their running time. Its product response is Optiprime: twin engines with intelligent load sharing, ranging from 117 kVA to 16,000 kVA. That is the "2-engine concept" from your notes, already productized. Your 100 kVA class sits below its floor.
- **Battery hybrids have started arriving in India:**
  - Belding India launched a hybrid BESS at India Energy Storage Week 2026 in Pune, claiming 40–80% diesel reduction.
  - Cummins India showcased BESS and dual-fuel kits at bauma CONEXPO India 2026.
  - Aggreko India has a depot in Pune and rents BESS from 45 kVA to 1 MW.
  - Your likely differentiators are the series architecture (the DG never sees load PF or harmonics), the capex saved by a downsized DG, and price.
- **Diesel just got more expensive.** IOCL raised industrial diesel prices by over 25% from March 20, 2026, citing the West Asia conflict. Retail petrol and diesel then saw their first increase in more than four years. This is your strongest opening line in sales conversations this year.
- **NCR has a regulatory hook.** DG sets of 41–799 kW must run with RECD or dual fuel, but this doesn't apply to sets meeting the emission norms notified on 3 November 2022, i.e. CPCB IV+. In NCR, a hybrid built on a new CPCB IV+ engine is therefore a compliant replacement for an old oversized DG.
- **Whoever pays for fuel is your buyer.** Many rental contracts use a fixed hire charge with the actual fuel cost reimbursed separately, so the rental company gains nothing from fuel savings. Either sell to the party that pays the diesel bill, or offer rental partners fuel-inclusive per-kWh pricing.

## Other Indian applications

**Strong fit** (high peak-to-average, long DG hours):
- **Highway, expressway and metro project sites.** Batching plants, crushers, workshops, labour camps and tunnelling are often remote and on DG for years. Mixer and crusher motor starts create sharp peaks.
- **Construction sites with undersized temporary grid connections.**
  - Maharashtra filings show small construction supplies, e.g. 45 kW MSEDCL demand with a 62.5 kVA DG as backup.
  - CLP describes using BESS to turn a small temporary supply into a "power amplifier" for cranes and hoists.
  - This suits your PCS plus battery with very little DG runtime.
- **Film and TV production.** Mumbai shoots use generator vans, and BMC requires separate permission for DG sets and power vans on sets. This is one of the best-performing segments globally.
- **Events, weddings and festivals.** Lawns, pandals and concerts have a low average load with sound, lighting and kitchen spikes. You'd need a trailer-mounted product.
- **Quick-commerce dark stores.** Fuel constraints in parts of Gujarat and UP have been affecting generator-dependent dark stores. Find out why they're on DG. Compressor cycling gives moderate peaks, and one multi-site customer could scale fast.
- **MSME clusters beyond NCR:** Chakan, Bhosari, and Aurangabad's Waluj/Chikalthana.

**Worth testing:**
- **Dairy chilling centres.** A 2017 report said BMCs typically ran on gensets about half the time, and cooling costs about 10–12 paise/litre on grid versus 120–140 paise on DG. Solar chillers are spreading at village level, so target larger centres instead.
- **Agri pack-houses and cold rooms.** Examples are Nashik grape pre-cooling and ripening chambers. These are seasonal, with compressor-start peaks.
- **Poultry sheds and hatcheries.** Ventilation must run continuously, and fan staging creates moderate variation.
- **Quarries and crushers.** Large DOL motor starts suit the battery, but many are grid-connected, so screen for DG hours first.
- **Shrimp farms.** Andhra Pradesh grows over 80% of India's vannamei shrimp, and farms burn 3–4 litres of diesel per hectare per day on aerators. Aerator load is flat, though, so this is a right-sizing opportunity rather than peak shaving.
- **Hill-station resorts** (Lonavala, Mahabaleshwar) with long monsoon outages.

**Bigger systems, longer sales cycles:** workover and drilling rigs (ONGC, Cairn), port cranes (JNPA), defence and BRO remote posts (iDEX route), and island grids.

**Skip:** hospitals, offices, malls and data centres, where the DG is pure standby.

## Pilot sites around Pune

**Screening criteria:**
- DG of 62.5–125 kVA running at least 6–8 hours a day.
- Average load of 20–35 kW, with peaks under about 90 kVA.
- At least 9–12 months of remaining site tenure.
- The owner pays for fuel.

**Two filters specific to your architecture:**
- **Prefer prime-power sites with no grid** for the first pilot. That sidesteps the ATS, sync and islanding questions still open in your notes.
- **Log per-phase and neutral currents.** Labour camps and site offices are heavily single-phase, and your PCS vendor said their 3-leg unit only tolerates mild unbalance.

**Candidate sites:**

1. **Pune Ring Road packages (best match).**
   - The 69 km western section has five packages and was about 30% complete in September 2026.
   - In the east, Megha Engineering, PNC Infratech and Roadway Solutions hold packages E1–E4, and the remaining packages were expected to start construction in October 2026. G R Infraprojects was L1 for E6.
   - Newly mobilizing packages are setting up camp, workshop and plant power right now.
   - Contact the package project manager and the P&M or electrical in-charge on site; they control DG decisions and the fuel budget. MSRDC is useful for introductions but isn't the buyer.

2. **Tower-crane sites on the PMRDA fringe** (Hinjewadi Phase 3, Wagholi, Talegaon, Moshi).
   - Mine environmental clearance filings and MPCB consents for projects that declare DG power during construction, e.g. one listing a single 120 kVA DG for the construction phase.
   - Many Pune consents say the DG may operate only during power failures, so filter for sites with no temporary connection or an undersized one.
   - Contacts: CREDAI Pune Metro, developers' MEP and project heads, and tower crane rental firms.

3. **Chakan or Bhosari MIDC SMEs.**
   - Chakan has about 7,800 industries in the industrial estate, with frequent power cuts that often come without notice.
   - In July 2026, power to the Pimpri-Chakan MIDC area was shut for repairs and stayed off for over 36 hours. Bhosari has had outages several times a week for years.
   - Contacts: the Federation of Chakan Industries (CEO Dileep Batwal) and MCCIA.
   - Check DG hour meters before you deploy a logger. These are grid-tied sites, so they're better for validating the grid-plus-DG case later than for the first pilot.

4. **A dairy chilling centre.** Options include Parag (Manchar), Katraj Dairy's centres, Chitale, or Gokul, which collects about 1.7 million litres a day. Ask the procurement head at HQ which centres have the highest diesel spend.

5. **An event lawn or banquet venue** that runs its DG for every event because its sanctioned load is low. Wedding season lets you log many events quickly.

**Stretch option: Nashik Kumbh.** It formally began on October 31, 2026 and runs until July 24, 2028. About 70% of 35 major road and bridge works are pending against a March 2027 deadline, so expect a lot of DG-powered rush construction now and tent-city power around the first Amrit Snan on July 29, 2027.

**Lead sources:**
- **Genset OEMs and dealers.** Cummins India and KOEL are both headquartered in Pune. Their remote-monitoring fleets already hold load profiles, and dealers know which customers rack up run hours.
- **Rental firms.** Sudhir Power is adding hybrid and gas gensets. Mid-size local Pune rental firms are the likeliest to co-host a pilot.
- **Diesel delivery companies.** Pune-based doorstep suppliers such as Repos Energy know exactly who burns the most diesel.
- **Prayas Energy Group (Pune)** for feeder-level outage data.

**How to approach them:**
- **Lead with a free 2–4 week "DG fuel and sizing audit."** The report shows their load profile, time spent below 30% load (wet stacking), fuel cost per kWh, and the right DG size. It's a low ask for them, and it gets you the data.
- **Ask up front for:**
  - DG make, kVA, age and governor type (this matters for your SCU)
  - monthly diesel purchases
  - hour-meter history
  - remaining site tenure
- **Take the risk out of the pilot itself:**
  - No capex for the host.
  - Keep the existing DG on an automatic bypass so the site never loses power.
  - Measure baseline fuel per kWh before switching over.
  - Get paid as a share of the measured savings.

For logging, I'd pick one Ring Road site, one PMRDA crane site, one Chakan/Bhosari SME, and either the dairy or the event venue. That covers off-grid construction, grid-limited construction, grid-plus-DG industry and a commercial load. My guess is that a Ring Road camp or plant wins the pilot on integration risk, since it's off-grid, long-tenure and has the decision-maker on site, but let the data decide.

I can also make this a doc you can edit here, share, or download as Word or PDF, if you'd like.