# Radon exposure data and lung-cancer risk estimates (checked)

**This is not medical advice.** Read the disclaimer in the repository README. A finding here is evidence to weigh, not a verdict.

Dec 7, 2026 research output, reviewed by the vps3 OpenBot final check on 13 Dec 2026: **PASS WITH FLAGS**.

## Summary

EPA estimates radon is responsible for about 21,000 lung cancer deaths each year, about 2,900 among never-smokers, and is the leading cause of lung cancer among non-smokers; WHO (as quoted by EPA) says radon causes up to 15% of lung cancers worldwide. County-level exposure data sources are the EPA Map of Radon Zones, CDC Tracking Network radon testing data, and LBNL county-mean predictions.

## Verified findings

- **1. EPA Map of Radon Zones | US EPA**
  - Quote: "The U.S. Environmental Protection Agency (EPA) created this map to identify areas with the potential for elevated indoor radon levels. ... Zone 1 (red zones) | Highest potential; average indoor radon levels may be greater than 4 pCi/L (picocuries per liter)(150 becquerels per cubic meter (Bq/m 3)) | ... Zone 2 (orange zones) | Moderate potential; average indoor radon levels may be between 2 and 4 pCi/L (75 -150 Bq/m 3) | ... Zone 3 (yellow zones) | Low potential; average indoor radon levels may be less than 2 pCi/L (75 Bq/m 3) | ... The Map of Radon Zones was developed in 1993 to identify areas of the U.S. with the potential for elevated indoor radon levels. ... The Map of Radon Zones was developed using data on indoor radon measurements, geology, aerial radioactivity, soil parameters, and foundation types. EPA recommends that this map be supplemented with any available local data in order to further understand and predict the radon potential for a specific area. ... The map should not be used to determine if a home in a given zone should be tested for radon. Homes with elevated levels of radon have been found in all three zones. ... You can download this information as XLS or JSON: Text Version - Radon Zones Map (xls) (643.5 KB, September 2025); Radon Zones (JSON) text version (json). Table columns: County,State | COUNTY LABEL | STATE | Region | Zone."
  - Opened: full text
  - Source: [US EPA, OAR](https://epa.gov/radon/epa-map-radon-zones-0)
- **2. Radon Testing | Tracking Program | CDC**
  - Quote: "The Tracking Network has radon testing data at the state and county level for most of the continental United States. The data on the Tracking Network come from some Tracking Program-funded states and several national radon testing laboratories. ... Data available include: Number of buildings tested; Number and percent of pre-mitigation tests by radon level; Median pre-mitigation radon levels in tested buildings; Maximum pre-mitigation radon levels in tested buildings. ... Use the Data Explorer to create custom maps, tables, and charts. View data in simple Quick Reports. Get machine-readable data through the Application Program Interface (API)."
  - Opened: full text
  - Source: [CDC](https://www.cdc.gov/environmental-health-tracking/php/data-research/radon-testing.html)
- **3. Predictions and Maps of County Mean Indoor Radon Concentrations in the Mid-Atlantic States | Energy Technologies Area**
  - Quote: "Journal Article. Date Published 06/1997. ... Measured surface radium content, geologic province information, information on the fraction of homes with basements and with living-area basements, and measurements from the EPA/State Residential Radon Surveys, were used in a Bayesian mixed effects regression to predict the distributions of short-term winter and annual living-area average radon concentrations by county in the mid-Atlantic states. ... Predicted county geometric means are subject to standard errors of 15% to 30% for typical counties. ... Journal Health Physics. Volume 72. Issue 6. Year of Publication 1997. URL http://journals.lww.com/health-physics/Abstract/1997/06000/Predictions_and_Maps_of_County_Mean_Indoor_Radon.8.aspx"
  - Opened: abstract only
  - Source: [Price, Phillip N](https://eta.lbl.gov/publications/predictions-and-maps-county-mean)
- **4. Health Risk of Radon | US EPA**
  - Quote: "Radon is the number one cause of lung cancer among non-smokers, according to EPA estimates. Overall, radon is the second leading cause of lung cancer. Radon is responsible for about 21,000 lung cancer deaths every year. About 2,900 of these deaths occur among people who have never smoked. ... (2009) The World Health Organization (WHO) says radon causes up to 15% of lung cancers worldwide."
  - Opened: full text
  - Source: [US EPA, OAR](https://epa.gov/radon/health-risk-radon)

## Review flags (vps3 OpenBot final check, 13 Dec 2026)

**Contradictions**
- None between the embedded records and the re-opened pages. Quotes are verbatim, including CDC's "most of the continental United States" hedge.
- Source-internal unit quirk the output reproduces faithfully: EPA's Bq/m³ values are threshold labels, not exact conversions (4 pCi/L ≈ 148, 2 pCi/L ≈ 74; the page prints 150 and 75, and Zone 3 reads "<2 pCi/L (75 Bq/m3)"). Do not convert these numbers back and forth in any derived figure.
- Same page pairs 21,000 deaths (EPA 2003) with BEIR VI's "about 15,000" and gives an uncertainty band of 8,000 to 45,000. The notes keep only 21,000 and drop the band, so any output figure should carry the range.
- CDC separates two indicators: lab data are pre-mitigation only; state data also include post-mitigation results. The notes' measure list is the lab list, so "post-mitigation" data exist only for state-supplied records.
**Citation problems**
- Main issue: no numbered output was embedded, so the Dec 7 claims cannot be matched one to one. This is a packet defect, not an error in the four records.
- Entry 3's DOI and PMID are not on the LBNL page, but the article has them: Health Phys 1997 Jun;72(6):893-906, doi 10.1097/00004032-199706000-00008, PMID 9169931. The note "no DOI printed on page" is accurate about the page, incomplete about the paper.
- The "Cohen/Harvard county estimate" line has no citation and no author identity I can check. Cohen's county radon papers are indexed (for example J Radiol Prot 2000, Health Phys 2000) and are usually University of Pittsburgh, so a "Harvard" attribution would need its own source.
- Author line for entries 1, 2 and 4 is "US EPA, OAR" / "CDC", correct as printed. Entry 2's content source is CDC's National Center for Environmental Health, not named in the record.
- The French query is asserted as executed ("IRSN commune-level zoning exists") but no French page was opened, so that assertion is unverified; it is correctly excluded from the source list.
**Scope**
- Entries 1 and 4 describe potential and risk estimates, not measured indoor levels; the zone map explicitly must not decide whether one home is tested, and all three zones contain elevated homes.
- Entry 2 counts tests (buildings tested, share by level), not prevalence, covers most of the continental US only, and the page gives no measurement years, only a page date.
- Entry 3 is a 1997 prediction for mid-Atlantic counties with 15 to 30 percent standard errors, not a national measured dataset.
- Keep "NOT FOUND" scoped as the notes word it (not found among opened sources). Cohen-type county work does exist in PubMed, so a broader "does not exist" reading would be wrong.
- Nothing here supports a causal claim about county cancer rates; the sources are exposure maps, testing counts and risk estimates.
