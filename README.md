# NASA CMR: Structure and Shape

Live at **[sdiggs.github.io/nasa-kg](https://sdiggs.github.io/nasa-kg)**

Two ways of looking at how NASA's Common Metadata Repository (CMR) is put together, and what that says about how the agency's Earth science data is described, organized, and kept. Both are single HTML files with the data embedded. No server, no dependencies, no network access needed once loaded.

They answer different questions, so it's worth knowing which one you want.

## Shape explorer

Four linked panels over all 11,912 collections held by the 23 providers that appear in the ETH Zürich copy. Twenty-six axes: provider, processing level, science keyword, collection progress, declared size, start decade, platform, instrument, and the presence or absence of a DOI, an abstract, a landing page, variables, and subsetting services. Click any bar and every panel filters at once.

Use it for questions with a numerator and a denominator. How much of this provider declares a size. Which processing levels never appear alongside which keyword categories. Where the fill rates thin out. The cross-tab is the panel worth sitting with, and the empty cells carry as much information as the full ones.

## Observing system graph

The same catalog inverted. Collections become the edges rather than the nodes, so each one is read as an observation that a provider, a platform, an instrument, a project, a processing level and a set of GCMD keywords all co-occur. What's drawn is 2,455 entities and 6,356 weighted links: the observing system as the metadata describes it, rather than a file listing.

It opens on a core of 65 nodes and grows by touch. Any node with a white ring has hidden neighbors waiting. Search pulls a platform, instrument, or project in from anywhere in the graph. Double-click pins a node so the layout settles around it.

Use it for questions about adjacency. What else does this instrument feed. Which archive sits behind this platform. How far does a mission's footprint spread across providers and keywords.

## Where the numbers come from

CMR's public search API, pulled 2026-08-19, compared against an inventory of the ETH Zürich copy dated 2026-05-23. Counts come from CMR itself. GCMD keyword casing is normalized, since the same controlled term appears in the catalog in more than one form.

## Three things worth knowing before you read anything into it

**A granule is a count of files, not a measure of volume.** Median granules per collection runs from 5 at one provider to over 190,000 at another. Any ranking that treats a collection or a granule as a unit of consistent size is comparing objects that aren't alike.

**Half the catalog declares no size.** 50.6% of collections carry any archive size, and the fill rate runs opposite to volume: the providers holding the heaviest data declare the least. Byte totals shown here are what CMR states, which is a floor and not an estimate.

**Identifiers move.** 15.6% of the concept IDs in the May 2026 ETH inventory no longer resolve, almost all of them re-registered under new IDs at cloud provider codes during the migration off the older on-premises systems. The data survived. The identifiers didn't. Anything keyed on a CMR concept ID has a shelf life.

## Status

Exploratory, not a finding. These are instruments for looking, built to support work on climate data continuity at the New York Climate Exchange and the Keeling Curve Foundation. Figures are as pulled on the dates above and will drift. A combined entry point offering both interfaces is planned.

Stephen C. Diggs
