## About Me

I am developing skills in Python, data analysis, and visualization. 

## Technical Skills

- Python and data processing
- Data cleaning and exploratory data analysis
- Data visualization
- GitHub and project documentation

## Featured Project: Identifying and Analyzing Governance Pain Points and Incidents of E-bikes Based on Online Community Platform Data: A Case Study of Guangzhou, China

### Research Question

What governance pain points and incidents appear in online discussions about e-bikes in Guangzhou? How do stakeholder stances differ, and what patterns emerge across districts and named places?

### Approach

Our team collected public posts and comments, cleaned the text, and used a large language model to identify speakers, stances, governance issues, incidents, locations, and suggestions. We evaluated model-generated labels against human annotations and explored the results using Sankey diagrams, pie charts, word clouds, maps, and heatmaps.

My contributions included applying the shared annotation protocol to an assigned sample, discussing ambiguous cases, computing and visualizing confusion matrices, and revising the final presentation to explain the findings and their limitations clearly.

### Visualization

[Governance pain points and events discussed in the Guangzhou e-bike dataset](https://github.com/KOUCHIWAI/data-science-project/tree/24caa1643a7e7d748db24f62464a7a08b16b0cca/Visual%20diagrams))

 - Main result figures used in the report
 - Composite: district map plus location word clouds 
 - Validation design: what was compared against what 
 - Agreement and macro-F1 summary                    
 - One confusion matrix per coded dimension          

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
