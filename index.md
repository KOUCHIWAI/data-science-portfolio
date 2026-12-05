---
title: KOU CHI WAI | Data Science Portfolio
---

## About Me

A Master's student in Data Science (Artificial Intelligence Applications) at the University of Macau

I am developing skills in Python, data analysis, and visualization. 


## Technical Skills

- **Programming & Databases:** Python (Pandas, NumPy, Scikit-learn)
- **Data cleaning and exploratory data analysis**
- **Data visualization:** Matplotlib, Seaborn
- **Tools & Documentation:** Git, GitHub, Jupyter Notebook, Technical Report Writing


## Featured Project 1: Identifying and Analyzing Governance Pain Points and Incidents of E-bikes Based on Online Community Platform Data: A Case Study of Guangzhou, China

### Research Question

What governance pain points and incidents appear in online discussions about e-bikes in Guangzhou? How do stakeholder stances differ, and what patterns emerge across districts and named places?


### Approach

Our team collected public posts and comments, cleaned the text, and used a large language model to identify speakers, stances, governance issues, incidents, locations, and suggestions. We evaluated model-generated labels against human annotations and explored the results using Sankey diagrams, pie charts, word clouds, maps, and heatmaps.


### Data Collection and Processing

1. Collection & Initial Cleaning: Text data was collected via a custom Python web crawler, followed by data export, deduplication, and an initial round of noise cancellation.
2. Semantic Modelling & Deep Cleaning: The DeepSeek API was used for semantic analysis and hierarchical modelling. A second deep noise-cancellation step filtered out unrelated content and pure tags, followed by single-event extraction.
3. Annotation & Validation: The processed data was further excavated for governance advice and pain points, followed by comprehensive data improvement and accuracy validation to generate the final workbook.


### Visualization

[Governance pain points and events discussed in the Guangzhou e-bike dataset](https://github.com/KOUCHIWAI/data-science-project/tree/24caa1643a7e7d748db24f62464a7a08b16b0cca/Visual%20diagrams))
 - Main result figures
 - Composite: district map plus location word clouds 
 - Validation design: what was compared against what 
 - Agreement and macro-F1 summary                    
 - One confusion matrix per coded dimension

#### **Examples：**

##### **1. Who expresses which stance?**

![Sankey diagram linking speaker types with stance labels in the Guangzhou e-bike discussion dataset](Featured Project 1 - Visual diagrams/【Figure 1】.jpg)

The Sankey diagram links speaker types to the stances assigned to their texts. Residents and e-bike owners contribute the largest speaker-type counts. Band widths represent coded associations, so a wider flow can reflect a larger group rather than a stronger preference within that group. This view supports exploratory stakeholder comparison.


##### **2. Which governance problems stand out?**

![Pie chart and word cloud summarizing governance pain-point labels, including road-space conflicts, infrastructure gaps, registration and enforcement concerns](Featured Project 1 - Visual diagrams/【Figure 2】.jpg)

The pie chart summarizes **8,856 governance pain-point labels**. Competition with motor traffic accounts for **16.8%**, followed by insufficient non-motorized infrastructure at **15.9%** and parking or riding on sidewalks at **12.9%**. The surrounding word cloud highlights additional labels, including complicated registration and inconsistent enforcement. Together, the views draw attention to road-space allocation and administrative concerns; the percentages describe label assignments in the sample, not the share of residents experiencing each problem.


##### **3. Where are places mentioned?**

![Guangzhou district map shaded by text-mention counts, surrounded by a word cloud of named places](Featured Project 1 - Visual diagrams/05-map-and-wordclouds.jpg)

The district map shows the distribution of district mentions in the collected texts. The place-name cloud adds context through references such as metro entrances, the Inner Ring Road and Zhongda Fabric Market. These mentions suggest locations for follow-up investigation, but they do not establish verified incident locations or local risk. The positions of words in the cloud are not geographic coordinates.


##### **4. How reliable are the stance labels?**

![Confusion matrix comparing human reference stance labels in rows with model predictions in columns](Featured Project 1 - Visual diagrams/【Accuracy Validation 04】Confusion Matrix 02：Stances.jpg)

The confusion matrix compares human reference labels with model predictions. Diagonal cells show matches; off-diagonal cells reveal disagreements. For example, **29** texts labelled *Neutral* by humans were predicted as *Unclear stance*, while **25** were predicted as *Negative only*. This makes specific classification errors visible and helps guide annotation-rule or prompt refinement. It also explains why the stakeholder patterns above should remain exploratory.


### Findings

- Competition with motor traffic accounted for **16.8%** of the 8,856 governance pain-point labels, followed by insufficient non-motorized infrastructure at **15.9%**.
- Impoundment or official penalties accounted for **55.1%** of the 4,506 event and outcome labels.
- Stronger enforcement and oversight accounted for **53.7%** of the 17,173 recommendation main-category labels.

These findings identify prominent concerns in the collected discussions and suggest topics for further investigation into road space, infrastructure, and enforcement.


### Limitation

The results describe the collected texts and their assigned labels. Platform participation and search criteria limit representativeness. Model reliability also varies by dimension: stance classification had a micro-F1 of 0.45, so stakeholder comparisons remain exploratory. Label shares are not percentages of residents, and district mention counts do not establish actual incident rates or local risk.


### Project Repository
[View the code and README](https://github.com/KOUCHIWAI/data-science-project.git)


### Status

Completed
