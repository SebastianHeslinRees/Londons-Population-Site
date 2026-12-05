---
title: Age structure of the population
description: London's population by age
section: Demography
navLabel: Age structure of the population
---

<script>
import Chart from "$lib/components/charts/Chart.svelte";
import PopulationPyramid from "$lib/components/charts/PopulationPyramid.svelte";
import { figures, formatPercent, formatRounded } from "$lib/data/london";

const { year, primarySchoolAge, secondarySchoolAge, older } = figures;
</script>

## Age structure of the population

The median age was {figures.medianAge}.

- {formatRounded(figures.under18)} people were aged under 18
- {formatRounded(figures.aged18to64)} people were aged 18 to 64
- {formatRounded(older.now)} people were aged 65 and over, {formatPercent(figures.olderShare)} of the population (compared with {formatPercent(figures.olderShareEarliestYear)} in 2011)

The population pyramid below shows the same population broken down into 5-year age bands and split by sex. Use the slider to see how the structure has changed since 2011.

<PopulationPyramid
 title="Age structure, London"
 subtitle="Population by 5-year age band and sex (persons)"
 byline="GLA City Intelligence"
 />


The second chart shows how the numbers of primary school age children (5 to 10), secondary school age children (11 to 15) and people aged 65 and over have changed since 2011. The number of primary school age children peaked at {formatRounded(primarySchoolAge.peak.value)} in {primarySchoolAge.peak.year} and the number of secondary school age children peaked at {formatRounded(secondarySchoolAge.peak.value)} in {secondarySchoolAge.peak.year}.

<Chart
 title="Population by age group, London"
 subtitle="Primary school age, secondary school age and aged 65 and over (persons)"
 dataset="london_age_groups"
 byline="GLA City Intelligence"
 />

## Future Updates

ONS publishes new mid-year estimates each year.

If you are interested in how the GLA projects London's future population, information about the population projections service can be found [here](https://apps.london.gov.uk/analysis/population-projections/).

The full ONS mid-year population estimates release and back series can be found on the ONS website: [https://www.ons.gov.uk/peoplepopulationandcommunity/populationandmigration/populationestimates](https://www.ons.gov.uk/peoplepopulationandcommunity/populationandmigration/populationestimates).

For information relating to London's population see the demography pages of the London Datastore: [https://data.london.gov.uk/demography/](https://data.london.gov.uk/demography) or email [demography@london.gov.uk](mailto:demography@london.gov.uk).

