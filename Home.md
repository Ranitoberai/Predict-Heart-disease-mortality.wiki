Welcome to the Predict-Heart-disease-mortality wiki!

Description

The goal is to predict the rate of heart disease (per 100,000 individuals) across the United States at the county-level from other socioeconomic indicators. The data is compiled from a wide range of sources.
There are 33 variables in this dataset. Each row in the dataset represents a United States county, and the dataset we are working with covers two particular years, denoted a, and b We don't provide a unique identifier for an individual county, just a row_id for each row.
The variables in the dataset have names that of the form category__variable, where category is the high level category of the variable (e.g. econ or health). variable is what the specific column contains. Both training and test dataset are from same population. 
We're trying to predict the variable heart_disease_mortality_per_100k (a positive integer), for each row of the test data set.



Attributes

area — information about the county

1)	area__rucc — Rural-Urban Continuum Codes "form a classification scheme that distinguishes metropolitan counties by the population size of their metro area, and nonmetropolitan counties by degree of urbanization and adjacency to a metro area. 

2)	area__urban_influence — Urban Influence Codes "form a classification scheme that distinguishes metropolitan counties by population size of their metro area, and nonmetropolitan counties by size of the largest city or town and proximity to metro and micropolitan areas." 

econ — economic indicators

3)	econ__economic_typology — County Typology Codes "classify all U.S. counties according to six mutually exclusive categories of economic dependence and six overlapping categories of policy-relevant themes. The economic dependence types include farming, mining, manufacturing, Federal/State government, recreation, and nonspecialized counties. 

4)	econ__pct_civilian_labor — Civilian labour force, annual average, as percent of population 

5)	econ__pct_unemployment — Unemployment, annual average, as percent of population  

6)	econ__pct_uninsured_adults — Percent of adults without health insurance 
              health — health indicators
7)	health__pct_adult_obesity — Percent of adults who meet clinical definition of obese 
8)	health__pct_adult_smoking — Percent of adults who smoke 
9)	health__pct_diabetes — Percent of population with diabetes 
10)	health__pct_low_birthweight — Percent of babies born with low birth weight 
11)	health__pct_excessive_drinking — Percent of adult population that engages in excessive consumption of alcohol 
12)	health__pct_physical_inacticity — Percent of adult population that is physically inactive 
13)	health__air_pollution_particulate_matter — Fine particulate matter in µg/m³ 
14)	health__homicides_per_100k — Deaths by homicide per 100,000 population 
15)	health__motor_vehicle_crash_deaths_per_100k — Deaths by motor vehicle crash per 100,000 population 
16)	health__pop_per_dentist — Population per dentist (HRSA Area Resource File)
17)	health__pop_per_primary_care_physician — Population per Primary Care Physician  
demo — demographics information
18)	demo__pct_female — Percent of population that is female 
19)	demo__pct_below_18_years_of_age — Percent of population that is below 18 years of age 
20)	demo__pct_aged_65_years_and_older — Percent of population that is aged 65 years or older 
21)	demo__pct_hispanic — Percent of population that identifies as 
22)	demo__pct_non_hispanic_african_american — Percent of population that identifies as African American 
23)	demo__pct_non_hispanic_white — Percent of population that identifies as Hispanic and White 
24)	demo__pct_american_indian_or_alaskan_native — Percent of population that identifies as Native American 
25)	demo__pct_asian — Percent of population that identifies as Asian 
26)	demo__pct_adults_less_than_a_high_school_diploma — Percent of adult population that does not have a high school diploma 
27)	demo__pct_adults_with_high_school_diploma — Percent of adult population which has a high school diploma as highest level of education achieved 
28)	demo__pct_adults_with_some_college — Percent of adult population which has some college as highest level of education achieved 
29)	demo__pct_adults_bachelors_or_higher — Percent of adult population which has a bachelor's degree or higher as highest level of education achieved 
30)	demo__birth_rate_per_1k — Births per 1,000 of population 
31)	demo__death_rate_per_1k — Deaths per 1,000 of population 



