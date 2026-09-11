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

## 2.3.1 Other setting type

**Extraction: Leave blank**

No setting type outside the predefined options was reported.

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

## 2.4.1.1 Other epidemic/pandemic

**Extraction: Leave blank**

COVID-19 is included in the predefined response options, so no other specification is required.

---

## 2.4.2 Natural/climate-related hazard type

**Extraction: Leave blank**

The paper does not report a natural or climate-related hazard contributing to the humanitarian crisis.

---

## 2.4.2.1 Other natural/climate-related hazard

**Extraction: Leave blank**

No other natural or climate-related hazard is reported.

---

## 2.4.3 Other crisis driver

**Extraction: Leave blank**

No additional crisis driver outside the predefined response options is reported.

---

# Key extraction lessons from this example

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