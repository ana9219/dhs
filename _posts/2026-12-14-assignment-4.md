---
layout: single
title: "Assignment 4"
excerpt: "By Sara Alremeithi and Alyaa Alzahmi"
tagline: "Mapping Saint Vincent and the Grenadines"
date: 2026-12-14
show_date: true
read_time: true
toc: true
toc_label: "Contents"
toc_sticky: true
header:
  teaser: /assets/images/stvincent.png
  overlay_image: /assets/images/stvincent.png
  overlay_filter: 0.5
---

## Introduction

## 1. Choosing our country and research

To choose our country, we knew we wanted to work on a country in the Caribbean. After some research, we initially settled on Grenada. But when we looked at it on Google Maps, we noticed other countries nearby that we knew nothing about. We chose Saint Vincent and the Grenadines because it looked interesting and was completely new to us.

Before forming our question, we did some background reading, mainly in [Britannica](https://www.britannica.com/place/Saint-Vincent-and-the-Grenadines/Independence). Here is what we found:

- It is a multi-island country made up of the main island, Saint Vincent, and the northern Grenadines, including Bequia, Mustique and Union Island.
- The islands were originally inhabited by Arawak and Carib peoples.
- The French and British fought over the islands for a long time. Britain eventually gained control, and the economy was built on plantations where enslaved Africans were forced to produce sugar, cotton and coffee.
- The country gained independence from Britain in 1979 and is a member of the Commonwealth.
- Today, the economy relies on agriculture and tourism

One thing that stood out in our reading was La Soufrière, the active volcano on the main island of Saint Vincent. It has erupted several times ([Britannica](https://www.britannica.com/place/Soufriere-volcano-Saint-Vincent)):

- **1812 and 1902:** Violent eruptions. The 1902 eruption caused major damage and killed around 1,600 people.
- **1971–1972:** A series of mild eruptions, with no reported damage.
- **1979:** Nearby communities were evacuated. Nobody died, but farmland was badly damaged.
- **2020–2021:** After months of slower activity, [explosive eruptions took place from 9 to 22 April 2021](https://www.nature.com/articles/s41467-022-31901-4.pdf). [More than 20,000 people had to leave their homes](https://www.middlebury.edu/college/media/13711).

This made us wonder why people still live near the volcano, and how close their homes are to it.

## 2. Choosing our question

### Our first ideas

Before looking at the dataset, we had a few ideas of what we wanted to explore, such as agriculture, elevation and bodies of water. We then downloaded the GeoNames file for Saint Vincent and the Grenadines.

### Asking Claude what is in the data

We uploaded the file to Claude and gave it this prompt:

```
This is the GeoNames dataset for Saint Vincent and the Grenadines. Describe the main human and physical geography features in it. What is common, what is rare, and how many of each are there?
```

Claude counted 691 places. About two thirds are natural features and one third are human ones.

![Table of physical features, led by 180 bays and coves, 82 points and 53 islands and islets]({{ "/assets/images/a4-physical.png" | relative_url }})
*Figure 1. Claude's count of the physical features.*

![Table of human features, led by 165 towns, villages and neighbourhoods]({{ "/assets/images/a4-human.png" | relative_url }})
*Figure 2. Claude's count of the human features.*

There are more bays and coves than settlements, which shows how much the sea dominates this dataset. No schools, churches or shops are listed, which probably says more about what GeoNames records than about the country itself.

### Seeing the data in Kepler

Next, we wanted to see the places on a map. The GeoNames file is a TXT file, so we first converted it to CSV using Google Sheets. When we uploaded it to kepler.gl, it showed 690 rows instead of 691. The file has no header, so Kepler had used the first place as the column names. We added the column names ourselves and uploaded it again.

![Satellite map with dots around the coast of Saint Vincent and in small clusters through the Grenadines]({{ "/assets/images/kepler1.png" | relative_url }})
*Figure 3. Our first map in kepler.gl, coloured by parish.*


<iframe src="{{ "/assets/maps/kepler-slider.html" | relative_url }}" width="100%" height="900" style="border:0" title="Slider comparing two maps of Saint Vincent and the Grenadines, one coloured by parish and one by type of feature"></iframe>
*Figure 3. Drag the slider to compare our two kepler.gl maps. Left: coloured by parish. Right: coloured by type of feature. Data from GeoNames.*

We first coloured the map by parish. It showed that places on the main island are mostly around the edge, with far fewer in the mountainous middle, while the Grenadines appear as a chain of small clusters to the south. However, we could not tell a village from a bay. Colouring by parish also hid many places in the Grenadines, because they have no parish in the file.

We then changed the colours to show the type of feature, and the missing places appeared. On the main island, settlements follow the coast, but many are also further inland. In the Grenadines, most of the dots are water and land features, and the few settlements are on small islands, so they are never far from the sea. We also noticed a yellow dot alone in the mountains. When we checked the data, it was two hotels with the same coordinates, which are almost certainly wrong.

The map still had problems. The dark red and purple dots are hard to see against the dark sea, and it shows every type of feature at once. It gave us an idea of the pattern, but it could not tell us how far each settlement is from the sea. This is what we wanted our own map to do.


### What surprised us

What surprised us most was how different the main island is from the Grenadines. Each has a similar number of places, about 350 and 330, but they are very different kinds of places. The main island has 142 settlements and all 47 rivers and streams. The Grenadines have only 23 settlements and no rivers listed, but 123 of the 180 bays and coves.

### Narrowing it down

We ruled out two ideas. Agriculture is important to the economy, but no places in the file are categorised as farms or plantations. We also considered hotels, because we had mapped them in Fiji in class, but the dataset only has 8.

Claude suggested three topics: the volcano, water, and the differences between the main island and the Grenadines. We chose the differences because they had surprised us the most. We then asked Claude for ways to narrow this down, and decided to focus on the sea. Our question became:

> **Do people in the Grenadines live closer to the sea than people on the main island?**

## 3. Making our maps

### Map 1: Where are the villages and the bays?

We wanted to start simple, with only the two features in our question.

**Prompt 1 - First map (Claude)**

```
Using this GeoNames file, make an interactive map of Saint Vincent and the Grenadines with 2 layers: settlements, and bays and coves. Use a free satellite base map and add a legend. Make it one self-contained HTML file.
```

<iframe src="{{ "/assets/maps/map1-settlements-bays.html" | relative_url }}" width="100%" height="600" style="border:0" title="Map of settlements and bays in Saint Vincent and the Grenadines"></iframe>
*Figure 4. Our first map, with 165 settlements in orange and 180 bays and coves in blue.*

This was already clearer than our Kepler map because it only shows what we need. In the Grenadines, the orange and blue dots are almost on top of each other. On the main island, some orange dots are far from any blue one. However, we still had to guess the distances by eye, and where there are many dots, they cover each other. We wanted the map to show the distance itself.

### Map 2: Threads to the Sea

Next, we wanted to see the distances instead of guessing them.

**Prompt 2 - Drawing the threads (Claude)**

```
Draw a line from each settlement to its nearest bay or cove, and show the distance when I click on it. Make the long lines stand out.
```

<iframe src="{{ "/assets/maps/map2-threads-to-the-sea.html" | relative_url }}" width="100%" height="650" style="border:0" title="Map with a line from each settlement to its nearest bay or cove"></iframe>
*Figure 5. Each line joins a settlement to its nearest bay or cove. Click on a line to see the distance.*

The difference was clear straight away. In the Grenadines the lines are so short that we had to zoom in to see them. The typical (median) distance is 0.3 km, compared with 1.4 km on the main island. The longest line starts at Hollow Acres, a village 509 metres up in the mountains and 7 km from the nearest bay.

However, when we looked closer, something was wrong. Some of the longest lines start on the coast. Georgetown is on the east coast, but the map says it is 5.2 km from a bay. This is because the file has no bays or coves on that coast between Sandy Bay and Colonarie Bay, a gap of about 13 km. This was misleading. We thought we were measuring how far people live from the sea, but we were really measuring how far they live from a bay that someone had named and added to GeoNames.

### Map 3: Fixing the threads

To fix this, we needed more places that mark the coast, not only bays.

**Prompt 3 - Correcting the map (Claude)**

```
Some villages on the coast look far from the sea because there are no bays listed near them. Use all the coastal places instead, like points, beaches, harbours and river mouths. Let me switch between the old and new version.
```

<iframe src="{{ "/assets/maps/map3-threads-corrected.html" | relative_url }}" width="100%" height="700" style="border:0" title="Map of the distance from each settlement to the coast, with a switch between bays only and all coastal places"></iframe>
*Figure 6. The corrected map. Use the switch at the top to compare the two versions.*

The map now uses 327 coastal places instead of 180. The biggest change is on the east coast, where Georgetown went from 5.2 km to about 360 metres. The results also changed:

| Settlements within 1 km | Bays only | All coastal places |
|---|---|---|
| Main island | 38% | 56% |
| Grenadines | 91% | 100% |

Our answer stayed the same: people in the Grenadines do live closer to the sea. But the gap is smaller than our first version suggested. If we had stopped at Map 2, we would have exaggerated the difference without knowing it.

The corrected map also showed us who really lives inland. There are 21 settlements more than 3 km from any coastal place. All of them are on the main island, and all are at least 150 metres high.

This version is still not perfect. GeoNames stores each river as a single dot, usually near its mouth, so these distances are estimates and not exact measurements to the coastline.

### Map 4: Bringing in the mountains

Elevation was one of our first ideas, and Map 3 gave us a reason to come back to it.

**Prompt 4 - Adding elevation (Claude)**

```
Now add elevation. Show each settlement by how far it is from the sea and how high up it is, next to the map. When I click on a village in one, show it in the other.
```

<iframe src="{{ "/assets/maps/map4-sea-and-mountains.html" | relative_url }}" width="100%" height="650" style="border:0" title="Map and chart showing how far each settlement is from the coast and how high up it is"></iframe>
*Figure 7. Each settlement on the map and on a chart of distance and height. Click on one, or search for a village by name.*

The chart shows two very different ways of living on these islands. The Grenadines are squeezed into the bottom corner: every settlement is close to the sea, and only one is above 100 metres. The main island spreads across the whole chart. Its settlements within 1 km of the coast have a typical (median) height of about 24 metres, while those more than 3 km away are at about 250 metres. On Saint Vincent, moving away from the sea usually means moving up.

There are exceptions, and they were the most interesting part. Falls of Baleine is less than 1 km from the coast but 284 metres high. When we looked it up, we found that it is a waterfall, not a village, even though GeoNames lists it as a populated place. This reminded us of the Acropolis, which was classified as a hill in the Greek data we used for Assignment 1. Six settlements are also missing from the chart because the file has no elevation for them.
