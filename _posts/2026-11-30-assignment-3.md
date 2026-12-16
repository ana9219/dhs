---
layout: single
title: "Assignment 3"
excerpt: "By Alyaa Alzahmi"
tagline: "Mapping Saint-Sauveur in the 1890-91 Quebec City Pocket Directory with LLMs"
date: 2026-11-30
show_date: true
read_time: true
toc: true
toc_label: "Contents"
toc_sticky: true
header:
  teaser: /assets/images/qc.jpg
  overlay_image: /assets/images/qc.jpg
  overlay_filter: 0.5
---

## Introduction

Before the internet, people used city directories to find each other. Although city directories differ from place to place, they mostly list who lived in a city, what they did for work, and where they lived. Today, these sources remain valuable in many different aspects. For example, you can see where different social classes lived, trace family histories, and study how neighbourhoods have changed over time. These directories were printed, often using abbreviations and short lines of text, and their addresses refer to a city that has since changed. This assignment asks what happens when large language models (LLMs) are used to turn that text into structured data and a map, and what is gained and lost along the way.

## Choosing My Source
For this assignment, I worked with the [Quebec City Pocket Directory (1890–91)](https://archive.org/details/cihm_01195/page/99/mode/2up). I chose it because I was curious about what information would be considered important enough to fit in a *pocket* directory. The listings are arranged alphabetically, so I randomly selected and chose to work with the entries starting with the letter D.

When I reached the D listings of my choice, I remembered seeing another set of D entries earlier in the volume. After reading more carefully, I realized that the directory contained two separate lists: one for Québec City and another for Saint-Sauveur. I chose to work on Saint-Sauveur, which had been a separate village until Québec City annexed it in 1889, just before the directory was printed. The listings appeared on pages 213–218 of the PDF and contained 324 entries. 

[![Page 213 of the Quebec City Pocket Directory]({{ '/assets/images/page213.png' | relative_url }}){: style="width: 40%; display: block; margin: 0 auto;"}]({{ '/assets/images/page213.png' | relative_url }})

*Figure 1. Page 213, the start of the D entries for Saint-Sauveur.*

### Ethics

Everyone in this directory lived more than 130 years ago, and the information was printed publicly at the time. Even so, I anonymized the published dataset: names were replaced with IDs (P001, P002…), and the notes column was removed because it also contained information about the people. I kept a private copy with full names for my own analysis. You can download the anonymized data in the [Downloads](#downloads) section at the end of this post. In the screenshots of my data, names are blurred for the same reason; they remain visible only in the scans of the original directory, which is publicly available.

## First Attempt: ChatGPT

I started with ChatGPT (ChatGPT-6.2 Sol Medium). I uploaded a screenshot of page 213 and asked it to describe the page before extracting anything:

**Prompt 1 - Describing the page (ChatGPT)**

> *This is a page from the Quebec City Pocket Directory, from the Saint-Sauveur section, 1890-91. Can you tell me what you see and how the entries seem to be organized? Walk me through three entries and show me their structure. Tell me what information seems to repeat, what changes from entry to entry, and what you're unsure about. Just describe the page.*

[![ChatGPT's description of page 213]({{ '/assets/images/AI_response_1.png' | relative_url }})]({{ '/assets/images/AI_response_1.png' | relative_url }})

*Figure 2. ChatGPT's description of page 213.*

I then asked it to extract the D entries:

**Prompt 2 - First extraction (ChatGPT)**

> *Extract the first five D entries visible on this page, starting below the bold D. Return a CSV with these columns: name, occupation, address, second_address, and notes. Use one row per entry and keep wrapped lines together. Copy spelling, abbreviations, punctuation, and address ranges as they appear on the page. Leave missing fields blank and flag anything unclear in notes.*

[![The first five D entries as printed]({{ '/assets/images/First_five.png' | relative_url }})]({{ '/assets/images/First_five.png' | relative_url }})

*Figure 3. The first five D entries as printed on page 213.*

[![ChatGPT's extraction of the first five entries]({{ '/assets/images/AI_response_2.png' | relative_url }})]({{ '/assets/images/AI_response_2.png' | relative_url }})

*Figure 4. ChatGPT's extraction of the same five entries.*

Seeing that the extraction well, I asked it to extract the remaining from page 213:

> *Extract all the D entries visible on page 213, starting below the bold D. Return a CSV with these columns: name, occupation, address, second_address, and notes. Use one row per entry and keep wrapped lines together. Copy spelling, abbreviations, punctuation, and address ranges as they appear on the page. Leave missing fields blank and flag anything unclear in notes.*

[![ChatGPT's CSV of page 213]({{ '/assets/images/sample_data.png' | relative_url }})]({{ '/assets/images/sample_data.png' | relative_url }})

*Figure 5. Part of ChatGPT's CSV for page 213.*

I then repeated the extraction for the remaining pages. The extraction went well, but geocoding did not. I first tried using the ezGeocode extension in Google Sheets and that didn't work. I used InstaMaps instead, which found only 125 of 324 addresses. After adding more detail to the addresses (*4 rue Hamel, Saint-Sauveur, Québec City, Québec, Canada*), InstaMaps reported 323 found. This was misleading because 6 of the entries were placed in the town of Saint-Sauveur in the Laurentians, and 136 entries with completely different addresses shared the same coordinates. The geocoder most likely could not find them and dropped them all on one default point. To fix this, I asked ChatGPT to research the streets:

**Prompt 3 - Researching the streets (ChatGPT)**

> *Research these historical Quebec City addresses from 1890–91. Find what the streets are called today and where the addresses would be located now. Include sources and flag anything uncertain.*

ChatGPT identified a modern street for 245 of the 324 entries, but only gave coordinates for 153. By this point I felt lost, so I restarted the whole process with Claude (Claude Opus 5.5). Since I already had data from InstaMaps and ChatGPT, I was later able to compare the three methods.

## Restarting with Claude

I followed a similar approach, starting by asking Claude to analyze page 213. I did not reuse my earlier prompts word for word, so some differences in the results may come from my phrasing rather than from the tools themselves.

### Choosing the columns

**Prompt 1 - Suggesting columns**

> *I will upload a page from the directory. Suggest columns I could use to organize the information in it.*

Claude noticed that almost every line follows the pattern **Surname First-name, occupation, Street Number**, for example *Davoine Joseph, cordonnier, Franklin 19*. Its list of columns was long, so I asked for a shorter one:

**Prompt 2 - Simplifying the columns**

> *Simplify the list of columns to the most essential ones.*

I chose eight columns: surname, first name, occupation (in French), occupation in English, category, street, house number, and notes.

**Prompt 3 - First extraction (Claude)**

> *This is page 213. Extract the information on this page into these columns: surname, first name, occupation (in French), occupation in English, category, street, house number, notes. Give me the result as a CSV file.*

The result included surnames starting with C, because I had not specified "D entries only," and it placed names such as *dit Lapierre* in the notes. Since "dit" appeared often, I wanted to understand what it meant before continuing.

### Understanding the entries

**Prompt 4 - Understanding the entries**

> *Explain how these entries are structured. What does "dit" mean? What do similar abbreviations mean?*

Claude explained several variations:

- **Dit names:** *Dagnault dit Lapierre François*. "Dit" means "known as", a second family name common in French Canada.
- **snr / jnr:** tell fathers and sons with the same name apart.
- **dame:** a married or widowed woman, usually listed under her husband's first name.
- **Number ranges** (*St Ours 13-15*) and **printing errors** (*Daiaire* for *Dalaire*).

This showed me details my original columns could not capture, so I added columns for dit names, titles, gender, and marital status.

### Refining the parsing prompt

**Prompt 5 - Updating the columns**

> *Update the columns. Add columns for dit names or second surnames, titles such as senior or junior, gender, two locations, and marital status. If any information is not found for these columns, leave it blank, and put anything unusual or important in the notes.*

I then wrote a more detailed parsing prompt, which Claude helped me improve. For example, since "dame" can mean married *or* widowed, the prompt tells the model to write "married or widowed" instead of guessing.

**Prompt 6 - Final parsing prompt**

> You are transcribing a page from the Quebec City Pocket Directory (1890–91), written in French.
> Each entry follows the pattern: Surname First-name, occupation, Street Number.
>
> Extract every entry on the attached page into a CSV with exactly these columns, in this order:
> surname, dit_name, first_name, title, gender, marital_status, occupation, occupation_en, category, street, number, two_locations, notes
>
> Rules for each column:
> - surname: the family name exactly as printed (keep accents).
> - dit_name: if the entry contains "dit", put the second name here. Otherwise leave blank.
> - first_name: as printed, including abbreviations (e.g. Jean-Bte, Frs-X).
> - title: any marker such as snr, jnr or dame, as printed.
> - gender: F if the entry says "dame" or has a clearly female first name; M if clearly male. Leave blank if unsure.
> - marital_status: only if the entry states it. "dame" alone means "married or widowed". Do not guess.
> - occupation: in French, exactly as printed.
> - occupation_en: English translation of the occupation.
> - category: one of: leather & shoes, building, food, commerce, transport, labour, services, public service.
> - street: the street name as printed.
> - number: house number only. For a range, put the first number here and the range in notes.
> - two_locations: YES if a single entry lists two addresses or a number range.
> - notes: anything unusual, e.g. a misprint, a missing occupation, or a repeated name.
>
> General rules:
> - Leave a cell empty if the information is not on the page. Never write "unknown", "N/A" or 0.
> - Do not correct or modernise spellings, except obvious misprints; record any correction in notes.
> - Do not invent entries. If text is unreadable, write [illegible].
> - Use one row per printed line. Output only the CSV with a header row.

The refined prompt worked better. On the same page, it caught a misprint the first run missed (*cordonuier* for *cordonnier*), flagged repeated names, and put dit names and titles in their own columns.

### Extracting the remaining pages

To check whether Claude was extracting the data accurately, I compared the first two and last two entries on page 213 against the PDF. They matched the spreadsheet, so I continued extracting pages 214-218 in the same way.

[![Claude's extraction of page 213]({{ '/assets/images/spreadsheet.png' | relative_url }})]({{ '/assets/images/spreadsheet.png' | relative_url }})

*Figure 6. Entries from page 213 extracted with the final parsing prompt.*

Along the way, I made two changes. I added a **page** column, and Claude added an **industry** category, because jobs like *machiniste* (machinist), *forgeron* (blacksmith), and *manufacture de potasse* (potash manufacturer) didn't fit any existing category. Later pages also introduced new cases, which Claude handled as follows:

- *delle* (unmarried woman): marked as "unmarried", the only place the directory states marital status directly
- companies (*Dubois & Frère*): kept as rows but left out when counting people
- second addresses and corners ("r", "coin"): the first address was mapped and the rest kept in the notes

## Cleaning the Data

I kept repeated names such as Pierre Dion, who appears six times, as separate rows, and standardized streets spelled two ways (*Elisabeth/Elizabeth*) to the more common spelling.

The hardest part of cleaning the data was fixing the addresses. At first, the AI only reformatted the old street names (*St Luc* → *rue Saint-Luc*). I wasn't sure this was right, because some streets might have kept their names while others might have changed completely, so I questioned the result:

**Prompt 7 - Checking the street names**

> *Are you sure that the modern street names are accurate?*

Claude admitted that most of the names had only been reformatted, not checked against any source. I then asked it to research each street:

**Prompt 8 - Researching the streets (Claude)**

> *Look them up, see what the street names were in the 1890s and what they are now in 2026*

The key source was a list of *"Rues dont les noms ont été changés"* (streets whose names have been changed) in a later Québec directory. After the 1889 annexation, the city had duplicate street names, and many were renamed: *St Ours* became boulevard Langelier, *Albert* became rue Durocher, and *Ste Thérèse* became rue Raoul-Jobin. Claude added a `street_status` column to track how reliable each modern name was:

| Status | Streets | Rows |
|---|---|---|
| Same name today, confirmed | 15 | 133 |
| Renamed, new name confirmed | 17 | 83 |
| Renamed, new name not confirmed | 13 | 43 |
| Could not be confirmed | 20 | 64 |

In total, 32 streets, covering two-thirds of the entries, could be confirmed under their current names. For the rest, the modern name is either the last known renaming or a best guess. A few streets were harder still: Hamel, St Flavien, St Gabriel and St Joachim share their names with *different* streets in the Upper Town today. Rather than risk placing these entries in the wrong neighbourhood, I left their modern names blank. 

House numbers are another limit. Most 1890 numbers are under 150, while today's addresses on the same streets are much higher (e.g. 470 rue Signaï), so the houses were most likely renumbered. Even an "exact" point probably shows the right street, not the exact house.

## Geocoding

With the street names researched, the next step was to turn each entry into an address a geocoder could read. I asked Claude to build a full address for each entry:

**Prompt 9 - Creating full addresses**

> *Create a column with the full address of each entry.*

The first version used the abbreviation "QC," so I asked for more detail:

**Prompt 10 - Adding detail to the addresses**

> *Write "Quebec City" instead of "QC," and make the addresses as detailed as possible so the geocoder can understand as much as it can.*

Claude created a detailed address column (*4 rue Saint-Luc, Saint-Sauveur, La Cité-Limoilou, Quebec City, Quebec, Canada*). It also added a shorter backup column (*4 rue Saint-Luc, Quebec City, Quebec, Canada*), because extra detail can sometimes confuse a geocoder: "Saint-Sauveur" is also the name of a town in the Laurentians.

I geocoded the addresses in R, which sends each address to Nominatim (OpenStreetMap) and returns coordinates. At each step, Claude gave me short pieces of R code to run and check the results:

- **244** of 324 rows were found using the detailed address.
- Claude then gave me code to retry the failures using the shorter backup address. This raised the total to **289**.

To make sure these points were actually in the right place, Claude gave me code that listed every point falling outside the Saint-Sauveur area. Twenty-five points were outside it. Before deleting them, I wanted to know whether they were really wrong or just slightly outside the area:

**Prompt 11 - Checking the outliers**

> *Are they far from the other points, or do they lie in the same area? Maybe they're right?*

Claude gave me code that measured how far each of these points was from the centre of the others. All 25 were between **3.6 and 14.5 km** away, while Saint-Sauveur is only about 2 km across, so they were clearly on different streets with the same names elsewhere in the city. All 25 came from streets I had not been able to confirm. For example, 16 entries on "rue Massue" with house numbers from 1 to 114 were all placed on the exact same point, a sign that the geocoder had found a different rue Massue. I removed these points.

Finally, I checked whether many entries had been dropped on one default point, which had been the main problem with InstaMaps. The largest stack of identical points was **15 rows**, compared with **136** in my InstaMaps attempt. These smaller stacks are most likely streets where the geocoder could not find the 1890 house number and placed the entries in the middle of the street instead.

In the end, **264** of the 324 entries appear on the final map.

## The Main Map (Claude)

The map shows where people with different occupations lived in Saint-Sauveur. I chose occupations because almost every entry lists one, which makes them the best way to compare groups of people and see whether certain jobs were grouped in specific areas. 

<iframe src="{{ '/assets/maps/quebec_1890_D_map_anonymized.html' | relative_url }}" width="100%" height="600" style="border:1px solid #ddd; border-radius:8px;" title="Map of Saint-Sauveur entries by occupation, 1890–91"></iframe>

*Figure 7. The main map: 264 of 324 entries, coloured by occupation.*

Looking at the map, I can see that most of the points lie within Saint-Sauveur. About four points lie a bit further away (one in Vanier and three in Limoilou), but these points are stacked and represent 20 people: 10 on the single point in Vanier and 10 on the three points in Limoilou. I am not sure whether Saint-Sauveur was considered a larger district in the 1890s than it is now, or whether this is an error from the geocoding.

The dominant occupations are leather and shoe workers and labourers. Most occupations do not form clusters, except for leather and shoe workers which can be seen in the image below.

[![Leather and shoe workers on the map]({{ '/assets/images/clusters.png' | relative_url }})]({{ '/assets/images/clusters.png' | relative_url }})

*Figure 8. Leather and shoe workers only. The circles mark the two main clusters.*

From this map, I learned that Saint-Sauveur was a working-class neighbourhood, where most people worked as shoemakers, labourers, and builders. People with different jobs lived side by side on the same streets, and merchants and clerks were mostly found living near the main roads, like boulevard Langelier and rue Saint-Vallier.

### Issues with the map
The map has many overlapping points, which makes it hard to see how many people live at each location. To understand the density, I had to check the data manually. In addition, some people could not be mapped, and the points show the right street rather than the exact house. As a result, the map shows general patterns rather than exact homes.

## Comparing the Three Versions

Since I had geocoded data from three different attempts, I decided to map them together to see how much the results differed based on the method used. The map below shows the same 324 entries geocoded three ways:

- **InstaMaps:** the InstaMaps extension, using the detailed addresses ChatGPT created
- **ChatGPT:** ChatGPT's reviewed locations, after I asked it to research the historical streets
- **Claude:** Claude's street research, geocoded in R with Nominatim

<iframe src="{{ '/assets/maps/quebec_1890_D_comparison_map.html' | relative_url }}" width="100%" height="600" style="border:1px solid #ddd; border-radius:8px;" title="Comparison of three geocoding versions"></iframe>

*Figure 9. The same entries geocoded three ways. Use the box at the top right to show or hide each version, and zoom out to see the InstaMaps points placed outside Québec City.*

| | InstaMaps | ChatGPT | Claude |
|---|---|---|---|
| Entries with coordinates | 323 | 153 | 264 |
| Largest number of entries on one point | 136 | 21 | 15 |
| Entries left unmapped | 1 | 171 | 60 |

### What each version shows

Looking at the map, I can see that the Claude and ChatGPT versions are somewhat similar. At first this is hard to tell, since Claude has many more points than ChatGPT, but when I toggle on the InstaMaps version, it becomes clearer that Claude and ChatGPT are close to each other while InstaMaps is very different. The InstaMaps points are much more dispersed, and several of them lie outside Saint-Sauveur and even as far as the town of Saint-Sauveur in the Laurentians, near Montreal.

## Reflection

None of these three maps is the "true" map of Saint-Sauveur in 1890. Each one depends on the tool I used, the addresses I gave it, and the choices I made. InstaMaps prioritized finding something for every address, ChatGPT only placed what it could support, and Claude fell somewhere in between.

Gregory et al. note that "Windermere is both a lake and a town" (139), meaning one place name can refer to different places. My assignment had the same problem: Saint-Sauveur is both a neighbourhood in Québec City and a town in the Laurentians, and many old street names now belong to different streets elsewhere in the city. The geocoders could not tell these apart on their own, which is why so many points ended up in the wrong place. As Gregory et al. put it, "manual intervention will ensure a higher degree of accuracy" (139).

Comparing these results showed me that mapping a historical source is not a straightforward thing that AI can simply do on its own. It is a series of decisions that you have to make as a human, which can help the AI get closer to the desired output. As Stewart and Sinha argue, LLMs are "complements – not replacements – for human expertise." Even then, you need more context, more data, and more information for it to do so precisely. Since this source dates back to the 1890s, we must use physical archives from that same period to correctly identify how the street names have changed. My ideal source would be a directory from the same years paired with a historical map that shows house numbers, so each person could be placed on their actual house instead of a guess on a modern street.

On the choice of the AI models I used, I personally enjoyed using Claude more because it gave me better suggestions and was overall much easier to work with. With ChatGPT, I was a little hesitant because I was not always sure it understood what I meant, so I had to recheck every step, which felt a little overwhelming. With Claude, it understood what I meant and gave me a clear output every time.

## Downloads

All the files from this project are available below. Names in the dataset have been replaced with IDs.

<a href="{{ '/assets/data/quebec_1890_D_anonymized.csv' | relative_url }}" class="btn btn--primary" download><i class="fas fa-file-csv" aria-hidden="true"></i> Dataset (CSV)</a>
<a href="{{ '/assets/maps/quebec_1890_D_map_anonymized.html' | relative_url }}" class="btn btn--primary" download><i class="fas fa-map" aria-hidden="true"></i> Main map (HTML)</a>
<a href="{{ '/assets/maps/quebec_1890_D_comparison_map.html' | relative_url }}" class="btn btn--primary" download><i class="fas fa-layer-group" aria-hidden="true"></i> Comparison map (HTML)</a>
<a href="{{ '/assets/data/geocode_csv.Rmd' | relative_url }}" class="btn btn--inverse" download><i class="fas fa-code" aria-hidden="true"></i> R notebook</a>

## Works Cited

### Primary source

- *Quebec City Pocket Directory, 1890–91.* Internet Archive, [archive.org/details/cihm_01195](https://archive.org/details/cihm_01195/page/99/mode/2up).

### Readings

- Gregory, Ian, et al. "Modeling Space in Historical Texts." *The Shape of Data in Digital Humanities: Modeling Texts and Text-Based Resources*, edited by Julia Flanders and Fotis Jannidis, Routledge, 2018, pp. 133–49.
- Stewart, Spencer Dean, and Sanskriti Sinha. "Retrieving Information from Unstructured Historical Sources Using Large Language Models." *Computational Humanities Research*, vol. 1, 2025, e17, https://doi.org/10.1017/chr.2025.10019.

### Tools

- Anthropic. *Claude* (Claude Opus 5.5). Used for data extraction, street-name research, and R code, 2026.
- OpenAI. *ChatGPT* (ChatGPT-6.2 Sol Medium). Used for data extraction and street research, 2026.
- InstaMaps (Google Sheets extension), used for geocoding.
- Nominatim / OpenStreetMap, accessed through R (Posit Cloud), used for geocoding.
- Mapbox, base map.



★ Ready for grading ★