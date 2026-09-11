# Example Extractions

Please see the example extraction below for further clarification on the data extraction process.

This worked example demonstrates how information reported in an included paper is mapped to the corresponding questions in the data extraction form.

Please extract information as reported by the authors and avoid making assumptions where information is unclear or not reported. Where the guidance specifies that information should be taken from the **Meta Excel spreadsheet**, use the Meta Excel information rather than copying directly from the PDF.

## Full example paper extraction

This extraction is based on the following paper:

**Tadesse AW, et al.** Rates and Risk Factors for On-Treatment Mortality Among a Cohort of Adults Treated for Drug-Sensitive Tuberculosis: Analysis of Data From the Adherence Support Coalition to End Tuberculosis Consortium in Five Countries. *Tropical Medicine & International Health*. 2025.

---

## User details

First, complete your name and organisational email address, and confirm that you will perform the extraction accurately.

For this example, the extractor details are completed using example information.

| Variable | Example |
|---|---|
| **Extractor name** | Nisreen Shehada |
| **Extractor email address** | nisreen.shehada24@imperial.ac.uk |
| **Confirmation** | I confirm. |

<img width="435" height="454" alt="info" src="https://github.com/user-attachments/assets/51dd724f-a119-4aa9-b723-97ca345a0fef" />

> **Note:** In the actual data extraction form, enter your own name and organisational email address. These fields are used to identify who completed the extraction.


---

## 1. Source

The Source section collects the bibliographic information for the publication.

For this example, the information was obtained from two sources:

- **Meta Excel spreadsheet:** DOI, title, journal name, and year of publication
- **Full-text paper:** First author and paper language

### Step 1: Meta Excel

The following bibliographic information was taken directly from the **Meta Excel spreadsheet**:

- DOI
- Title
- Journal name
- Year of publication

<img width="398" height="161" alt="Screenshot 2026-09-11 150108" src="https://github.com/user-attachments/assets/307c788e-1c90-4f40-a069-618a651980d2" />


### Step 2: Full-text paper

The remaining information was extracted from the **full-text paper**:

- First author
- Paper language

<img width="617" height="803" alt="Source" src="https://github.com/user-attachments/assets/9acd94ea-4349-4d43-bd04-771771708b83" />

### Final extraction

| Variable | Extracted information | Source |
|---|---|---|
| **1.1 DOI** | `10.1111/tmi.70043` | Meta Excel |
| **1.2 First author** | Tadesse AW | Full-text paper |
| **1.3 Title** | *Rates and Risk Factors for On-Treatment Mortality Among a Cohort of Adults Treated for Drug-Sensitive Tuberculosis: Analysis of Data From the Adherence Support Coalition to End Tuberculosis Consortium in Five Countries* | Meta Excel |
| **1.4 Paper language** | English | Full-text paper |
| **1.5 Journal name** | *Tropical Medicine & International Health* | Meta Excel |
| **1.6 Year of publication** | 2025 | Meta Excel |

> **Key point:** For the bibliographic information available in the Meta Excel spreadsheet, use the Meta Excel information rather than copying directly from the PDF. This helps maintain consistency across extractors and avoids formatting errors that can occur when copying text from PDFs.

-----
# 2. Context and Setting

This section demonstrates how information about the geographic context, study setting, and humanitarian crisis is extracted from the paper.

For this example, the study was conducted across five countries: Ethiopia, the Philippines, South Africa, Tanzania, and Ukraine. The ASCENT trials were conducted at the health facility level and included both small and large, rural and urban facilities. The paper also examined mortality during calendar periods corresponding to the COVID-19 pandemic and the war in Ukraine.

---

## 2.1 Geographic scale

**Extraction: Multi-country**

<img width="336" height="196" alt="context and setting 1" src="https://github.com/user-attachments/assets/c2ab9331-6960-447a-b222-4f4d2856083e" />

**Why?**

The study reports mortality data across more than one country. Therefore, the geographic scale is classified as **Multi-country**.

> **Key extraction point:** Select the geographic scale based on the countries represented in the study and the mortality data being reported.

---

## 2.2 Country

**Extraction:**

- Ethiopia
- Ukraine

<img width="359" height="823" alt="context and setting 2" src="https://github.com/user-attachments/assets/b892e70b-b699-49d0-bc0a-638b93c3b375" />

The paper includes mortality data from five countries:

- Ethiopia
- Philippines
- South Africa
- Tanzania
- Ukraine

However, the **Country** variable should only capture countries included in the review's predefined eligibility list.

For this example, **Ethiopia and Ukraine** are included in the predefined list of eligible countries. The Philippines, South Africa, and Tanzania are not included in the eligibility list and should therefore **not** be selected.

> **Important:** Please refer to the [Core Eligibility Criteria](Core-Eligibility-Criteria) page to check which countries are included in the review's predefined eligibility list.

> **Key extraction point:** Do not select a country simply because it is represented in the paper. Only select countries that are included in the review's predefined eligibility list.

---

## 2.3 Setting type

**Extraction:**

- Health facility
- Hospital

<img width="547" height="547" alt="context and settin setting  type" src="https://github.com/user-attachments/assets/7a567da1-ce36-459a-918b-0162ed33e31b" />

**Why?**

The paper states that the ASCENT trials were cluster-randomised at the **health facility level** and that the participating facilities included both small and large, rural and urban facilities.

The paper also reports the type of facility as **hospital versus non-hospital/health centre in Tanzania**, so **Hospital** is also explicitly represented in the study.

> **Key extraction point:** Select the setting types explicitly reported by the authors. Do not infer a community setting simply because participants were receiving care within their communities.

---

## 2.4 Crisis driver

**Extraction:**

- Armed conflict
- Epidemic/Pandemic

<img width="328" height="292" alt="2 4" src="https://github.com/user-attachments/assets/42dfcb6e-cea5-4c89-b1cb-b5b25f7e7854" />


**Why?**

The paper explicitly examines whether mortality differed by calendar period in relation to the **COVID-19 pandemic** and the **war in Ukraine**.

The authors identify the war in Ukraine as a period of conflict and analyse calendar periods in relation to the COVID-19 pandemic.

> **Key extraction point:** A crisis driver should only be selected when it forms part of the humanitarian crisis or context affecting the study population. Do not select a crisis driver simply because it is mentioned in the background or discussion.

---

## 2.4.1 Epidemic/pandemic type

**Extraction:**

- COVID-19

<img width="793" height="771" alt="2 4 1" src="https://github.com/user-attachments/assets/1b54d22d-afd2-4725-bc99-8e456b5040f6" />

**Why?**

The paper explicitly identifies the **COVID-19 pandemic** as a calendar-period factor examined in relation to mortality.

No other epidemic or pandemic is reported as a crisis driver.

---

## Key extraction lessons from this example

### 1. Check the eligibility criteria when extracting countries

The paper may include countries that are not part of the review's predefined eligibility list.

Only select countries that are included in the review's eligibility criteria.

> **Always check the [Core Eligibility Criteria](Core-Eligibility-Criteria) page if you are unsure whether a country is eligible.**

### 2. Geographic scale and country selection are different

The paper is **multi-country** because it reports mortality data across several countries.

However, the **Country** variable only includes countries from the predefined eligibility list.

For this example:

- **Geographic scale:** Multi-country
- **Eligible countries selected:** Ethiopia and Ukraine
- **Countries reported in the paper but not selected:** Philippines, South Africa, Tanzania

### 3. Do not infer setting

The paper explicitly reports health facilities and specifies hospital versus non-hospital/health-centre facilities in Tanzania. These can therefore be captured as setting types.

Do not add **Community** simply because patients may have received treatment while living in the community.

### 4. Only select explicitly reported crisis drivers

The paper explicitly discusses the COVID-19 pandemic and the war in Ukraine. These can therefore be captured as crisis drivers.

Do not add other crisis drivers based on general knowledge about the countries or the broader TB context.

### 5. Country-specific context can exist within a multi-country study

A multi-country study may contain different crisis contexts across countries.

Record the overall geographic scale based on the study's geographic coverage, while selecting only countries that are included in the review's predefined eligibility list.

Do not assume that every crisis driver applies to every country unless the authors explicitly state this.

----

# 3. Study Population

This section demonstrates how information about the study population is extracted from the paper.

For this example, the paper includes participants from five countries: Ethiopia, Tanzania, South Africa, the Philippines, and Ukraine. However, only **Ethiopia and Ukraine** are included in the review's predefined eligibility list.

> **Important:** For this review, extract population information only for countries included in the predefined eligibility list. Please refer to the [Core Eligibility Criteria](Core-Eligibility-Criteria) page if you are unsure whether a country is eligible.

---

## 3.1 Population type

**Extraction:**

<img width="648" height="690" alt="3 1" src="https://github.com/user-attachments/assets/cce5cf7e-465a-486e-ac2b-2d581d1dd3f1" />

- Adults

**Why?**

The study included adults aged 18 years and older who were receiving treatment for drug-sensitive tuberculosis (DS-TB).

The authors describe the study population as adults treated for DS-TB. :contentReference[oaicite:0]{index=0}

> **Key extraction point:** Select population categories that explicitly describe or define the study population. Do not select additional categories simply because a characteristic is reported in the paper.

For example, although the paper reports the sex distribution, **Women** and **Men** should not automatically be selected as population types because the study population was not defined specifically as women or men.

---

## 3.2 Population age

### Age unit

**Extraction: Years**

The study population consisted of adults aged 18 years and older.

### Minimum age

**Extraction: 18 years**

The study included participants aged 18 years and older.

### Maximum age

**Extraction: NR**

The paper does not report a maximum age for eligibility.

Although the paper presents an age category of **≥60 years**, this should not be interpreted as a maximum age of 60 years.

<img width="310" height="310" alt="3 2-3 4" src="https://github.com/user-attachments/assets/5710f52c-869a-4016-8834-f75b44116cf6" />

> **Key extraction point:** Do not use the upper limit of an age category as the maximum age of the study population. Record the maximum age as **NR** when no upper age limit is reported.

---

## 3.3 Total number of individuals (N)

**Extraction:**

- **Ethiopia:** 3,827 participants
- **Ukraine:** 2,968 participants

**Why?**

Table 1 reports the total number of participants separately for each country.

The paper includes participants from five countries, but only **Ethiopia and Ukraine** are included in the review's predefined eligibility list. Therefore, only the participant numbers for these two countries are extracted.

> **Important:** Keep the country-specific numbers separate. Do not combine the Ethiopia and Ukraine populations into a single total.

> **Important:** The total study population and the population used in the mortality-rate analysis are different. The total study population reported for the eligible countries is **3,827 participants in Ethiopia** and **2,968 participants in Ukraine**. The mortality-rate analysis uses smaller denominators, which should be recorded separately under the Mortality Outcomes section.

---

## 3.4 Socioeconomic characteristics

**Extraction:**

- Education level
- Household assets
- Socioeconomic quintiles
- Housing conditions

<img width="620" height="619" alt="3 5" src="https://github.com/user-attachments/assets/0a259d02-652b-4c34-a3fe-6aa5a8322482" />

**Why?**

The paper reports socioeconomic characteristics for **Ethiopia**. Educational attainment and marital status data were available in Ethiopia only. The paper also describes socioeconomic position and an overall measure of relative wealth in its analyses. :contentReference[oaicite:1]{index=1} :contentReference[oaicite:2]{index=2}

No specific socioeconomic characteristics are reported for **Ukraine** in the paper.

> **Key extraction point:** Record socioeconomic characteristics only when they are explicitly reported. If a characteristic is reported for one eligible country but not another, do not assume that it applies to both countries.

---

## 3.5 Socioeconomic characteristics – details

**Extraction:**

**Ethiopia:** Socioeconomic position was assessed using measures including education, household assets, and housing-related characteristics. A wealth index was used as an overall measure of relative wealth and grouped into quintiles.

**Ukraine:** No socioeconomic characteristics were reported.

**Why?**

The authors specifically report educational attainment and socioeconomic position for Ethiopia. They also state that educational attainment and marital status data were available in Ethiopia only. :contentReference[oaicite:3]{index=3}

> **Key extraction point:** Use this field to provide additional details about how socioeconomic characteristics were measured or categorised. Include country-specific information where relevant.

---

## 3.6 Other stratifications

**Extraction:**

- Sex
- HIV/ART status
- Previous TB
- TB diagnosis type
- Disease site (PTB/EPTB)
- Geographic area

**Why?**

The paper reports several characteristics used to describe or stratify the study population and/or examine associations with mortality. These include sex, previous TB, disease site, HIV/ART status, and TB diagnosis type. The analyses were conducted separately by country. :contentReference[oaicite:4]{index=4}

For this extraction, only information relating to **Ethiopia and Ukraine** should be considered.

> **Key extraction point:** Use this field for relevant population characteristics or stratifications that do not fit the predefined population-type or socioeconomic categories.

---

## Important distinction: Study population vs mortality analysis population

This paper reports different denominators for the overall study population and the mortality-rate analysis.

### Total study population

For **Question 3.3**, record:

- **Ethiopia:** 3,827 participants
- **Ukraine:** 2,968 participants

These are the total numbers of participants reported for the two eligible countries.

### Mortality analysis population

The mortality-rate analysis uses smaller denominators:

- **Ethiopia:** 1,718 participants; 130 deaths
- **Ukraine:** 1,256 participants; 293 deaths

The corresponding mortality rates were:

- **Ethiopia:** 7.6 deaths per 100 person-years
- **Ukraine:** 23.3 deaths per 100 person-years :contentReference[oaicite:5]{index=5}

> **Important:** Do not use the mortality-analysis denominators as the total study population in Question 3.3. The mortality-analysis denominators should be extracted later under the **Mortality Outcomes** section.

---

## Key extraction lessons from this example

### 1. Only extract eligible countries

The paper includes five countries, but the review's predefined eligibility list includes only **Ethiopia and Ukraine**.

Therefore, population information should only be extracted for these two countries.

Please check the [Core Eligibility Criteria](Core-Eligibility-Criteria) page if you are unsure whether a country is eligible.

### 2. Keep country-specific information separate

When the paper reports information separately by country, keep the information separate.

For example:

- Ethiopia: **3,827 participants**
- Ukraine: **2,968 participants**

Do not combine these into one total in the text-entry field.

### 3. Distinguish the total population from the analysis population

The total study population is different from the population included in the mortality-rate calculation.

For this paper:

- **Total population:** Ethiopia 3,827; Ukraine 2,968
- **Mortality analysis population:** Ethiopia 1,718; Ukraine 1,256

These should be recorded under their respective sections.

### 4. Do not infer a maximum age

The paper reports participants aged 18 years and older and presents an age category of ≥60 years.

This does not mean that the maximum age was 60 years.

Therefore:

- **Minimum age:** 18
- **Maximum age:** NR

### 5. Do not treat every reported characteristic as a population type

The paper reports characteristics such as sex, HIV status, previous TB, and disease site.

These should not automatically be selected as **Population type**. Population type should reflect characteristics that define or explicitly describe the study population.

### 6. Preserve country-specific reporting

If a characteristic is reported for one eligible country but not another, record it as reported rather than assuming that the information applies to both.

For example, educational attainment and marital status data were available in **Ethiopia only**. :contentReference[oaicite:6]{index=6}
```
