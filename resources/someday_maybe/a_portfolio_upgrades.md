# Information Architecture Review: informedwanderer.com

---

## 1. Diagnosis: What Works and What Doesn't

### What Works

**The writing is genuinely good.** Project descriptions, blockquotes, and analysis summaries are specific, honest, and unpretentious. The personal motivation sections — "I grew up in Vermont, where rivers occasionally jumped their banks..." — give the work authenticity that generic portfolio writing can't. This is the site's biggest asset and should be protected.



**The project card format is clean and effective.** Thumbnail + title + subtitle + tags is scannable and consistent. The thumbnail photography is strong. Each project has a visual identity.



**Floodlines and Capital Crashpad are genuinely impressive deliverables.** Multi-page projects with dashboards, written articles, infographics, reproducible methodology. These are the professional portfolio's load-bearing pieces.



**The brand identity holds together.** "Fluent in Data. Fluent in Human." is memorable. The personal voice is consistent site-wide. The proposition — "I help people understand the world so they can take better care of it" — is specific enough to be meaningful.



**The Hire page is unusually good.** It's direct, not corporate, specific about audiences and deliverables, honest about constraints.

---

### What Doesn't Work

**The two main browsing pages are misnamed and misaligned.**



"Studies" and "Archive" are parallel categories with no clear principle separating them. Both names fail in different ways:

- "Studies" sounds like academic exercises or student work, which undersells the actual investigations. It currently holds only 3 projects, none of which are the two most impressive pieces on the site.
- "Archive" sounds like a storage drawer. It signals "this is where old things go." The page title "Living Archive" is better, but that phrase isn't in the navigation.
- Neither name helps any visitor understand what they're about to find.

**The two most impressive pieces live nowhere except the homepage.**



Floodlines and Capital Crashpad are featured on the homepage. They are not on the Studies page. They are not on the Archive page. If a visitor wants to find the most sophisticated analytical work and their first instinct is to browse Studies or Archive, they will not find the best work. It's buried in a scroll position on the front page with no collection to give it context.



**The homepage is sending mixed signals.**



The "PERSONAL PROJECTS" section break is the most visible symptom of an underlying organizational confusion. Walk to Mordor and Waypoints are presented as a lesser category on the same page as serious policy analysis. This label does two harmful things: it tells professional visitors "these don't count," and it tells readers "these aren't really the point." In reality, Walk to Mordor is a sophisticated interactive data story, and Waypoints demonstrates substantial geospatial capability. They shouldn't be apologized for.



**The upcoming investigations will expose the architecture's weaknesses.**



7 new projects are coming, mostly original investigations. When they arrive, Studies goes from 3 projects to 10–12 — which is a correct and substantial body of work. But the current architecture gives no path for them to land correctly, and Archive will grow from 9 to 15+ projects with no filtering, grouping, or editorial signal about what matters.



**Individual project pages are dead ends.**



After reading a project, there is no "you might also want to read" or "back to investigations" or thematic connection offered. A visitor who arrives directly on Capital Crashpad from LinkedIn has no easy path to Floodlines. A reader who finishes Trade Winds & Headwinds gets "Back to Top" and "Home." These are missed connections.



**The toolkit mention on the homepage is in the wrong place.**



"Built with Python, R, SQL, and JavaScript" in the homepage blockquote turns the front door of a portfolio into a resume. That belongs on About or Hire, not in the opening paragraph of the site's introduction.

---

## 2. Recommended Architecture

### The core reframe

The work divides cleanly into two kinds of things, and those two things should be treated differently:



**Investigations** — Original research and analytical work. These pieces stand alone as publications: they have arguments, findings, evidence, and genuine things to say about the world. They demonstrate analytical rigor, writing ability, geospatial capability, and domain expertise. They're what gets you hired for research and policy roles and what general readers share.



**Projects** — Technical demonstrations, personal experiments, and exploratory work. These show skills, range, and curiosity. They include course-adjacent work, personal data experiments, and tool explorations. They're important as a technical record but serve a different purpose.



The current site has this distinction — it just executes it poorly, with the wrong names and the wrong pieces in the wrong buckets.

### Recommended site map

Five nav items: Investigations | Projects | About | Hire | Contact.



If "Investigations" feels too formal, alternatives in roughly descending order of preference: **Field Notes** (matches the current internal label and has voice), **Studies** (keep the name but reform the contents), **Analysis**. I'd avoid "Research" (too academic), "Work" (too generic), or "Writing" (undersells the analytical component).

---

## 3. Project Classification

### Investigations page

These are original analyses with genuine findings, documented methodology, and something to say about the world. They warrant editorial-style presentation:

| Project                                       | Why here                                                                                  |
| --------------------------------------------- | ----------------------------------------------------------------------------------------- |
| **Floodlines**                                | The most complete piece: GIS pipeline, dashboard, article, infographic. Anchors the page. |
| **Capital Crashpad**                          | Multi-page deliverable, data story + case study. Strong investigation.                    |
| **Trade Winds & Headwinds**                   | 25-year longitudinal analysis, strong methodology, real-world stakes.                     |
| **Tico-nomics**                               | 45-year institutional analysis, inflation-adjusted, R-based.                              |
| **Island Time, Interrupted**                  | Cross-country comparative analysis, honest about data limits.                             |
| *Power-Shift*                                 | South Africa energy transition: geography + policy.                                       |
| *Between the Reefs*                           | USVI environmental oversight + community vulnerability. Companion to Trade Winds.         |
| *Life Was Better Back When Things Were Worse* | Sounds like a major editorial investigation. Flagship candidate once built.               |
| *Capital Complaints*                          | DC 311 response: policy/governance investigation.                                         |
| *The Aid Ledger*                              | USAID/foreign assistance analysis. Likely a major piece given subject scope.              |

That's 5 existing + 5 upcoming = 10 investigations. A serious, cohesive body of work.



**Ambiguous:** *DC Shady Streets* and *The Invisible River* are described as explorations/questions rather than investigations with findings. Hold them in Projects until they develop into full analyses. If they reach Floodlines depth, move them up.

### Projects page

Internally divided into three labeled sections — not hidden archive categories, but visible headers that orient the visitor:



**Personal Projects & Explorations** — data experiments rooted in lived experience or place:

| Project               | Character                                                                         |
| --------------------- | --------------------------------------------------------------------------------- |
| **Walk to Mordor**    | Personal walking data + Tolkien chronology. Data storytelling at its most joyful. |
| **Waypoints**         | Interactive travel atlas. Geospatial skills + personal narrative.                 |
| **Utilities 313**     | Personal utility dashboard. Small-data analytics, charming.                       |
| **Harvest Party**     | Community fundraiser transparency. Real-world application, Tableau + Python.      |
| *DC Shady Streets*    | Place-based urban exploration until it reaches investigation depth.               |
| *The Invisible River* | Urban hydrology exploration until it reaches investigation depth.                 |

**Technical Demonstrations** — work that shows applied analytical and ML methods:

| Project                    | Character                                                                 |
| -------------------------- | ------------------------------------------------------------------------- |
| **Classified: At-Risk**    | Applied ML (XGBoost, recall-tuned). Best example in this section.         |
| **Cyclistic Analytics**    | R capstone, bike share EDA + marketing analysis. Well-executed.           |
| **Red Light, Green Light** | TensorFlow CNN. Computer vision demonstration.                            |
| **USGS Earthquakes**       | Leaflet + live API. Clean mapping demo.                                   |
| **WanderWorth**            | UX/Figma prototype. Demonstrates UX thinking, legitimately useful signal. |

**Early Work** — honest acknowledgment of the learning record:

| Project                       | Character                                                                         |
| ----------------------------- | --------------------------------------------------------------------------------- |
| **Ames Appraised**            | First ML project. The page itself says "due for a remodel." Keep it; it's honest. |
| **Belly Button Biodiversity** | Playful Plotly dashboard. Learning exercise. Worth keeping, low prominence.       |

The "Early Work" section is valuable because it signals intellectual honesty, not incompetence. It shows the trajectory. Keep it but put it last.

---

## 4. Homepage Blueprint

### Section order and content

**Masthead** — retain the landscape photography; it's strong.



Name. Tagline ("Data storytelling for people, places, and systems" — this is the best of your subheading candidates; it's specific without being limiting).



Tagline underneath: "Fluent in Data. Fluent in Human." (keep)

---

**Opening section** (\~3 sentences)



Retain: "A generalist at heart, I use data as a language for our oldest pursuit — understanding how the world works, how things connect, and what they mean. **I help people understand the world so they can take better care of it.**"



Then one sentence about what this means in practice: *Independent investigations into environmental systems, public institutions, international development, and the places people inhabit.*



Remove: the toolkit mention ("Built with Python, R, SQL, and JavaScript"). This belongs on About.



Soft CTA: "Available for data analysis, research, and visualization — [Work with me] or [Explore the work]."

---

**Selected Investigations** (2–3 projects, clearly labeled as such, no "Personal Projects" divider)



Recommended: Floodlines + Capital Crashpad. These are the strongest professional signals.



Optional third: Trade Winds & Headwinds, if you want geographic range represented. Or hold the third slot for Life Was Better Back When Things Were Worse when it's ready — it sounds like a flagship.



**No "Personal Projects" divider.** Drop it entirely. If you want to show Walk to Mordor or Waypoints on the homepage, treat them as interesting work, not a lesser category. The apologetic label undercuts both the work and the professional impression.

---

**A glimpse of range** (optional small section below the featured work)



A compact row or brief list: 3–4 projects from different areas that signal breadth without competing for attention. Something like: "Also: Walk to Mordor — data storytelling | Classified: At-Risk — machine learning | Cyclistic Analytics — R analysis"



This is optional and should be visually subordinate to the featured investigations. It could be as simple as 3 small thumbnails with names and a "See all projects →" link.

---

**CTAs at bottom:**



[Explore Investigations] [Browse All Projects] — primary orientation CTAs, not just "Back to Top" and "Explore More."

---

## 5. Collection Design

### Investigations page

The page needs an editorial opening. Not a list with a header, but a brief statement about what this body of work is and why it exists. Something like:

> These are independent analyses of the systems, places, and institutions that shape how people live. Each begins with a question, assembles evidence, and tries to say something true and useful about the world.

Then the project list. No section breaks needed at 10 projects. Consider a simple publish order or reverse-chronological order — this communicates that the work is ongoing, not a static archive.



Each entry should show: title, subtitle, one-sentence summary, tags, and the project page link. The current thumbnail + text card format works well; keep it.



As the page grows to 15+, consider grouping by broad theme rather than introducing a filter: **Environment & Climate** | **International Development & Economics** | **Urban Systems & Policy**. These aren't hierarchical categories — a project can fit more than one. Present them as *lenses*, not containers.

### Projects page

The three labeled sections (Personal Explorations / Technical Demonstrations / Early Work) provide enough structure for 15 projects without needing filters.



Rename the page header. "Living Archive" is actually good — it signals that this is an active, ongoing record rather than a museum. Keep it in the h1; just get it into the nav label.



The page intro could be brief: *Work from across the range — personal data experiments, technical explorations, and the learning exercises that built the foundation.*

---

## 6. Visitor Journeys

### Prospective client evaluating whether to hire

**Recommended path:** Home → reads intro and proposition → sees Floodlines or Capital Crashpad → clicks through to full project page → impressed by methodology, documentation, written analysis → nav to Hire → contacts.



**Current failure:** Client goes to Studies and finds 3 projects but not the two best ones. No signal that there's serious analytical work elsewhere. They might miss it.



**Fix:** Floodlines and Capital Crashpad must live on the Investigations page, not just the homepage.

### Employer assessing analytical and research capabilities

**Recommended path:** Home → Investigations → reads 2–3 projects, understands range and depth → Projects → sees technical breadth (ML, R, Python, geospatial) → About → CV → Contact.



**Current failure:** No clear path from "I want to see your analytical work" to a comprehensive view of it. Studies and Archive both feel incomplete.



**Fix:** Investigations page should include all serious analysis. Projects page should be organized enough that an employer can quickly scan sections.

### Curious reader from search or external link

**Recommended path:** Lands directly on Capital Crashpad or Floodlines → reads through → sees "Related Investigations" at bottom → clicks to Trade Winds & Headwinds or Tico-nomics → continues reading.



**Current failure:** No cross-links between projects. The only paths out are "Home" and "Back to Top."



**Fix:** Add a "You might also want to read" section to each investigation page. Even 2–3 manual links per project page would eliminate the dead-end problem. This is low-tech, low-maintenance, high-value.

### Someone arriving directly at a project page

They need to understand: who made this, where does it fit, where can I find similar work?



**Fix:** Each project page should show its collection membership ("Part of: Investigations" with a link back), and 2–3 related project suggestions at the bottom.

---

## 7. Expansion Strategy

### For 15–20 projects (now → near-term)

The current flat-list format scales to this range without needing filters. The main work is:

- Correctly sorted into two collections (Investigations / Projects)
- Internally organized within Projects (3 labeled sections)
- Cross-linked between related pieces

You do not need tags-based filtering, search, or thematic browse pages at this scale. These would be overengineering.

### For 20–30 projects

Consider thematic groupings *within* Investigations. Something like visible section breaks: **Environment & Climate** (Floodlines, Power-Shift, Between the Reefs, Invisible River when elevated) | **International Development** (Trade Winds, Tico-nomics, Aid Ledger, Island Time) | **Urban Systems** (Capital Crashpad, Capital Complaints, DC Shady Streets when elevated). These are loose and can overlap — the goal is wayfinding, not taxonomy.



If the Projects page grows to 15+ entries, a simple filter by tag (geospatial / machine learning / R / Python / personal) might genuinely help employers. The tag metadata is already in the HTML; it would take modest JavaScript to make them functional.

### For 30–40 projects

At this scale, the homepage can no longer feature individual projects meaningfully. The homepage should shift from "Featured Projects" to a brief oriented view of the two collections: a few representative examples from Investigations, a few from Projects, with clear paths to each full collection. The homepage becomes an editorial introduction rather than a project list.



Consider an **About the Work** page at this scale — a single page that explains the range, the methods, the subject areas — which lets the homepage stay brief and each collection page stay focused.

### What to implement now to make expansion easy

1. **Consistent project metadata in HTML**: every project card should have the collection it belongs to in a data attribute or class. This makes future filtering trivial.
2. **A clear related-work pattern** on project pages: even if it's manual now, the HTML pattern should be consistent so it can be automated later.
3. **Don't add more nav items.** Five is the right ceiling. Additional collections or categories should live as sections within Investigations or Projects, not as new nav items.

---

## 8. Implementation Roadmap

### Do now (structural, high-impact, low-effort)

**1. Add Floodlines and Capital Crashpad to the Investigations page.**\
They already have portfolio pages at `/workshop/floodlines.html` and `/workshop/capital-crashpad.html`. They simply need cards on the Investigations page. This single change most improves the professional portfolio.



**2. Rename "Studies" to "Investigations" in the navigation.**\
Rename the nav item and the page h1 and meta title. The URL can stay `/studies.html` to preserve any existing links.



**3. Remove the "PERSONAL PROJECTS" section break from the homepage.**\
Either remove Walk to Mordor and Waypoints from the homepage and replace them with a "range" glimpse section, or keep them but drop the apologetic label. If they're on the homepage, treat them as interesting work, full stop.



**4. Remove the toolkit mention from the homepage blockquote.**\
"Built with Python, R, SQL, and JavaScript" belongs on About or Hire, not the front door.



**5. Add minimal cross-links to project pages.**\
Each investigation page should link to 2–3 related investigations at the bottom. Even hardcoded links are better than nothing.

### Do soon (medium effort, significant improvement)

**6. Reorganize the Archive/Projects page into the three sections** (Personal Explorations / Technical Demonstrations / Early Work).\
The existing section-break pattern and CSS already supports this; it's content work, not engineering.



**7. Update the Archive page navigation label to "Projects."**\
More accurately describes what's there; less storage-room energy.



**8. Add a brief editorial opening to the Investigations page.**\
3–4 sentences describing what this body of work is. Currently the page jumps straight to "FIELD NOTES" without orientation.



**9. Revise the homepage CTA structure.**\
"Explore More →" is weak. Replace with "[Investigations]" and "[Projects]" as the primary discovery CTAs, so visitors have immediate orientation paths.



**10. As each upcoming investigation is published, add it to the Investigations page immediately.** Don't let new investigations accumulate on GitHub without a portfolio page. Recency signals active work.

### Defer until growth requires it

**Tags-based filtering** — not needed until 20+ projects per page.\
**Thematic browse page or index** — not needed until Investigations has 15+ entries.\
**Homepage redesign** — the current format holds up well until 30+ total projects.\
**CMS, search, or database** — not warranted for a static site at this scale.

---

## Final Note

The portfolio is better than its architecture suggests. The mismatch between the quality of the work and the organization that presents it is entirely fixable with a few carefully chosen changes — most of them editorial rather than technical.



The single most important change: get Floodlines and Capital Crashpad onto the Investigations page. Everything else is refinement.



The site's real competitive advantage isn't its tools or its visual design — it's the quality of the analysis and the honesty and specificity of the writing. The architecture's job is to get out of the way and let that work be found.