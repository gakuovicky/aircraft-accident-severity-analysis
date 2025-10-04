# Aircraft Accident Severity and Safety Recommendations

An in depth analysis of **NTSB aviation accident data** was carried out to solve a critical business problem: determining the lowest-risk aircraft for a company expanding its portfolio into the aviation industry. The study zeroed in on the key factors aiding to accident **severity**, using the **Average Fatal Injuries per Accident** as the primary measure.

## Business Understanding

This project tackles the preliminary risk analysis nedded by the **Head of the new Aviation Division** to inform calculated aircraft purchasing decisions. The audience needs **practical non technical insights** obtained from the data analysis. 

### Stakeholder and Key Business Questions

* **Stakeholder:** Head of the current Aviation Division, whose objective is to mitigate risk and enhance safety in new aircraft operations. 
* **Key Business Questions:** 
    1. In order to identify which engine class has the biggest risk, what is the correlation between the average number of fatal injuries per accident and the various **Engine Types**?
    2. In terms of technical attention, what **Broad Phase of flight** such as takeoff, cruise and landing has the greatest average risk of fatal injury?
    3. In what way should risk mitigation techniques be influenced by the breakdown of **accident severity** among the various flight phases? 

    ## Data Understanding and Analysis

    ### Interactive Dashboard

    Stakeholders can examine accident frequency and severity by Engine Type and Flight Phase using the comprehensive interactive dashboard, which is accessible online.

    **Tableau Dashboard Link** https://public.tableau.com/app/profile/vicky.gakuo/viz/AviationAccidentRiskAssessment_/AircraftRiskAssessment 
    **Presentation slides** presentation/project_slides.pdf

    ### Source and Description of Data

    The data used is the **NTSB Aviation Accident Data** from the 'Aviation_Data.csv' file, supplying documentation of aircraft incidents. https://github.com/learn-co-curriculum/dsc-phase-1-project-v3/blob/master/data/Aviation_Data.csv

    **Data Preparation:**
    * In the target variable('Total.Fatal.Injuries'), missing values were imputed using **0**.
    * In order to infer missing categorical variable such as 'Engine.Type', the **mode** was used. 
    * Throughout the analysis process, explicit string values for "unknown" categories such as "Unknown", "None", and "NaN's" were filtered out to guarantee accuracy.

### Three Visualizations

The key conclusions that went into creating the final business suggestions are depicted in the following charts.

1. **Average Fatal Injuries by Top 5 Engine Types**

2. **Average Fatatlities by Broad Phase of Flight**

3. **Accident Severity by Flight Phase**



## Conclusion

### Summary of Conclusions
The correlation involving accident severity average fata injuries and features engine type, flight phase was properly evaluated by the analysis. The outcomes indicate some technical and operational regions that may substantially decrease te risk of fatalities in later operations if they are targeted. 

### Three Relevant Findings

1. **Finding 1 Engine Type Risk:** The **highest average fatal injury rate (1.84 deaths per incident)** is seen in accidents involving the **Turbo Fan** engine type, suggesting that this class of aircraft has the highest seveity risk even if it occurs less frequently overall
2. **Finding 2 Phase of Flight Risk:** The **highest avaerage number of fatlities per accident (o.87 fatalities per incident)** occurs during the **climb** phase of flight, making it the most crucial operational window for targeted safety and training procedures.
3. **Finding 3 Risk Mitigation:** During the **Landing** phase, **Reciprocating**engines have the highest accident rate. Even though there are just 0.03 deaths on average, this combination has the highest poential for overall accident reduction by straightforward operational policy modifications. 


## Project Files and Repository Structure

The repository is organized to ensure all deliverables are easily accessible and traceable:

* **Final Notebook:** [Aircraft\_Analysis.ipynb](Aircraft_Analysis.ipynb) 
* **Data Folder:** 'data/' (contains the source data file, 'Aviation_Data.csv')
* **Presentation File:** 'presentation/project_slides.pdf'






 
 

