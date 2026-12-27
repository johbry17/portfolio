# Standard: GitHub Repository Descriptions & Topics

Use this standard when creating or revising a GitHub repository's short
description and topic tags. These are repository-level metadata, not
portfolio copy and not a substitute for the README.

Their purpose is to make a repository immediately understandable,
searchable, and accurately categorized---especially to someone
encountering it through GitHub search, a profile, or a topic page.

A repository has two complementary metadata elements:

1.  **Description:** a concise, plain-language explanation of what the
    repository contains or does.
2.  **Topics:** a selective set of GitHub topic tags that classify the
    project's subject, methods, technologies, and intended domain.

The description explains the repository. Topics help people and GitHub
categorize and discover it.

------------------------------------------------------------------------

## 1. Repository description

Write one concise sentence, usually around 15--30 words. GitHub's
description field is short-form metadata; it should not become a
miniature README.

### What it should communicate

Prioritize the following, as relevant:

-   **Project identity:** what the repository is or what it builds.
-   **Subject or purpose:** the question, problem, domain, or experience
    it addresses.
-   **Distinctive approach or result:** the analysis, application,
    dataset, map, model, or other contribution that makes it specific.
-   **Principal technology:** include one or two technologies only when
    they materially clarify the implementation or are useful to the
    intended technical audience.

A useful general pattern is:

> A \[type of project\] \[investigating/building/mapping\] \[specific
> subject or purpose\], using \[distinctive approach or principal
> technologies\].

This is a guide, not a fill-in-the-blanks template. Lead with the work,
not a generic phrase such as "A project that uses data to..."

### Editorial principles

-   Be specific enough that the repository is distinguishable from
    similarly named projects.
-   Describe what is actually in the repository---not merely the broader
    subject of the published project.
-   Use direct, active language.
-   Prefer concrete nouns and verbs over promotional language.
-   Include scope or geography when it materially identifies the work.
-   Mention the analytical or technical approach when it helps readers
    understand the repository.
-   Keep the description useful independently of the README.
-   Use terminology that a relevant person might search for.

### Accuracy

Descriptions must reflect the repository's actual state and contents.

-   Distinguish an analysis from an application, prototype, dashboard,
    data pipeline, or interactive visualization.
-   Do not claim a repository is reproducible unless its dependencies,
    data access, and instructions support that claim.
-   Do not imply real-time operation, completeness, production
    readiness, or ongoing maintenance unless true.
-   Do not turn association into causation.
-   Do not describe a model as making reliable forecasts when it only
    demonstrates a prediction workflow.
-   Do not imply that a project informs or improves a real-world
    decision unless that use is established.
-   For unfinished or experimental repositories, describe the work
    honestly without apologizing for its status.

### Avoid

-   "This repository contains..." unless that wording is genuinely the
    clearest option.
-   "A data-driven project exploring..." when a more concrete
    description is possible.
-   Generic claims such as "uncovering insights," "driving impact,"
    "leveraging technology," or "solving complex problems."
-   A list of every language, package, API, or framework.
-   Repeating the repository title without adding useful information.
-   Reproducing the portfolio subtitle verbatim when it is written for a
    different audience or purpose.
-   Overly clever phrasing that sacrifices clarity.
-   A long description that truncates in GitHub's repository listings.

### Relationship to portfolio copy

The GitHub description and portfolio description may cover the same
project, but they serve different contexts.

-   **Portfolio subtitle:** an editorial hook designed to invite
    exploration.
-   **Portfolio short description:** an accessible explanation of the
    project.
-   **GitHub description:** a compact technical orientation to the
    repository itself.
-   **README:** the fuller introduction, evidence summary, technical
    gateway, and reproduction guide.

Reuse strong language when it works, but adapt it to the repository's
contents and audience. Do not force the GitHub description to carry the
project's entire story.

------------------------------------------------------------------------

## 2. GitHub topics (pills)

Topics are GitHub's repository classification tags. They improve
browsing and discovery by associating a repository with relevant subject
areas, methods, technologies, and communities.

Choose topics deliberately. The objective is not to maximize the number
of tags; it is to make the repository discoverable through the terms
most relevant to its actual contents.

### Recommended range

Use approximately **5--10 topics** for a typical portfolio repository.

-   A focused project may need only 4--6.
-   A multidisciplinary project may justify 8--10.
-   Add more only when each topic contributes a distinct and useful
    discovery route.
-   Do not fill the available topic allowance simply because GitHub
    permits it.

### Topic categories

Select from these categories as appropriate. A project does not need a
topic from every category.

1.  **Primary subject or domain**
    -   Examples: `tourism`, `economic-development`, `climate-risk`,
        `energy`, `public-policy`, `human-resources`, `travel`.
2.  **Geography or population**
    -   Examples: `costa-rica`, `vermont`, `washington-dc`,
        `us-virgin-islands`, `small-island-developing-states`.
    -   Use geographic topics when place is central to the repository,
        not merely because it appears in the data.
3.  **Analytical method or capability**
    -   Examples: `data-analysis`, `data-visualization`, `geospatial`,
        `gis`, `machine-learning`, `time-series`,
        `statistical-analysis`, `data-storytelling`.
4.  **Principal language or technology**
    -   Examples: `python`, `r`, `javascript`, `sql`, `leaflet`, `d3`,
        `ggplot2`, `postgresql`, `quarto`, `tensorflow`.
5.  **Distinctive dataset, platform, or ecosystem**
    -   Examples: `openstreetmap`, `our-world-in-data`, or a relevant
        public-data platform, where it is central to the project.

The categories are a selection aid, not a required formula. Subject and
method are usually more informative than a long inventory of
implementation details.

### Selection priorities

When deciding whether to include a topic, ask:

-   Would someone interested in this subject reasonably search or browse
    this topic?
-   Does the topic describe a meaningful part of the repository?
-   Does it add information not already conveyed by the other topics?
-   Is it a recognized GitHub topic with an established spelling?
-   Is it more useful than another topic competing for space?

Prioritize topics in roughly this order:

1.  The project's central subject or domain.
2.  Its defining analytical method or technical capability.
3.  The principal language or framework.
4.  Important geography, dataset, platform, or secondary domain.
5.  Supporting technologies only when they are distinctive or central.

This is a judgment framework, not a mandatory ordering rule.

### Vocabulary and formatting

-   Use established GitHub topics wherever possible rather than
    inventing near-synonyms.
-   GitHub topic names are lowercase and use hyphens for spaces.
-   Prefer the canonical topic spelling used by the relevant GitHub
    community.
-   Use `data-visualization` consistently rather than alternating with
    `data-visualisation`, unless there is a deliberate reason.
-   Prefer `geospatial` or `gis` according to the project's emphasis;
    include both only when they communicate meaningfully different
    aspects.
-   Use language topics such as `python` or `r` when the language is a
    substantial part of the repository.
-   Use framework or library topics only when the technology is central
    enough to help identify the project.
-   Use geography topics selectively. Avoid tagging every country or
    jurisdiction that appears in a dataset.

### Avoid

-   Broad, low-information topics such as `data`, `technology`,
    `programming`, or `analytics` when more specific topics are
    available.
-   Redundant combinations such as `data-analysis`, `data-analytics`,
    and `data-science` when they add no distinct meaning.
-   Multiple spellings or synonyms for the same concept.
-   Every package in the dependency file.
-   Technologies used only incidentally.
-   Topics that describe skills the repository does not meaningfully
    demonstrate.
-   Promotional, invented, or overly specific tags with little discovery
    value.
-   Tags added solely to make the repository appear more technically
    sophisticated.

### Consistency across repositories

Maintain a recognizable vocabulary across the portfolio's GitHub
repositories.

Use common topics consistently when projects genuinely share a subject,
method, or technology. This creates useful connections among
repositories and makes the profile easier to browse.

Consistency does not mean identical topic sets. A geospatial policy
study, a personal travelogue, and a machine-learning experiment should
not receive the same tags merely because they all use Python or
visualization.

Maintain a lightweight controlled vocabulary for recurring concepts, but
review it periodically. GitHub topics and community conventions can
change.

------------------------------------------------------------------------

## 3. How description and topics work together

The two elements should complement rather than duplicate one another.

  -----------------------------------------------------------------------
  Element                             Responsibility
  ----------------------------------- -----------------------------------
  **Description**                     Explain what this repository is,
                                      what it investigates or builds, and
                                      what makes it specific.

  **Topics**                          Classify the repository using
                                      recognizable subject, method,
                                      technology, and domain terms.
  -----------------------------------------------------------------------

The description should read naturally. Topics can be more taxonomic and
technical.

For example, a description might explain that a repository analyzes the
relationship between tourism dependence and the COVID-19 economic shock
across small island economies. Its topics can then identify `tourism`,
`economic-development`, `covid-19`, `r`, and `data-analysis` without
repeating that sentence in tag form.

Do not use the description as a keyword list. Do not use topics to
compensate for a vague description.

------------------------------------------------------------------------

## 4. Naming and metadata workflow

When asked to create or revise repository metadata:

1.  **Inspect the repository.** Use its README, code, data, outputs,
    project status, and structure where available. Do not rely solely on
    its portfolio page or name.
2.  **Identify the repository's actual purpose.** Determine whether it
    is primarily research, analysis, software, an application, a
    visualization, a prototype, or an experiment.
3.  **Draft the description.** Lead with the project and its distinctive
    subject or function. Add principal technologies only if useful.
4.  **Select topics.** Start with the most important subject and method,
    then add relevant technologies and contextual tags.
5.  **Check existing GitHub vocabulary.** Prefer established topics and
    canonical spellings. Do not assume a plausible phrase is an
    established topic.
6.  **Remove redundancy.** Each topic should contribute a distinct
    classification or discovery route.
7.  **Check accuracy and status.** Verify that all claims and technology
    tags reflect the actual repository.
8.  **Check portfolio consistency.** Reuse appropriate vocabulary across
    related repositories without making every repository identical.
9.  **Deliver a recommendation.** Provide the final description and a
    clean, copy-ready list of topics. Briefly explain any non-obvious
    choices or omissions.

When repository contents are unavailable, state what assumptions are
being made. Ask for the README or repository link if the distinction
materially affects the result.

------------------------------------------------------------------------

## 5. Final quality check

Before delivering repository metadata, confirm:

-   [ ] The description explains the repository clearly in one concise
    sentence.
-   [ ] It leads with the work rather than the technology stack.
-   [ ] It is specific, searchable, and accurate.
-   [ ] It describes the repository's actual contents and status.
-   [ ] The topics use established, correctly formatted GitHub
    terminology.
-   [ ] The topics cover the most useful subject, method, and technology
    categories.
-   [ ] No topic is redundant, incidental, misleading, or merely
    promotional.
-   [ ] The description and topics complement rather than repeat one
    another.
-   [ ] The metadata fits the project's identity and the broader
    portfolio vocabulary.

**The aim:** a repository that is immediately understandable, accurately
categorized, and discoverable by the people most likely to find its work
useful.
