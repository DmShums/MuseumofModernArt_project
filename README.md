# Doing Data Science Group 6: The Museum of Modern Art (MoMA) collection data

---

## DATA

Original datasets can be downloaded here: https://github.com/museumofmodernart/collection
The original data consists of two files: artworks.csv and artists.csv

There are two already manipulated datasets uploaded on this repo: 
1. An unnested/merged version of the artworks data: artworks_merged.csv
2. An cleaned version of the unnessted data for the goal of clustering it: artworks_prep.csv

### artists.csv

**Features:** 
 - ConstituentID, 
 - DisplayName,
 - ArtistBio,
 - Nationality,
 - Gender,
 - BeginDate,
 - EndDate,
 - Wiki QID,
 - ULAN

**Number of observations:** 16,018 artists listed

**Number of complete observations:** 2,864 of which have no missing data

**Missing data per variable (percentage)**
 - 81.7% miss ULAN
 - 79.7% miss Wiki QID
 - 20.6% miss Gender
 - 15.5% miss Nationality
 - 13.5% miss ArtistBio
 - 0.0% miss ConstituentID
 - 0.0% miss DisplayName
 - 0.0% miss BeginDate
 - 0.0% miss EndDate

## artworks.csv

 **Features:** 
   - Title,
   - Artist,
   - ConstituentID,
   - ArtistBio,
   - Nationality,
   - BeginDate,
   - EndDate,
   - Gender,
   - Date,
   - Medium,
   - Dimensions,
   - CreditLine,
   - AccessionNumber,
   - Classification,
   - Department,
   - DateAcquired,
   - Cataloged,
   - ObjectID,
   - URL,
   - ImageURL,
   - OnView,
   - Circumference (cm),
   - Depth (cm),
   - Diameter (cm),
   - Height (cm),
   - Length (cm),
   - Weight (kg),
   - Width (cm),
   - Seat Height (cm),
   - Duration (sec.)

 **Number of observations:** 161,039 artworks listed
  
 **Number of complete observations:** 0 of which have all data

 **Missing data per variable (percentage)**
 - 100.0% miss Seat Height (cm)
 - 100.0% miss Circumference (cm)
 - 99.8% miss Weight (kg)
 - 99.5% miss Length (cm)
 - 99.1% miss Diameter (cm)
 - 99.0% miss OnView
 - 98.8% miss Duration (sec.)
 - 88.3% miss Depth (cm)
 - 40.4% miss ImageURL
 - 35.2% miss URL
 - 19.5% miss Width (cm)
 - 19.0% miss Height (cm)
 - 5.4% miss Medium
 - 5.2% miss Dimensions
 - 4.1% miss ArtistBio
 - 3.4% miss DateAcquired
 - 1.2% miss Date
 - 0.8% miss Artist
 - 0.8% miss CreditLine
 - 0.8% miss Gender
 - 0.8% miss EndDate
 - 0.8% miss BeginDate
 - 0.8% miss Nationality
 - 0.8% miss ConstituentID
 - 0.0% miss Cataloged
 - 0.0% miss ObjectID
 - 0.0% miss Department
 - 0.0% miss Classification
 - 0.0% miss AccessionNumber
 - 0.0% miss Title
  
---

## CLEANED DATA

### artworks_merged
- unnested the ConstituentID for artworks with multiple artists
- deleted all duplicate variables in artworks data that were also present in the artists data
- merged on ConstituentID

### artworks_prep
- data cleaning: unneeded columns removed (dimensions such as seat height or circumference), text standardised (consistent case, with extra spaces removed), gender categories sorted into MALE / FEMALE / DIVERSE, years extracted from free-text dates (creation year, acquisition year), hidden missing values: birth and death year 0 converted to missing, false missing values for nationality, empty nationality ≠ missing (artists with several nationalities), placeholder names for unknown artists, groups and organisations flagging, sizes of 0 for all categories recorded as missing, calculate lifespan, flag single artist archives to consider the possible skew they might give on the models

---

# QUESTIONS 

## 1. (exploratory/cancelled) Relationship between artwork size / duration and artist gender

| class      | unit | n_female | n_male | median_female | median_male | IQR_female | IQR_male | ratio_f/m  |
| ---------- | ---- | -------- | ------ | ------------- | ----------- | ---------- | -------- | ---------- |
| Photograph | cm²  | 4841     | 19064  | 830.06        | 649.99      | 1654.08    | 832.48   | ***1.28*** |
| Print      | cm²  | 6233     | 22387  | 824.98        | 1239.30     | 1771.51    | 2192.70  | ***0.67*** |
| Drawing    | cm²  | 2442     | 10765  | 1193.95       | 975.04      | 2216.43    | 2228.36  | ***1.22*** |
| Painting   | cm²  | 342      | 2058   | 12204.85      | 10386.93    | 33636.91   | 24052.16 | ***1.18*** |
| Video      | sec  | 348      | 1019   | 643.00        | 389.00      | 1260.00    | 1440.00  | ***1.65*** | 
| Sculpture  | cm²  | 245      | 1276   | 8326.54       | 3636.06     | 22781.96   | 14078.47 | ***2.29*** | 

  - a preliminary data exploration showed works by women to be larger in almost every class (median ratios of up to 2.29×), but most   differences disappeared once controlled for creation period, technique and individual artists, leaving only a modest gap in photographs (about 1.3×, p = 0.016) and no overall pattern


## 2. (exploratory/cancelled) Can we predict an artist's gender from the work's metadata?
  - in preliminary exploration (with a decision tree trained on one work per artist) reached only Cohen's Kappa of 0.16, relied almost entirely on creation year, acquisition year and department

## 3. When and how has MoMA's acquisition strategy been catching up on women artists?
→ when we tried to predict an artist's gender from the metadata, the decision tree worked weakly (see above)
almost all of its decisions were based on _when_ a work was made and when MoMA _acquired_ it
 → the tree classified even older works as being by women when MoMA had acquired them after ~2010 
 
so we pivoted the question to: when MoMA started collecting them instead of what distinguishes works by women

## 4. Cluster: missing values & gender from (male vs. female clusters)

### Preliminary results

- Cramer's V shows asssociation between missing values and gender
- Clutserprofiles: 
    1. all data available except lifespan. This must be all living people with otherwise very complete data. 
    2. basically only complete data
    3. only ImageURL is missing, meaning work is not digitalised 
    4. DateAcquired, ImageURL (each 100 %), Medium 23 %, Date 17 % -> Date, Aquired Date and parts of the title are missing. -> provinience difficult 
    5. Nationality, BeginDate (100 %), ImageURL 49 % -> Personal data is missing 
    6. Medium, ImageURL (100 %) -> Medium and digitalised picture is missing 
    7. lifespan, ImageURL (100 %) -> lifespan and digitalised picture is missing
- Cluster 2 and 3 make up around 60% of the data and just differ in the availability of ImageURL
- three main dimensions: 
    - Picture, 
    - personal data, 
    - picture data 
- Gender distribution
    - Unknown (64,2 % in Cluster 5): If the gender is missing so does nationality and birth year.That means that overall personal data is missing. This seems to be the highest factor in the Cramer's V.
    - Female vs. Male: Women are more present in Cluster 1 (33,7 % vs. 16,3 %) and 2 (43,6 % vs. 40,9 %), Men are more present in cluster 3 (29,3 % vs. 7,8 %) and 6 (5,1 % vs. 1,1 %). That means that works painted by men are missing the digitalised picture whereas women are missing lifespan. women have more complete data. 
    - Divers: just 66 cases and are only present in gropu 1 and 7. results rather weak.
- Limitations: 
    - Silhouette score is very high, probably because of the binary data 
    - cluster 1 and 7 are very similar except for the lifespan, so prbabaly a group of people without digitalised pictures but one part is still alive 

## 5. How do MoMA's artists and artworks cluster by historical era, acquisition period, and medium?
  - possible follow-up question: What do those clusters reveal about shifts in collecting practices and female representation over time

## 6. (exploratory) temporal analysis: Acquisition practices across departments over time
- exploratory approach: can we identify acquisition patterns (continual acquisitions or peaks ('catch-up') of acquiring art by women)? Are there different patterns across departments?
- using KNIME to filter, calculate and visualise results
- current state: started out experimenting in KNIME (which nodes to use and which settings to choose)

