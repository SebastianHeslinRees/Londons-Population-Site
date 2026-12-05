---
title: Components of change
description: Births, deaths and migration
section: Demography
navLabel: Components of change
---

<script>
import Chart from "$lib/components/charts/Chart.svelte";
import { figures, compare, formatNumber, formatRounded, formatSigned } from "$lib/data/london";

const { year, births, deaths, naturalChange, domestic, international } = figures;
const absCompare = (now, prev) => compare(Math.abs(now), Math.abs(prev));
</script>

## Components of Change

Births, deaths and migration form the components of population change.

The {year} mid year estimate value for births was {compare(births.now, births.prev)} than that in {year - 1}, and for deaths {compare(deaths.now, deaths.prev)}. The consequent value for natural change (births - deaths) was {compare(naturalChange.now, naturalChange.prev)} than in {year - 1}.

<Chart
 title="Births and deaths, London"
 subtitle="Annual births and deaths (persons)"
 dataset="london_births_deaths"
 byline="GLA City Intelligence"
 />

<Chart
 title="Natural change, London"
 subtitle="Births minus deaths (persons)"
 dataset="london_natural_change"
 byline="GLA City Intelligence"
 />

At {formatSigned(domestic.now)}, the net outflow of domestic migration (migration within the UK) was {absCompare(domestic.now, domestic.prev)} than the {year - 1} value, and still significantly lower than the peak net outflow of {formatNumber(Math.abs(figures.peakDomesticOutflow.value))} in {figures.peakDomesticOutflow.year}.

<Chart
 title="Net migration, London"
 subtitle="Net international, domestic and total migration (persons)"
 dataset="london_net_migration"
 byline="GLA City Intelligence"
 />

<Chart
 title="Net migration by 5-year age band, London, mid-2025"
 subtitle="Net domestic and international migration (persons)"
 note="Positive and negative components are shown on opposite sides of zero."
 dataset="london_net_migration_by_age"
 byline="GLA City Intelligence"
 />
