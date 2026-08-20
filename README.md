# NASA CMR: Structure and Shape

Live at **[sdiggs.github.io/nasa-kg](https://sdiggs.github.io/nasa-kg)**

Two browser tools for looking at how NASA's Common Metadata Repository (CMR) is put together, and what that says about how the agency's Earth science data is described, organized, and kept. Both are single HTML files with the data embedded. No server, no dependencies, no network access needed once loaded.

## What's here

**Shape explorer.** All 11,912 collections held by the 23 providers that appear in the ETH Zürich copy, across 26 axes: provider, processing level, science keyword, collection progress, declared size, start decade, platform, instrument, and the presence or absence of a DOI, an abstract, a landing page, variables, and subsetting services. Click any bar to filter every panel at once. The cross-tab panel is the useful one, and the empty cells carry as much information as the full ones.

**Structural map.** The same holdings as a graph: organizations above provider codes, provider codes above collections, with node area proportional to granule count. Provider codes aren't institutions, so several codes roll up to one archive, mostly because cloud migrations were given their own codes beside the original on-premises ones.

## Where the numbers come from

CMR's public search API, pulled 2026-08-19, compared against an inventory of the ETH Zürich copy dated 2026-05-23. Granule and collection counts come from CMR itself. Themes are assigned by a keyword heuristic on collection titles and are a triage aid, not an authoritative classification; the GCMD science keyword tree is the real thematic structure and appears separately.

## Three things worth knowing before you read anything into it

**A granule is a count of files, not a measure of volume.** Median granules per collection runs from 5 at one provider to over 190,000 at another. Any ranking that treats a collection or a granule as a unit of consistent size is comparing objects that aren't alike.

**Half the catalog declares no size.** 50.6% of collections carry any archive size, and the fill rate runs opposite to volume: the providers holding the heaviest data declare the least. Byte totals shown here are what CMR states, which is a floor and not an estimate.

**Identifiers move.** 15.6% of the concept IDs in the May 2026 ETH inventory no longer resolve, almost all of them re-registered under new IDs at cloud provider codes during the migration off the older on-premises systems. The data survived. The identifiers didn't. Anything keyed on a CMR concept ID has a shelf life.

## Status

Exploratory, not a finding. These are instruments for looking, built to support work on climate data continuity at the New York Climate Exchange and the Keeling Curve Foundation. Figures are as pulled on the dates above and will drift.

Stephen C. Diggs
