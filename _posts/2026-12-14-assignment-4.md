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

Saint Vincent and the Grenadines is one country, but its islands are very different from each other. In this assignment, we used GeoNames data and Claude to map where its settlements are and how close they are to the sea, comparing the main island with the Grenadines. We made four maps, each one fixing or adding to the one before. Along the way, we learned that a map can look convincing and still be misleading, because it can only show what is in the data.

## 1. Choosing our country and research

To choose our country, we knew we wanted to work on a country in the Caribbean. After some research, we initially settled on Grenada. But when we looked at it on Google Maps, we noticed other countries nearby that we knew nothing about. We chose Saint Vincent and the Grenadines because it looked interesting and was completely new to us.

Before forming our question, we did some research about the country, mainly in [Britannica](https://www.britannica.com/place/Saint-Vincent-and-the-Grenadines). Here is what we found:

- It is a multi-island country made up of the main island, Saint Vincent, and the northern Grenadines, including Bequia, Mustique and Union Island.
- The islands were originally inhabited by Arawak and Carib peoples.
- The French and British fought over the islands for a long time. Britain eventually gained control, and the economy was built on plantations where enslaved Africans were forced to produce sugar, cotton and coffee.
- The country gained independence from Britain in 1979 and is a member of the Commonwealth.
- Today, the economy relies on agriculture and tourism.

One thing that stood out in our reading was La Soufrière, the active volcano on the main island of Saint Vincent. It has erupted several times ([Britannica](https://www.britannica.com/place/Soufriere-volcano-Saint-Vincent)):

- **1812 and 1902:** Violent eruptions. The 1902 eruption caused major damage and killed around 1,600 people.
- **1971–1972:** A series of mild eruptions, with no reported damage.
- **1979:** Nearby communities were evacuated. Nobody died, but farmland was badly damaged.
- **2020–2021:** Eruptions took place from 9 to 22 April 2021. More than 20,000 people had to evacuate their homes ([BBC](https://www.bbc.com/news/world-latin-america-56707956)).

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

<iframe src="{{ "/assets/maps/keplervc.html" | relative_url }}?v=2" width="100%" height="700" style="border:0" title="Interactive kepler.gl map of Saint Vincent and the Grenadines, comparing places coloured by parish and by type of feature"></iframe>
*Figure 3. Our interactive kepler.gl map. Drag the line to compare. Left: coloured by parish (`admin1`). Right: coloured by type of feature (`feature_class`). Data from GeoNames.*

The left side of the map is coloured by `admin1`, a column in the GeoNames file that stands for "first-level administrative division". This means the largest regions a country is divided into, like the emirates in the UAE. In Saint Vincent and the Grenadines, these regions are called parishes, and there are six: five on the main island and one for the Grenadines. The right side is coloured by `feature_class`, the column that says what type of place each one is, such as a settlement, a water feature or a hill.

When we dragged the line across the map, the first thing we noticed was that the type of feature side had many more dots, even though both sides use the same file. We checked the data to find out why. Every place has a `feature_class`, so every dot gets a colour. But 306 of the 691 places have nothing written in the `admin1` column, so Kepler had no value to colour them with and they did not appear. The places were always in the data, but our choice of colour decided whether we could see them or not.

### What surprised us

What surprised us most was how different the main island, St Vincent, is from the Grenadines. Each has a similar number of places, about 350 and 330, but they are very different kinds of places. The main island has 142 settlements and all 47 rivers and streams. The Grenadines have only 23 settlements and no rivers listed, but 123 of the 180 bays and coves.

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

This map shows us more clearly where the settlements and bays are. On the main island, the blue dots form a ring around the coast, and many of the orange dots sit close to it, especially around Kingstown in the south. Other orange dots are further inland, but the middle of the island is almost empty. In the Grenadines, we see the opposite: there is a lot of blue and very little orange, and the few settlements are almost touching the bays.

From this, it looks like most settlements are near the sea. How far each settlement is from the sea was still the question, so we wanted the next map to show it.

### Map 2: Threads to the Sea

**Prompt 2 - Drawing the threads (Claude)**

```
Draw a line from each settlement to its nearest bay or cove, and show the distance when I click on it. Make the long lines stand out.
```
<iframe src="{{ "/assets/maps/map2-threads-to-the-sea.html" | relative_url }}?v=2" width="100%" height="650" style="border:0" title="Map with a line from each settlement to its nearest bay or cove"></iframe>
*Figure 5. Each line joins a settlement to its nearest bay or cove. Click on a line to see the distance, or use the button to find Georgetown.*

The difference was clear straight away. In the Grenadines the lines are so short that we had to zoom in to see them. The typical (median) distance is 0.3 km, compared with 1.4 km on the main island. The longest line was on the main island which starts at Hollow Acres, a village 509 metres up in the mountains and 7 km from the nearest bay.

However, when we looked closer, something was strange. On the east coast of the main island, some of the longest lines run along the shore instead of coming from inland. These villages are already next to the sea, so why were their lines so long? We clicked on Georgetown, and the map said it is 5.2 km from a bay. Then we checked the data and found the reason: the file has no bays or coves on that coast between Sandy Bay and Colonarie Bay, a gap of about 13 km. So Georgetown's line goes all the way down the coast to Colonarie Bay.

This was misleading. We thought we were measuring how far settlements are from the sea, but we were really measuring how far they are from a bay that someone had added to GeoNames.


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

This version is still not perfect. GeoNames records river as a single dot, so these distances are estimates and not exact measurements to the coastline.

### Map 4: Bringing in the mountains

Elevation was one of our first ideas, and Map 3 gave us a reason to come back to it.

**Prompt 4 - Adding elevation (Claude)**

```
Now add elevation. Show each settlement by how far it is from the sea and how high up it is, next to the map. When I click on a village in one, show it in the other.
```

<iframe src="{{ "/assets/maps/map4-sea-and-mountains.html" | relative_url }}" width="100%" height="650" style="border:0" title="Map and chart showing how far each settlement is from the coast and how high up it is"></iframe>
*Figure 7. Each settlement on the map and on a chart of distance and height. Click on one, or search for a village by name.*

The chart shows how different the two places are. All the Grenadines dots are squeezed into the bottom left corner, so every settlement is close to the sea, and only one is higher than 100 metres. The main island dots are spread across the whole chart, and they go up as they move to the right. Settlements within 1 km of the coast are usually about 24 metres high, while the ones more than 3 km away are usually about 250 metres high. So on Saint Vincent, moving away from the sea usually means going up.

A few dots did not fit this pattern. The one that caught our attention was Falls of Baleine, which is less than 1 km from the coast but 284 metres high. When we looked it up, we found that it is actually [a waterfall](https://www.wondermondo.com/falls-of-baleine/), not a village, and it is only about 100 metres from the shore. So GeoNames has the wrong category. Six settlements are also missing from the chart because the file has no elevation for them.


## 4. Reflection

Muehlenhaus writes that prompting is about learning to "express design intent precisely enough that it can be delegated" (25). Map 2 showed us what happens when the intent is not precise enough. We asked for a line to the nearest bay, and that is exactly what we got. But what we really wanted to know was the distance to the sea. The map did what we said, not what we meant.

It also looked convincing. Claude first told us that the long lines showed villages far inland. After making the map, it pointed out that some of them started on the coast, and we checked Georgetown ourselves. Gandhi says that when working with AI agents, "you need to spend most of your time validating the results" (section 2.5). This was true for us. Making each map took minutes, but checking what it really showed took much longer.

Not every choice came from Claude. It first suggested a question about the volcano, but we did not like it and chose to compare the islands instead. Wu recommends layer switching to "give users control over base maps and overlays" (section 9.4.3). We used this idea differently in Map 3, where the switch lets readers compare our mistake with the corrected version.

The missing data taught us the most. Kitchin and Lauriault write that "data do not pre-exist their generation; they do not arise from nowhere" (6). We saw this three times: 306 places had no parish, part of the east coast had no bays, and a waterfall was listed as a populated place. If we had trusted GeoNames, we would have described its gaps as if they were the geography of the country.

Our maps show where places are, but not how people live there. Only 37 of the 165 settlements have a population number, so a small village and a large town look the same. If we continued, we would add census data and a real coastline.

## Use of AI

We used Claude (Anthropic) throughout this assignment. It counted the features in the dataset, suggested possible questions and map ideas, helped word our prompts, wrote the code for Maps 1 to 4, and edited our kepler.gl export so the two sides could be compared. It also helped us draft and edit the text and find quotes from the readings. We chose the country and the question, made the kepler.gl map, and checked the results.

## References

- GeoNames. Data dump for Saint Vincent and the Grenadines (VC). https://download.geonames.org/export/dump/
- Gandhi, Ujaval. *Agentic Coding for Geospatial*. Spatial Thoughts. https://courses.spatialthoughts.com/agentic-coding-geospatial.html
- Kitchin, Rob, and Tracey P. Lauriault. "Toward Critical Data Studies: Charting and Unpacking Data Assemblages and Their Work." *Thinking Big Data in Geography*, University of Nebraska Press, 2018. https://kitchin.org/wp-content/uploads/2020/02/towards-critical-data-studies-2018.pdf
- Muehlenhaus, Ian. *Prompt Cartography*. [ADD PUBLISHER AND YEAR]
- Wu, Qiusheng. "Leaflet for Web Mapping." *Introduction to Web GIS*, 2025. https://webgis-book.gishub.org/book/chapter09.html
- Other sources are linked in the text.