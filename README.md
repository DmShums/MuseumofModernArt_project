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

---

# QUESTIONS 

## 1. Relationship between artwork size / duration and artist gender
  - a preliminary data exploration showed works by women to be larger in almost every class (median ratios of up to 2.29×), but most   differences disappeared once controlled for creation period, technique and individual artists, leaving only a modest gap in photographs (about 1.3×, p = 0.016) and no overall pattern

## 2. Can we predict an artist's gender from the work's metadata?
  - in preliminary exploration (with a decision tree trained on one work per artist) reached only Cohen's Kappa of 0.16, relied almost entirely on creation year, acquisition year and department

- When and how has MoMA's acquisition strategy been catching up on women artists?

## 3. Cluster: missing values & gender from (male vs. female clusters)

## 4. How do MoMA's artists and artworks cluster by historical era, acquisition period, and medium?
  - possible follow-up question: What do those clusters reveal about shifts in collecting practices and female representation over time
## 5. (exploratory) temporal analysis: Acquisition practices across departments over time
- exploratory approach: can we identify acquisition patterns (continual acquisitions or peaks ('catch-up') of acquiring art by women)? Are there different patterns across departments?
- using KNIME to filter, calculate and visualise results
- current state: started out experimenting in KNIME (which nodes to use and which settings to choose)

