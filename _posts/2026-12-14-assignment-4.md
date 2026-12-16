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
<style>
.page__content pre,
.page__content pre code {
  white-space: pre-wrap !important;
  overflow-wrap: anywhere;
}
</style>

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

## 2. Choosing our question

### Our first ideas

Before looking at the dataset, we had a few ideas of what we wanted to explore, such as agriculture, elevation and bodies of water. We then downloaded the GeoNames file for Saint Vincent and the Grenadines.

### Asking Claude what is in the data

We uploaded the file to Claude and gave it this prompt:

```
This is the GeoNames dataset for Saint Vincent and the Grenadines. Describe the main human and physical geography features in it. What is common, what is rare, and how many of each are there?
```

Claude counted 691 places. About two thirds are natural features and one third are human ones.

| Type of place | Count | Most common |
|---|---|---|
| Natural features | 476 | Bays and coves (180) |
| Human features | 206 | Towns, villages and neighbourhoods (165) |
| Mixed, such as parks and general areas | 9 | - |
| **Total** | **691** | - |


![Claude's table of physical features, including 180 bays and coves, 82 points, 53 islands and islets and 47 rivers and streams]({{ "/assets/images/a4-physical.png" | relative_url }})
*Figure 1. The 476 natural features. Most of them are connected to the sea, such as bays, points and islands.*

![Claude's table of human features, including 165 settlements, 8 airport entries and 8 hotels]({{ "/assets/images/a4-human.png" | relative_url }})
*Figure 2. The 206 human features. Most of them are settlements, and everything else is rare.*

Two things stood out to us. First, the sea dominates this dataset: there are more bays and coves (180) than settlements (165). Second, some everyday places are missing. No schools, churches or shops are listed, which probably says more about what GeoNames records than about the country itself.

### Seeing the data in Kepler

Next, we wanted to see the places on a map. The GeoNames file is a TXT file, so we first converted it to CSV using Google Sheets. When we uploaded it to kepler.gl, it showed 690 rows instead of 691. The file has no header, so Kepler had used the first place as the column names. We added the column names ourselves and uploaded it again. 

The first map we got after uploading the data was sorted by `admin1`. Claude then told us to change it to `feature_class`, and we saw a big difference between the two. We were going to add a screenshot of each one, but we decided that a slider would look neater and make them easier to compare. Claude helped us add it by editing the map file we exported from Kepler.

<iframe src="{{ "/assets/maps/keplervc.html" | relative_url }}?v=2" width="100%" height="700" style="border:0" title="Interactive kepler.gl map of Saint Vincent and the Grenadines, comparing places coloured by parish and by type of feature"></iframe>
*Figure 3. Our interactive kepler.gl map. Drag the line to compare. Left: coloured by parish (`admin1`). Right: coloured by type of feature (`feature_class`). Data from GeoNames.*

The left side of the map is coloured by `admin1`, a column in the GeoNames file that stands for "first-level administrative division". This means the largest regions a country is divided into, like the emirates in the UAE. In Saint Vincent and the Grenadines, these regions are called parishes, and there are six: five on the main island and one for the Grenadines. The right side is coloured by `feature_class`, the column that says what type of place each one is, such as a settlement, a water feature or a hill.

When we dragged the line across the map, the first thing we noticed was that the type of feature side had many more dots, even though both sides use the same file. We checked the data to find out why. Every place has a `feature_class`, so every dot gets a colour. But 306 of the 691 places have nothing written in the `admin1` column, so Kepler had no value to colour them with and they did not appear. The places were always in the data, but our choice of colour decided whether we could see them or not.

### What surprised us

What surprised us most was how different the main island, St Vincent, is from the Grenadines. Each has a similar number of places, about 350 and 330, but they are very different kinds of places. The main island has 142 settlements and all 47 rivers and streams. The Grenadines have only 23 settlements and no rivers listed, but 123 of the 180 bays and coves.

### Narrowing it down

We ruled out two ideas. Agriculture is important to the economy, but no places in the file are categorised as farms or plantations. We also considered hotels, because we had mapped them in Fiji in class, but the dataset only has 8.

Claude suggested three topics: the La Soufrière volcano, water, and the differences between the main island and the Grenadines. We chose the differences because they had surprised us the most. We then asked Claude for ways to narrow this down, and decided to focus on the sea. Our question became:

> **How does living by the sea differ between the main island and the Grenadines?**


## 3. Making our maps

All four maps were made with Leaflet, a tool for building interactive web maps. Claude wrote the code from our prompts.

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

The difference was clear straight away. In the Grenadines the lines are so short that we had to zoom in to see them. The typical (median) distance is 0.3 km, compared with 1.4 km on the main island. The longest line is on the main island. It starts at Hollow Acres, a village 509 metres up in the mountains and 7 km from the nearest bay.

However, when we looked closer, something was strange. On the east coast of the main island, some of the longest lines run along the shore instead of coming from inland. These villages are already next to the sea, so why were their lines so long? We clicked on Georgetown, and the map said it is 5.2 km from a bay. Then we checked the data and found the reason: the file has no bays or coves on that coast between Sandy Bay and Colonarie Bay, a gap of about 13 km. 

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


In the Grenadines, every settlement is within 1 km of the coast. The islands are so small that it is hard to live far from the sea. On the main island it is more mixed: just over half of the settlements are that close, and the rest are further inland. The Grenadines are still closer to the sea, but the gap between the two is smaller than Map 2 suggested, because part of it came from missing bays in the data. If we had stopped there, we would have exaggerated the difference without knowing it.

The corrected map also showed us which settlements are really inland. There are 21 settlements more than 3 km from any coastal place. They are all on the main island, and they are all at least 150 metres high, so living inland there also means living up in the mountains. This version is still not perfect. GeoNames records each river as a single dot, so these distances are estimates and not exact measurements to the coastline.

### Map 4: Bringing in the mountains

Elevation was one of our first ideas, and Map 3 gave us a reason to come back to it.

**Prompt 4 - Adding elevation (Claude)**

```
Now add elevation. Show each settlement by how far it is from the sea and how high up it is, next to the map. When I click on a village in one, show it in the other.
```

<iframe src="{{ "/assets/maps/map4-sea-and-mountains.html" | relative_url }}" width="100%" height="650" style="border:0" title="Map and chart showing how far each settlement is from the coast and how high up it is"></iframe>
*Figure 7. Each settlement on the map and on a chart of distance and height. Click on one, or search for a village by name.*

The chart shows how different the two places are. All the Grenadines dots are squeezed into the bottom left corner, so every settlement is close to the sea, and only one is higher than 100 metres. The main island dots are spread across the whole chart, and they go up as they move to the right. Settlements within 1 km of the coast are usually about 24 metres high, while the ones more than 3 km away are usually about 250 metres high. So on Saint Vincent, moving away from the sea usually means going up. Also, six settlements are missing from the chart because the file has no elevation for them.

A few dots did not fit this pattern. The one that caught our attention was Falls of Baleine, which is less than 1 km from the coast but 284 metres high. When we looked it up, we found that it is actually [a waterfall](https://www.wondermondo.com/falls-of-baleine/), not a village, and it is only about 100 metres from the shore. GeoNames lists it as `PPL`, which means "populated place", even though it has a separate code for waterfalls. We cannot know why this happened, but it means that at least one of our 165 settlements is not a settlement at all, and there may be others we did not notice.

Rosehall is another interesting point. It is a real village, and [Wikipedia](https://en.wikipedia.org/wiki/Rose_Hall,_Saint_Vincent_and_the_Grenadines) describes it as the highest settlement in the country, at 1,142 feet (about 348 metres). Our data gives almost the same height, 341 metres. But five other settlements in the file are higher, including Hollow Acres at 509 metres. None of those five has a population number, while Rosehall has 954 people. They could be very small, or no longer lived in, but the data does not tell us.

## 4.  Map design

To make the maps, we shared the assignment with Claude and told it that we wanted to make the most of what AI can do with maps. Our prompts said what we wanted each map to show and do. We did not give instructions about the style, such as the colours, the size of the dots or how the legend should look, because we were worried that too many details would limit what it suggested. In other words, we decided what each map was for, and Claude decided how it looked.

- **Kepler map:** We asked for a slider to compare the two versions. We only gave the main idea, and Claude designed the line and the labels around it.
- **Map 1:** We asked for "a free satellite base map" and "a legend". Claude chose orange for settlements and blue for bays and coves, and decided what the legend would look like.
- **Map 2:** We asked it to "show the distance when I click on it" and "make the long lines stand out", but we did not say how. Claude darkened the satellite background and made the longest lines thicker and brighter.
- **Map 3:** We asked to "switch between the old and new version". Claude added two buttons at the top, and a small table that updates when you switch.
- **Map 4:** We asked for elevation to be shown next to the map. Claude chose a chart, and also added things we had not asked for: different shapes for the two island groups, so readers do not have to rely on colour alone, and a search box to find a village by name.

These choices worked well for how the maps look, but not always for what they show. Muehlenhaus writes that prompting literacy is about learning to "express design intent precisely enough that it can be delegated" (25). Map 2 showed us how hard that can be when the intent is not precise enough. We asked for a line to the nearest bay or cove, and that is exactly what we got. But what we really wanted to know was the distance to the sea. The map did what we said, not what we meant.

Our prompt was clear, but it was asking for the wrong thing. A bay is only one part of the coast, so towns like Georgetown, which is right next to the sea, looked far away from it. In Prompt 3, we asked for points, beaches, harbours and river mouths as well, and the map finally showed what we meant from the start.

## 5. Reflection

When we started this assignment, we asked how living by the sea differs between the main island and the Grenadines, and we did get an answer. In the Grenadines, every settlement is within 1 km of the coast and almost all of them are low, because the islands are so small that the sea is never far away. The main island is more mixed. Just over half of the settlements are that close to the coast, while others are several kilometres inland and high up in the mountains.

Making the maps was not the hard part. With Claude, we could describe what we wanted and have a working map in a few minutes. The hard part was making sure that each map was showing what we actually wanted to show. Map 2 is the best example of this. It worked, it looked finished, and it seemed to prove our point, but it was measuring the distance to the nearest bay and not to the sea. At first glance, nothing about the map told us it was wrong. Gandhi says that when working with AI agents, "you need to spend most of your time validating the results" (section 2.5), and this is when we understood what he meant. Claude could build the map, and it even noticed that something looked strange, but deciding what we wanted to measure, and whether the result really answered our question, had to come from us.

Even when the maps were correct, there was a limit to what they could tell us. Our dataset shows where settlements are, so we can say how close or far they are from the sea, but it does not tell us anything about the people who live in them. Two villages can be just as close to the water, and one might depend on fishing while the other is full of tourists. On our maps, they would look exactly the same. We do not know what people there do for work, how they use the sea, or if it is important to them at all. So we answered our question in terms of distance, but "living by the sea" means much more than that. Only 37 of the 165 settlements even have a population number, so a small village and a large town look the same too.

We also learned to ask where the data itself comes from. In Assignment 1, I (Alyaa) mapped Greece and noticed that there were hotels all along the coast, but only eight schools and four forests in the whole country. I explained this by looking at who actually contributes to the data. Hotels and booking sites have a reason to keep their locations online and updated, but forests and schools don't have anyone doing that for them. GeoNames also relies partly on volunteers, who may not have the time to add everything that is missing.

In Saint Vincent and the Grenadines, it was the update dates that stood out. 289 of the 306 places with no parish were last edited over just three days in October 2016, and most of them are in the Grenadines. Another 99 places seem to have been added together around June 2023, all on the main island, and more than half are settlements. We cannot know who did this or why, but it means that part of the difference between the islands may come from how they were recorded. This is what Kitchin and Lauriault mean when they write that "data do not pre-exist their generation; they do not arise from nowhere" (6). Behind every place on our maps, there is someone who thought it was worth adding and took the time to do it.

For someone interested in the humanities, our maps are useful because they show that a map is not neutral. It depends on what someone recorded and on what the mapmaker decided to measure. Map 3 makes this easy to see. When readers switch from bays only to all coastal places, towns like Georgetown suddenly go from looking far from the sea to being right next to it. The town did not move. Only our choice changed. This is also why we had to be careful when working with Claude. Compared with R in Assignment 1, prompting gave us much more freedom to try ideas, but it also made it easier to accept a map without asking what choices were behind it.

If we continued, we would use a real coastline to make our distances more accurate. We would also add information on fishing and tourism, and read local news and stories from the islands, because that could tell us how people actually use the sea. We started this assignment knowing nothing about Saint Vincent and the Grenadines. Now we know where its settlements are, but we also know how much a map can leave out.

## Use of AI
We used Claude (Anthropic) throughout this assignment. It counted the features in the dataset, suggested possible questions and map ideas, helped word our prompts, wrote the code for Maps 1 to 4, and guided us on how to edit our kepler.gl map so the two sides could be compared. 


## Tools
- Anthropic. *Claude* (Claude Opus 5.5).

## References

- "Falls of Baleine." *Wondermondo*. https://www.wondermondo.com/falls-of-baleine/
- Gandhi, Ujaval. *Agentic Coding for Geospatial*. Spatial Thoughts. https://courses.spatialthoughts.com/agentic-coding-geospatial.html
- GeoNames. Data dump for Saint Vincent and the Grenadines (VC). https://download.geonames.org/export/dump/
- Kitchin, Rob, and Tracey P. Lauriault. "Toward Critical Data Studies: Charting and Unpacking Data Assemblages and Their Work." *Thinking Big Data in Geography*, University of Nebraska Press, 2018. https://kitchin.org/wp-content/uploads/2020/02/towards-critical-data-studies-2018.pdf
- Muehlenhaus, Ian. *Prompt Cartography: Interactive Web Map Design with LLMs*. CRC Press, 2026.
- "Rose Hall, Saint Vincent and the Grenadines." *Wikipedia*. https://en.wikipedia.org/wiki/Rose_Hall,_Saint_Vincent_and_the_Grenadines
- "Saint Vincent and the Grenadines." *Encyclopaedia Britannica*. https://www.britannica.com/place/Saint-Vincent-and-the-Grenadines

★ Ready for grading ★