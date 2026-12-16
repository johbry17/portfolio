I now have everything I need. This took real time because the depth required it — the repositories tell a materially different story from their short descriptions, and the draft materials have specific structural issues worth addressing. Let me give you the full review.

---

# Portfolio Strategy & Information Architecture Review

---

## 1. Executive Diagnosis

### Strongest assets

**The writing quality is the portfolio's competitive advantage.** It's specific, honest, and human throughout. The blockquotes on project pages — "I grew up in Vermont, where rivers occasionally jumped their banks" — are more persuasive than any technical specification. The About copy ("I read data like a scientist and a room like a bartender") is genuinely memorable. This voice should be protected in every format and not homogenized.

**The analytical substance is real and deepening.** Floodlines and Capital Crashpad are not portfolio exercises — they're publishable analytical work with defensible methodology, documented limitations, and real findings. Trade Winds & Headwinds, Tico-nomics, and Island Time Interrupted hold up as serious pieces. Walk to Mordor and Waypoints demonstrate something harder to fake: genuine investment in what you're doing. The incoming projects, particularly *Life Was Better Back When Things Were Worse* and *The Invisible River*, represent a substantial step up in scope.

**The domain positioning is genuinely differentiated.** International development + environmental policy + geospatial analysis + data analytics is not a common combination. Someone who can analyze USAID funding flows, map Vermont flood risk, and understand USVI tourism economics at the same time is not interchangeable with a generic data analyst. The portfolio's challenge is ensuring that combination reads as an *asset*, not as evidence of indecision.

---

### Organizational weaknesses

**The CV lacks an experience entry for independent analytical work.** The LinkedIn draft has "Independent Data Analyst, Self-employed, Oct 2023–Present" as a full experience entry. The CV does not. The CV has a Projects section, which is good — but someone reading a traditional CV expects to see work history, and the absence of any analytical work in the experience section makes the transition look invisible. The fact that LinkedIn and the CV tell materially different stories about how your work is framed is a coherence problem.

**The Project Highlights document is underpowered.** It's 60 lines covering three projects. It was written when the portfolio had three good pieces. It now has five serious investigations, a sixth about to publish, and three more in advanced development. At its current length and selection, it no longer represents the portfolio's actual strength. The Problem/Approach/Outcome/Why It Matters structure is functional but repetitive across three projects, and Classified: At-Risk as the second case study undersells the analytical range.

**The collection architecture still misclassifies the work.** From my review last time: Floodlines and Capital Crashpad are not in Studies; Studies has only three projects. This creates a situation where the most professionally compelling pieces aren't discoverable through the main navigation. That hasn't changed — it's still the top structural fix.

**The incoming projects are further along than the prompt suggests.** I inspected all seven repositories. This matters for architecture:

- *Life Was Better Back When Things Were Worse* has 20 processed datasets, 112 raw files, documented findings, a comprehensive research proposal and validation report. The data pipeline is essentially complete. This is in the final analytical phase, not early planning.
- *The Invisible River* has 48 datasets, a LiDAR DEM, watershed analysis modules, stormwater infrastructure data, a phase audit with verified findings, and a QGIS learning component. When completed, this is a GIS-intensive investigation comparable in depth to Floodlines.
- *Capital Complaints* and *The Aid Ledger* both have working data pipelines, SQL schemas, and Quarto site structure. Both are in progress, not speculative.
- *DC Shady Streets* has a working website and completed notebook analysis. It's essentially done.
- *Between the Reefs* has an empty README and no content. It is a name and a license file.
- *Power-Shift* has real findings and a completed two-notebook pipeline.

**The professional materials are inconsistent in what they emphasize.** Classified: At-Risk appears in every document (CV projects, LinkedIn experience, Project Highlights, Featured). Given your explicit positioning caveat about not presenting yourself as a machine-learning specialist, this concentration should be corrected.

---

### Professional positioning

The core positioning — data storyteller who translates complexity into action — is correct and consistent. It holds up across all formats. The subordinate claim — "especially for people, places, and systems" — is well-supported by the actual work. The tagline is memorable.

The transition framing is handled well overall: the CV and LinkedIn don't apologize for hospitality, don't pretend it was data work, and don't overclaim analytical experience. That's the right balance.

The main risk is the inverse: the portfolio can read as "impressive projects, unclear what kind of work this person actually does for clients." The Hire page addresses this, but it's not prominently linked from the portfolio pages themselves.

---

## 2. Collection Architecture and Naming

### Extended brainstorm

I will work through naming philosophies honestly, evaluate each pair, and argue against my own preferences.

---

**Philosophy 1: Descriptive clarity**

| Navigation | Page title | Assessment |
|---|---|---|
| Investigations / Projects | Same | Clear, professional, no personality |
| Analysis / Explorations | Same | "Analysis" feels narrow; "Explorations" feels lesser |
| Research / Portfolio | Same | "Research" = academic; "Portfolio" = generic |
| Studies / Archive | Current labels | "Studies" is fine; "Archive" is the problem |

The purely descriptive approach solves ambiguity but creates blandness. These labels don't distinguish you from every other analyst portfolio. They're correct but not yours.

---

**Philosophy 2: Activity-based labels (what you do in each)**

| Navigation | Page title | Assessment |
|---|---|---|
| Findings / Methods | Same | "Methods" suggests a methodology section, not a project collection |
| Questions / Tools | Same | Interesting but too abstract; "Tools" undersells creative work |
| Reading / Making | Same | Evocative but would confuse visitors expecting a nav menu |
| Reporting / Experimenting | Same | Journalist-flavored; both feel appropriate but are too long |

Activity-based labels fail in a navigation bar because gerunds feel awkward. But the underlying idea — *what you do in each collection* — is productive.

---

**Philosophy 3: Documentary / journalistic register**

| Navigation | Page title | Assessment |
|---|---|---|
| Field Notes | Investigations & Analysis | Strong; evokes observation, presence, being there |
| Dispatches | Same | Journalism-flavored; suggests correspondence from somewhere |
| Reports | Same | Too corporate |
| Notebooks | Same | Academic but intimate |
| Features | Same | Magazine framing |
| Field Notes / Workshop | Investigations / Craft | Strongest pair in this family |
| Dispatches / Workshop | Same | Slightly different flavor |

**Field Notes** is the strongest single label for the investigations collection. It earns credibility from actual field experience (India, Costa Rica, Vermont, USVI). It's evocative without being precious. It carries a sense of observation, presence, and accumulated evidence. It works as both a nav label and a page identity.

**Dispatches** is a strong alternative. It has a correspondents-from-the-field feeling that fits investigation-style work. Slightly more journalist-coded than "Field Notes," which may help or hurt depending on the audience.

---

**Philosophy 4: Workshop / craft framing for the making collection**

| Navigation | Assessment |
|---|---|
| Workshop | Active, craft-centered, positive. Implies making things intentionally |
| The Workshop | Slightly more personal than "Workshop" alone |
| Studio | Slightly more design-coded; works but doesn't fit the analytical/data character |
| Lab | Science-flavored; accurate but overused in data portfolios |
| Bench | Too narrow; suggests repair work |
| Practice | Good for a professional practice context; slightly abstract |
| Projects | Clear but generic |
| Portfolio | Generic; every professional portfolio calls everything "portfolio" |

**Workshop** wins in this family. It's the right word: someone in a workshop is making things, learning, testing, building. It's active without being pretentious. It scales to all the work that belongs there: personal data experiments, ML models, geospatial tools, UX prototypes, creative data stories.

---

**Philosophy 5: Spatial / geographic register (consistent with "Informed Wanderer" identity)**

| Navigation | Assessment |
|---|---|
| Field Notes | Strong; already in this register |
| Expeditions | Too grand; suggests Arctic exploration |
| Surveys | Maps well to analytical work but has survey-methodology connotations |
| Traverse | Too specific |
| Bearings | Interesting: "getting your bearings" = understanding your context. Too obscure for navigation |
| Waypoints | Already a project name; confusing reuse |

The spatial register gives you distinctive vocabulary consistent with the site identity. "Field Notes" is the standout.

---

**Philosophy 6: Pairing philosophy — do the two labels need to be siblings or foils?**

There are several possible relationships between the two labels:

**A. Two siblings** (same register, equal standing):
- Field Notes / Workshop — both connote active practice
- Studies / Explorations — both sound investigative
- Dispatches / Experiments — both are active, outward-facing

**B. Scale / scope contrast** (different scale, same respect):
- Features / Shorts (journalism: long-form vs brief)
- Essays / Sketches (writing: developed vs exploratory)
- Papers / Notes (academic: formal vs informal)
- These imply a hierarchy I explicitly want to avoid.

**C. Inward/outward contrast** (reading the world vs making tools):
- Field Notes / Workshop — the strongest version of this
- Readings / Methods — too abstract

**D. Question / Answer contrast**:
- Questions / Answers — clever but would confuse visitors
- Problems / Solutions — sounds like consulting

**E. Single umbrella with two modes:**
- **The Work** as a nav item that leads to a page with two clearly labeled sections
- Pro: 4-item navigation (Work / About / Hire / Contact), cleaner, scales better
- Con: Loses the named collections as independent discoverable entities; visitors can't navigate directly to investigations

---

### Shortlist: Five options with full evaluation

**Option A: Field Notes / Workshop**

*What visitors understand:* "Field Notes" = observations and analysis from out in the world. "Workshop" = projects under development, things being made.

*What it implies about the relationship:* Two complementary practices. Neither is subordinate. Both are active. Field Notes reads as the more final/published collection; Workshop reads as the more experimental.

*Clarity:* Field Notes is 85% clear at first glance; Workshop is 95% clear. Some visitors will wonder if Field Notes is a journal/blog — this is the main risk. A subtitle resolves it.

*Personality:* High on both counts. These are vocabulary that belongs to the site identity ("Informed Wanderer" → someone who takes field notes, who works in a workshop).

*Professionalism:* Field Notes could read as too casual to some traditional employers, particularly corporate or government hiring managers. Workshop is universally understood as making/building.

*In navigation:* Both are short, clear, easy to click.

*At 40 projects:* Both scale. Field Notes can hold 15+ investigations. Workshop can hold 20+ projects across its three sections.

*Unintended implication:* "Field Notes" could imply unfinished drafts or casual observations, rather than polished analyses. The subtitle ("Investigations & Analysis") would immediately correct this.

*Verdict:* Strongest pair. The mutual evocativeness without hierarchy is rare.

---

**Option B: Studies / Workshop**

*What visitors understand:* "Studies" = substantive intellectual work, academic in register. "Workshop" = making things, active exploration.

*Clarity:* "Studies" is clearer than "Field Notes" to a professional/employer audience. No ambiguity about whether it's a journal.

*Personality:* Moderate. Studies is familiar but not distinctive. Workshop brings the personality.

*Professionalism:* Studies reads well to academic, nonprofit, and research employers. Workshop is universally positive.

*Risk:* "Studies" continues to undersell the investigative character of the work (Floodlines and Capital Crashpad are not academic studies) while sounding slightly student-ish.

*Verdict:* Safe choice. Lower risk than Field Notes / Workshop. Less distinctive.

---

**Option C: Dispatches / Workshop**

*What visitors understand:* "Dispatches" = correspondence from somewhere, reporting from the field. Journalist-flavored.

*Personality:* High. "Dispatches" is unusual and memorable.

*Risk:* Could read as "news reports" to some visitors, which may not match expectations. The connection to data analysis isn't immediate. Some visitors may not know the word.

*In navigation:* Slightly unusual. Would almost certainly generate a hover-to-understand reaction.

*Verdict:* Most distinctive option. Best if you want the site to feel editorial and journalistic. Bigger personality gamble.

---

**Option D: Work** (single nav item, two sections)

*What visitors understand:* "Work" is the universal portfolio label. Leads to a landing page with two sections: "Investigations & Analysis" / "Projects & Explorations."

*Clarity:* Maximum clarity once inside the page.

*Personality:* None in the nav. The page title and section headers carry the personality.

*Professionalism:* Very high. 4-item navigation (Work / About / Hire / Contact) is clean and confident.

*Scaling:* Best option at 30+ projects. Everything lives under one roof.

*Risk:* Visitors who want to browse investigations can't navigate directly to them. They have to pass through the Work landing page. For general readers coming from search, this may cause friction.

*Verdict:* Best for growth; slightly less discovery-friendly today.

---

**Option E: Investigations / Portfolio** (purely descriptive)

*What visitors understand:* Immediately clear to everyone.

*Personality:* None. Entirely generic.

*Professionalism:* High.

*Verdict:* Use if everything else fails. Not recommended when better options exist.

---

### Recommendation

**Primary recommendation: Field Notes / Workshop.**

The pairing earns it. It belongs to the site's existing identity, it connotes active practice on both sides, it doesn't subordinate either collection, and it creates a distinctive navigation without confusion. The main concern — "Field Notes" reading as a blog — is managed by a subtitle that immediately signals "Investigations & Analysis."

If you are applying primarily to government, consulting, or corporate analytical roles and need the most professionally legible option: use **Studies / Workshop** instead.

**Against this recommendation:** Field Notes has an established cultural meaning as lightweight field documentation. If a hiring manager at a federal agency sees "Field Notes" in a navigation bar and clicks expecting to find short observations, then finds a 5,000-word geospatial analysis of Vermont flood funding, the disconnect may be momentarily confusing before the subtitle corrects it. For some audiences, "Studies" or "Investigations" is simply safer.

---

### On the relationship between the two collections

The two collections serve different purposes for different visitors, and that's the relationship to communicate — not a hierarchy. Here is how I'd frame it:

**Field Notes** = what I've concluded about the world, through evidence and analysis. These are finished things with arguments, findings, and documented methods.

**Workshop** = how I think and what I make. These are tools, explorations, and experiments. Some are personal. Some are technical demonstrations. All are part of the practice.

Both are essential to a complete picture. An employer who reads only Field Notes gets the analytical ambition but not the technical range. One who browses only the Workshop gets the breadth but not the depth. The homepage should make this explicit: *Two bodies of work. One practice.*

**Structural implication:** This framing argues against making one collection a visual subordinate of the other. They should have equal nav weight, equal page quality, and equal introductory investment. The difference is in the nature of the work, not its importance.

---

### Proposed navigation labels, page titles, and subtitles

**Navigation:** Field Notes | Workshop | About | Hire | Contact

**Field Notes page:**
- h1: Field Notes
- Subhead: Investigations & Analysis — questions about the world, explored through evidence.
- Introductory paragraph (3 sentences): what this body of work is, why it exists, what it has in common. Not a list.

**Workshop page:**
- h1: The Workshop
- Subhead: Projects, Explorations & Craft — technical work, creative experiments, and the practice of making data useful.
- Brief intro that signals three internal sections

**Homepage:**
- Reference both collections by name, with brief labels: "Field Notes — original analyses and investigations" / "Workshop — projects, experiments, and making"

---

## 3. Project Classification and Prominence

A note on method: I have inspected all existing project pages and all upcoming project repositories. Where repositories are still in development, I've adjusted prominence and classification accordingly. "Between the Reefs" has an effectively empty repository and should not appear in any near-term planning.

| Project | Classification | Prominence | Professional capabilities demonstrated | Relevant audiences | Homepage? | Related projects | Notes |
|---|---|---|---|---|---|---|---|
| **Floodlines** | Field Notes | Flagship | GIS, spatial analysis, Python, D3, policy analysis, data storytelling, documentation | Environmental orgs, climate/policy, planning, general readers | Yes — anchor piece | Invisible River (hydro/climate), Capital Crashpad (FEMA institutional), Trade Winds (disaster), Capital Complaints (institutional) | Strongest single piece |
| **Capital Crashpad** | Field Notes | High | PostgreSQL, Python, Leaflet, investigative analysis, platform governance, housing policy | Urban policy, government, consulting, DC-specific audiences | Yes — second featured | Floodlines (institutional analysis), Capital Complaints (DC focus) | Multi-deliverable: dashboard + case study |
| **Trade Winds & Headwinds** | Field Notes | High | Longitudinal analysis, economic research, Python, visualization, USVI domain knowledge | Development, Caribbean, tourism, economic recovery | Strong candidate — geography and depth | Tico-nomics (econ recovery), Island Time (SIDS tourism), Between the Reefs (USVI companion) | Should displace or compete with homepage slot currently held by Walk to Mordor |
| **Tico-nomics** | Field Notes | High | R, inflation adjustment, development finance, institutional analysis, historical patterns | International development, multilateral orgs, policy analysis | Candidate — international development signal | Trade Winds (economic analysis), Aid Ledger (development finance), Island Time | Shows breadth: not just US-focused |
| **Island Time, Interrupted** | Field Notes | Medium-High | R, cross-country comparative, tourism economics, SIDS, World Bank data | Development, island economies, comparative policy | No — covered by Trade Winds; include in Field Notes | Trade Winds, Tico-nomics | Strong companion to Trade Winds; not separately featured |
| **Life Was Better Back When Things Were Worse** | Field Notes | Flagship candidate | Python, Census API, BJS/NCVS, GSS, longitudinal analysis, US social indicators, storytelling | General readers, policy, journalism, social science | Yes — when published | Capital Complaints (US domestic), Invisible River (US systems) | Repo reveals this is in final data phase with documented findings. Will be the broadest-appeal piece on the site |
| **Power-Shift** | Field Notes | Medium-High | Python, GeoPandas, Plotly, Quarto, energy transition, South Africa | Environmental orgs, energy policy, international development | No — currently | Tico-nomics (international), Aid Ledger (Global South), Floodlines (geography) | Minimum viable project per README; well-structured but descriptive/exploratory. Honest about limits |
| **Capital Complaints** | Field Notes | Medium | PostgreSQL, Python, GeoPandas, SQL analysis, municipal performance, Quarto | DC government, urban policy, program analysis, consulting | No — targeted audience | Capital Crashpad (DC focus), Floodlines (institutional analysis) | Focused and competent; not a broad-appeal piece |
| **The Aid Ledger** | Field Notes | High (when complete) | PostgreSQL, Python, SQL, ETL pipeline, dimensional modeling, foreign assistance analysis | Development, policy, journalism, multilateral orgs | Strong candidate when published | Tico-nomics, Power-Shift, international development track | Has sophisticated dimensional data model and ETL — most technically complex investigation. USAID subject matter is currently high-relevance |
| **The Invisible River** | Field Notes | High (when complete) | Python, GeoPandas, QGIS, LiDAR DEM, watershed analysis, 48 datasets, GIS depth | GIS/spatial, environmental agencies, urban planning, DC institutions | Strong candidate when published | Floodlines (GIS, climate, public investment), DC Shady Streets (DC urban systems), Capital Complaints | Much more substantial than its description suggests. When finished, may rival Floodlines in GIS depth |
| **Between the Reefs** | Deferred — no project yet | — | — | — | No | Trade Winds, Floodlines (environmental vulnerability) | Repository is essentially empty. Should not appear in near-term architecture |
| **Walk to Mordor** | Workshop | High | Data storytelling, longitudinal activity data, temporal modeling, Python, JavaScript, visualization | General readers, data storytelling, creative technologists, any employer who values communication | Yes — but not labeled "Personal" | Waypoints (personal exploration), Waypoints (geospatial) | One of the most visually successful pieces on the site. Should not be apologized for or labeled as lesser work |
| **Waypoints** | Workshop | High | Leaflet, GeoJSON, Python, API integration, geospatial, personal narrative, map design | Geospatial employers, general readers, anyone who values geographic thinking | Yes — when page is updated | Walk to Mordor, Floodlines, Invisible River (geospatial), DC Shady Streets | Demonstrates geospatial depth beyond the analytical investigations. Valuable for GIS-adjacent roles |
| **DC Shady Streets** | Workshop (or borderline Field Notes) | Medium | Python, GeoPandas, spatial interpolation, OpenData DC, Leaflet, Quarto | Urban planning, DC institutions, environmental, parks/urban forestry | No — too focused | Invisible River (DC urban systems), Capital Complaints (DC), Waypoints (mapping) | Repo reveals it's essentially done: existing website, completed notebook. Could publish now. It's a compact focused analysis — "is there a correlation" rather than "here's what this means for policy." Borderline |
| **The Invisible River** | see above | | | | | | |
| **Utilities 313** | Workshop | Low-Medium | Python, EDA, dashboard, small-data analytics, personal | General readers (relatable subject), technical demonstration | No | Harvest Party (personal data), Walk to Mordor (personal data diary) | Charming but minimal professional weight |
| **Harvest Party** | Workshop | Low-Medium | JavaScript, Tableau, Python, EDA, community application | Nonprofits, local orgs | No | Utilities 313, community-facing work | Shows real-world client/community application |
| **Classified: At-Risk** | Workshop | Medium | Python, XGBoost, SHAP, recall-tuned ML, applied HR analytics | ML-adjacent employers, any employer who wants evidence of ML fluency | No — demote from featured position | Three ML Classics (ML track), Cyclistic (business analytics) | Still a credible project. The issue isn't its quality; it's its prominence relative to your positioning. Belongs in Workshop; shouldn't lead professional materials |
| **Cyclistic Analytics** | Workshop | Low-Medium | R, Tidyverse, EDA, data viz, marketing analytics, 5.8M records | Business analytics, marketing-adjacent, R demonstration | No | Classified: At-Risk, Red Light Green Light | Capstone project; shows R fluency but doesn't demonstrate independent judgment |
| **Three ML Classics** (replaces Ames Appraised) | Workshop | Low-Medium | Python, XGBoost/RF, neural net, classic ML benchmarks, honest AI-assisted framing | ML-curious employers, anyone evaluating technical range | No | Classified: At-Risk, Red Light Green Light | Smart reframing. The honest AI-disclosure is the most interesting thing about this project — lean into that in the description. Keep in Early/Technical section. Don't feature it |
| **Red Light, Green Light** | Workshop | Low | TensorFlow, computer vision, CNN, Python | ML-curious employers | No | Classified: At-Risk, Three ML Classics | Technical demonstration; not a career piece |
| **USGS Earthquakes** | Workshop | Low | Leaflet, JavaScript, live API, real-time data | Technical demonstration | No | — | Good but lightweight |
| **WanderWorth** | Workshop | Low-Medium | Figma, UX research, usability testing, cognitive load | Anyone evaluating UX thinking, dashboard design sensibility | No | — | Genuinely useful context for why dashboards are designed the way they are. Keep but don't feature |
| **Belly Button Biodiversity** | Workshop | Low | Plotly, JavaScript | — | No | — | Keep; put last in Early Work section |

---

## 4. Homepage Alternatives

### Model A: Editorial introduction with two collection doors

**Structure:**
1. Masthead (landscape photography — keep)
2. Name + tagline ("Data storytelling for people, places, and systems")
3. Intro paragraph — 2–3 sentences. No toolkit mention.
4. Two collection entry points, side by side, each with: collection name, 2–3 sentence description, 2 thumbnail previews
5. Bottom CTAs: Hire / Contact

**Featured projects:** Implicitly shown via thumbnails in the collection entries. Floodlines + Capital Crashpad on the Field Notes side; Walk to Mordor + Waypoints on the Workshop side.

**Strengths:** Gives both collections equal standing from the first screen. Walk to Mordor and Waypoints get homepage visibility without competing against investigations. Clear site orientation. Works immediately for all three audiences.

**Weaknesses:** Featured projects are small thumbnails, not featured pieces. The most impressive work (Floodlines) doesn't get to lead. If a visitor wants to quickly judge analytical sophistication, this model delays that.

**Walk to Mordor / Waypoints treatment:** Thumbnails in the Workshop entry. Present and respected, not labeled as lesser.

**Scaling:** Works at 40 projects because the homepage doesn't try to show all projects.

---

### Model B: Investigation-led with range signal

**Structure:**
1. Masthead + identity
2. Intro paragraph (keep current, remove toolkit mention)
3. Two featured investigations — Floodlines + one other (Capital Crashpad, Trade Winds, or Life Was Better when available)
4. Horizontal divider: "Also: other work from the Workshop"
5. 3–4 compact thumbnails: Walk to Mordor, Waypoints, Classified: At-Risk or Cyclistic
6. Two CTAs: [Field Notes] [Workshop]

**Strengths:** Leads with the strongest professional signal. Floodlines and Capital Crashpad get featured presentation. The "Also" section shows range without competing. Walk to Mordor and Waypoints appear without an apologetic "Personal Projects" label.

**Weaknesses:** Still implicitly ranks investigations above Workshop projects, even without the label. Visitors who come for the data storytelling / personal projects have to scroll past the professional showcase.

**Walk to Mordor / Waypoints treatment:** In the range section, visually equal to each other but visually subordinate to the investigations. The lack of an apologetic label is the improvement over the current design.

**Scaling:** As investigations grow, the two featured slots can rotate. The range section stays stable.

---

### Model C: Minimal / editorial (the magazine front page)

**Structure:**
1. Masthead + name + single tagline line
2. One line of copy: "Independent analyses and explorations in data, place, and purpose."
3. Single flagship piece, full-width — Floodlines (or Life Was Better when available), presented like a magazine feature with a pull quote or finding
4. Below: a two-column row — one Field Notes entry, one Workshop entry — equal size, equal treatment
5. Hire CTA

**Strengths:** Most editorially distinctive. One featured piece gets real prominence. Communicates that the work is substantive, that this is a publication as well as a portfolio. Walk to Mordor and Waypoints can occupy the Workshop column without hierarchy concerns.

**Weaknesses:** One featured piece means Capital Crashpad, Trade Winds, and Waypoints all wait below the fold. Requires rotating the flagship as new work publishes. Less efficient for a visitor scanning capabilities.

**Walk to Mordor / Waypoints treatment:** One of them in the Workshop column, with a brief description. Equal standing with the Field Notes entry.

**Scaling:** The two-column structure holds at any portfolio size. The flagship rotates.

---

### Model D: "Two bodies of work" orientation (argued against my current preference)

**Structure:**
1. Masthead + identity
2. 2-sentence intro, then explicitly:  
   *"The work takes two forms: original analyses in [Field Notes], and projects, experiments, and explorations in [Workshop]."*
3. Field Notes preview (3 entries, full card format)
4. Workshop preview (3 entries, full card format)
5. Hire CTA

**Strengths:** Most transparent. Visitors immediately understand the structure. Both collections get equal page real estate.

**Weaknesses:** Explicitly forecloses the possibility that a visitor might engage with both collections organically. Feels slightly mechanical compared to the editorial approach.

---

### Recommendation: Model B with one modification

Recommended is **Model B** (investigation-led with range signal), with this change: eliminate the section break label entirely. Don't label the range section "Also" or "Workshop" — just show it as 3–4 thumbnails below the featured pieces, with a subtle visual treatment. Let the visual rhythm communicate the difference. The only label is the bottom CTAs: [Field Notes] and [Workshop].

This serves employers and clients (leads with Floodlines), gives Walk to Mordor and Waypoints homepage visibility without hierarchy, and uses the CTAs to orient visitors rather than section breaks.

**Against this recommendation:** A client or employer who comes to the homepage and scrolls only as far as the two featured investigations will leave with a strong professional impression, but no context for the breadth of work. Model A (two collection doors) is better for a visitor who wants to browse rather than evaluate. If the primary audience is employers in a competitive job search, Model B; if the primary audience is potential clients or general readers, Model A.

**On the opening copy:** The existing intro paragraph is good. Keep the "I help people understand the world so they can take better care of it" line exactly as it is. Remove "Built with Python, R, SQL, and JavaScript" from the opening copy. That belongs on About or Hire, not in the site's introduction. The CTA in the blockquote can stay if the text is cleaned up, but moving the toolkit mention removes the resume-in-an-essay feeling.

**On featuring Trade Winds & Headwinds or Tico-nomics on the homepage:** Both are strong enough for homepage placement. I'd hold them in reserve until Life Was Better is published — that piece has the broadest appeal and should be the second featured investigation when it's ready. For now, Capital Crashpad is the right companion to Floodlines.

---

## 5. CV and Project Highlights Recommendations

### The document architecture problem

The current state: 
- LinkedIn has an "Independent Data Analyst, Self-employed" experience entry with bullets for three projects.
- The CV has a "Projects" section with the same three projects as case studies, but no corresponding experience entry.
- These tell materially different stories about how the analytical work is framed.

**The right answer depends on your audience.** For research organizations, nonprofits, and mission-driven employers: a Projects section is legitimate and clear. For private-sector or government employers using an ATS or skimming experience sections first: the lack of an experience entry for independent analytical work means the transition is invisible in a scan.

**Recommendation:** Add a brief experience entry to the CV: "Independent Analyst — Self-employed, Washington, DC, October 2023–Present." Two or three bullet points, then let the Projects section carry the detail. The experience entry establishes the timeframe and frames the work as professional practice; the Projects section provides the evidence. This eliminates the LinkedIn/CV inconsistency and ensures that someone scanning the CV for "what has this person done" will see analytical work in the right place.

---

### CV structure recommendation

**Length:** One to two pages maximum for applications. The current draft fits this model well.

**Section order:**  
1. Header (name, contact, links)  
2. Professional summary (keep — it's good)  
3. Projects (3 projects, case-study format — this is the section doing the most work)  
4. Experience (Tonic, plus the new Independent Analyst entry)  
5. Technical Skills  
6. Data Science & Technical Training  
7. Education  
8. Publications  
9. Languages  

**Current section order** puts Education before Experience, which buries the hospitality background but makes the academic credentials prominent. For analytical/research roles, this is probably fine. If you're applying to private-sector analytical roles where employers weight recent experience more heavily, consider moving Education after Experience.

**What to remove from the CV:**
- Django from the technical skills list. It doesn't appear prominently in any portfolio project, and listing it without substantial evidence creates a minor credibility risk. Flask appears (Capital Crashpad uses it) and is worth keeping.
- MongoDB: also low-evidence given portfolio work is PostgreSQL-centered. Remove unless a project uses it.
- Beautiful Soup: keep — it shows scraping capability.

**What to change:**
- Replace Classified: At-Risk as the third CV project. The two strongest replacements are **Trade Winds & Headwinds** (shows longitudinal research, tourism economics, domain depth) or **Tico-nomics** (shows international development, R, institutional analysis). Trade Winds is my recommendation because it has a stronger personal motivation story and directly connects to your USVI experience. That narrative authenticity matters in a case-study format.
- Reconsider the CV experience entry for Tonic: "2012 - Present" is listed in the LinkedIn experience but the CV shows the same dates. If you are reducing your hours or the role is winding down as the job search progresses, verify the accuracy of "Present."

**On tailoring vs. a master CV:**  
Maintain a master CV with four or five project entries: Floodlines, Capital Crashpad, Trade Winds, Tico-nomics, and one more (Classified: At-Risk, as the ML option). Create tailored versions for different applications by selecting the three most relevant projects:
- Environmental/climate roles: Floodlines + Trade Winds + Invisible River (when done)
- International development: Capital Crashpad (urban systems) + Tico-nomics + Aid Ledger (when done)
- Policy/research analysis: Floodlines + Capital Crashpad + Capital Complaints (when done)
- General data analyst: Floodlines + Capital Crashpad + Trade Winds

---

### Project Highlights recommendations

**The fundamental problem:** At 60 lines covering three projects, it's not a portfolio companion — it's a compressed CV. It needs to grow and be repositioned.

**What Project Highlights should be:** A visual/designed document that a hiring manager can scan in 90 seconds and understand what you do, what you've done, and why it matters. It's the "show, don't tell" companion to the CV. It should feel editorial, not bureaucratic.

**On the Problem/Approach/Outcome/Why It Matters structure:** This framework is good for presenting analytical work because it mirrors how analytical projects are evaluated. The issue is execution: "Problem" and "Why It Matters" are essentially the same thing for all three current projects (there's a gap between X and Y → understanding this gap matters for decision-makers). Consider collapsing them or varying the structure for different project types.

**Project selection for highlights:**  
Add Trade Winds & Headwinds and Tico-nomics. Remove Classified: At-Risk or demote it to a brief mention rather than a full case study. Recommended selection:
1. Floodlines (lead — most polished, most evidence of technical depth)
2. Capital Crashpad (second — most DC-relevant, clearest demonstration of analytical narrative)
3. Trade Winds & Headwinds (third — shows international depth, tourism domain, longitudinal analysis)
4. Brief mention / compact entry for Tico-nomics and Island Time Interrupted

Five entries total, with entries 4–5 in a compact list format rather than full Problem/Approach/Outcome blocks.

**Format:** If this is a PDF, it should look like a designed document, not a formatted Markdown export. Consider whether the current PDF presentation (which I can't inspect directly) communicates the same quality as the portfolio website.

---

## 6. LinkedIn Recommendations

### What genuinely matters vs. what's cosmetic

**Important changes:**

**1. Update the Featured section order.** Current order: Floodlines → Portfolio → Project Highlights → Capital Crashpad → Walk to Mordor → Waypoints → Classified: At-Risk → GitHub. 

Recommended order:
1. Floodlines (keep as lead)
2. Capital Crashpad (move up — currently buried at position 4)
3. Trade Winds & Headwinds (add when portfolio page is updated — this demonstrates the depth and range that the Featured section needs)
4. Walk to Mordor (keep — distinctive and memorable)
5. Data Portfolio (site link — move here from position 2)
6. Project Highlights (PDF)
7. Waypoints
8. GitHub

Classified: At-Risk can be removed from Featured given the ML positioning caveat. It's served its purpose in the Featured section.

**2. Update the Independent Data Analyst experience entry.** Currently lists: Floodlines, Capital Crashpad, Classified: At-Risk.

Recommended change: Replace Classified: At-Risk with Trade Winds & Headwinds or Tico-nomics. Neither project has less analytical rigor; both are more representative of your positioning toward environmental, development, and research roles.

**3. Hide the birthday from contact info.** A professional profile doesn't need to display your birthday. This is a minor privacy best practice.

**4. Resolve the Spanish proficiency inconsistency.** The CV says "working proficiency" and the LinkedIn education section says "limited working proficiency." The Languages section at the bottom says "Limited working proficiency." Pick one and be consistent. If your Spanish is functional for professional reading and basic conversation but not full professional fluency, "professional working proficiency" is probably an overstatement; "limited working proficiency" is probably right. This may be one to verify with a self-assessment.

**5. Add Power-Shift and Life Was Better to Featured when published.** Both will be strong Featured entries. Life Was Better in particular will be the most shareable piece on the profile.

**Less important (cosmetic) changes:**

**Headline:** "Data Analyst & Storyteller | Making Data Useful for People, Places & Policy | Python • SQL • R" is good. The tool list in the headline is a LinkedIn-algorithm optimization (searchable keywords) rather than a positioning choice. I'd keep it for now but watch for whether it makes the headline feel crowded on mobile. Alternative if you want to remove it: "Data Analyst & Storyteller | People, Places & Systems | Washington, DC."

**About section:** Strong. The bartender line is the best opening on any professional platform you're on. The transition paragraph ("Whether supporting nonprofits, mission-driven organizations...") is slightly generic. Consider a more specific version that names the kinds of questions you work on. But this is secondary to the structural changes above.

**Education section:** No dates are shown for the graduate degrees. This is intentional (managing age assumptions). That's a defensible choice; flag it as intentional rather than an oversight.

**Certifications:** Comprehensive and well-organized. The thumbnails (Red Light Green Light → Deep Learning Project, Harvest Party → CS50x Final) are clever ways to show project connections. Consider whether to add a certification entry when the Statistical Learning (ISLP) credential is complete — this is a Stanford-curriculum course and worth prominent placement.

**Recommendations:** You have six recommendations, all from hospitality colleagues (and one grad school colleague who's now at GSA and highly relevant). The absence of any analytical/data recommendations is a natural gap at this career stage — you can't manufacture them. The Andrew Oetman recommendation (GSA, environmental protection, stormwater) is the most strategically valuable. Consider whether to request recommendations from people who have seen your analytical work directly — instructors, collaborators, anyone who has reviewed your projects.

**A note on the Desiree Herschberger recommendation:** She's listed as "Data Scientist at Humana" but the recommendation reads like a hospitality/bartender assessment ("ability to handle pressure with grace"). This creates a question: did she manage you at Tonic? If so, the job title on her profile creates momentary confusion about whether the recommendation is about your data work. This isn't something you can control, but it's worth being aware of if someone reads the profile carefully.

---

## 7. Integrated Professional Presentation

### What should be consistent across all channels

The proposition: *I help people understand the world so they can take better care of it.* Use this exact sentence or close variations in every format.

The tagline: *Fluent in Data. Fluent in Human.* Use verbatim everywhere.

The name and contact information: identical.

The core project list: Floodlines and Capital Crashpad should appear in every professional format in some form. They are the load-bearing evidence.

---

### What should vary by medium

| Element | CV | LinkedIn | Project Highlights | Website |
|---|---|---|---|---|
| Projects featured | 3, tailored by role | 3–4 experience bullets + Featured section | 3–5, mix of formats | All, organized by collection |
| Technical depth | Specific tools in case studies | Tool tags in Featured entries | Light (1–2 sentences) | Full project pages |
| Personal voice | Minimal in descriptions | Moderate (About, blockquotes) | Minimal | Full (personal motivation sections) |
| Methodology | Referenced in impact statements | Not usually | Brief (Approach section) | Full documentation |
| Hospitality framing | 1 experience entry | 1 experience entry + supporting recs | None | None |
| Education | Full list, tailored section order | Full list, strategic emphasis | None | Credentials page only |

---

### Where the system currently breaks down

The CV and LinkedIn experience sections tell different stories about the analytical work because one has an Independent Analyst entry and one doesn't. Fix this first.

The Project Highlights document doesn't reflect the current strength of the portfolio. Fix this second.

The collection pages (Studies / Archive) don't contain the best investigations. Fix this third.

Individual project pages link nowhere at the bottom. Add at minimum: "Back to [Field Notes / Workshop]" and 2–3 related project suggestions.

---

## 8. Implementation Roadmap

### High-impact, low-effort (do now — editorial, no coding)

1. **Add Floodlines and Capital Crashpad to the Field Notes / Studies page.** They have portfolio pages. Add their cards. This is 30 minutes of HTML work and immediately corrects the most damaging structural problem.

2. **Remove the "PERSONAL PROJECTS" section break from the homepage.** Eliminate the label. Walk to Mordor and Waypoints become part of a range section without an apologetic header.

3. **Remove the toolkit mention from the homepage blockquote.** ("Built with Python, R, SQL, and JavaScript.")

4. **Update the LinkedIn Featured section order.** Move Capital Crashpad to position 2. Consider removing Classified: At-Risk.

5. **Add an Independent Analyst entry to the CV.** Two bullets, brief. Anchors the work in the experience section.

6. **Replace Classified: At-Risk in the LinkedIn experience entry** with Trade Winds & Headwinds or Tico-nomics.

7. **Hide birthday from LinkedIn contact info.**

8. **Resolve Spanish proficiency inconsistency** between CV and LinkedIn.

---

### Important structural changes (a few days of focused work)

9. **Rename "Studies" to "Field Notes" in navigation.** Rename the Archive page to "Workshop." Rename page titles, h1s, and subtitles. URLs can stay as `/studies.html` and `/archive.html` to preserve any external links.

10. **Add an editorial opening paragraph to the Field Notes page.** Not a list, not a header — a brief statement of what this body of work is. 3–4 sentences.

11. **Reorganize the Workshop / Archive page** into three labeled sections: Personal Projects & Explorations / Technical Demonstrations / Early Work. Remove Ames Appraised when Three ML Classics is published.

12. **Add related project links to individual project pages.** At minimum: each investigation should link to 2 related investigations. This eliminates the dead-end problem and creates natural reading paths.

13. **Update Project Highlights** to include Trade Winds & Headwinds and Tico-nomics. Remove or demote Classified: At-Risk from the case-study format.

14. **Publish DC Shady Streets.** The repo reveals it's essentially done — static website, notebook, processed data. It needs a portfolio page. Take 30 minutes to review the output and add it to the Workshop.

---

### Medium-term improvements (next month)

15. **Publish Power-Shift portfolio page** when analysis is complete. Add to Field Notes.

16. **Life Was Better Back When Things Were Worse** is in final data phase. When analysis and presentation are complete, this becomes the new second homepage feature, displacing Capital Crashpad to Field Notes only.

17. **Rotate the homepage featured investigation** as new pieces publish. Keep the homepage fresh — it's the first thing every new visitor sees.

18. **Update the homepage blockquote** to reflect the current work: replace the vague "mission-driven projects" framing with something more specific about the range of recent work.

19. **Consider Invisible River for a portfolio page** as it nears publication. The Phase 1.5 findings are concrete; a draft portfolio page could be written now.

20. **Rewrite Project Highlights as a designed PDF** rather than a Markdown export. The document should visually match the portfolio.

---

### Defer until growth requires it

21. Tag-based filtering: not needed until Field Notes has 15+ entries.
22. Thematic groupings within Field Notes: consider at 12+ investigations.
23. Homepage redesign (Model A or C): consider at 30+ total projects.
24. A "By Subject" index page: when Aid Ledger, Invisible River, and Life Was Better are complete, there's a critical mass for thematic groupings (Environmental Systems / Development & Economics / Urban Systems / US Social Indicators).
25. Any CMS, database, or framework migration: not warranted.

---

## 9. Questions and Uncertainties

**Three things that materially affect recommendations:**

**1. When does Life Was Better Back When Things Were Worse publish?** This is the most consequential upcoming project for the portfolio's profile. The repo shows it's in final data phase with documented findings. The analytical and presentation work is what remains. Its publish date changes the homepage feature rotation and potentially the CV's project selection. If it publishes within the next few months, hold the homepage's second feature slot for it rather than a less ambitious piece.

**2. What is the actual state of The Aid Ledger's analysis?** The repo has a complete data pipeline and PostgreSQL schema, but the analytical work (the Quarto publication, the actual findings and narrative) isn't visible. How far is the analysis from presentation? The subject matter — USAID restructuring and foreign assistance — is unusually timely. If the analysis is substantively done, publishing quickly would give this piece relevance that will fade.

**3. How much does the CV experience section currently matter to your active job search?** The absence of an Independent Analyst entry in the CV is a significant structural gap, but how often are you sending the current CV to employers? If it's being used actively now, fix it now. If the job search is at the networking/portfolio stage, you have a bit more time.

---

**One thing I want to flag explicitly:** The Desiree Herschberger recommendation on LinkedIn (Data Scientist at Humana who appears to be recommending hospitality work) is probably fine — hiring managers don't read every recommendation — but it creates a subtle cognitive dissonance for someone reading the profile carefully in a research context. I don't know if this is a former Tonic manager who changed careers, a former colleague in a different context, or something else. Verify that the recommendation accurately reflects the context in which you worked together. If it's a hospitality recommendation from someone whose current title is "Data Scientist," a brief note in the recommendation's framing might help — or it might not matter at all.