**Project name**
Cyber Incidents trends in Washington.

**Team info:**

Team Name: Digital Builders

Team Member:
Tony Garcia - tgarcia14@angelo.edu
Kevin Minzenmayer - kminzenmayer@angelo.edu

**Project description:**
Digital Builders plans to analyze the recent cybersecurity incidents in Washington State a major technical state that rivals California and Texas. We plan to investigate the cause of these incidents(Malware, Phishing, Ransomware, etc.). Find how long companies take to recover from these incidents. Use regression modeling to forecast possible cyber attacks in the future. Our research into this dataset will inform cybersecurity experts in Washington about what major cybersecurity threats are prominent and what possible trends might occur in the future so that way they can implement policies that can further prevent future breaches.

**Dataset:**
https://catalog.data.gov/dataset/data-breach-notifications-affecting-washington-residents
This dataset was provided by the Attorney General’s Office from Washington state we plan to use this dataset to view the current status of cyber attacks in the state of Washington. This dataset contains 1214 data breach instances from the state of Washington its data features include: 

* DateAware and DateSubmitted: Dates when the breach was detected and reported.
* DataBreachCause: Cause of the breach (e.g., phishing, malware).
* WashingtoniansAffected: Number of residents affected.
* IndustryType and BusinessType: Types of industries and businesses involved.
* CyberattackType: Specific attack types for cyber breaches.
* DaysToContainBreach and DaysToIdentifyBreach: Time metrics related to breach containment and identification.
* DaysElapsedBeforeNotification: Time taken before affected individuals were notified.


**Project details:**
* Data Wrangling: This particular dataset does have some empty data frames for some of the rows we will either have to remove them from the dataset or input data into them. We also need to standardize some of the data from float values to int values.

* Data Exploration: Explore trends between the type of malware and the type it takes to recover, and the number of people affected. Which industries are most affected by the various kinds of data breaches.

* Model Building: Use the trends we explored in a regression model to predict which kind of data breaches and the type of malware might become more prominent in the future.


**References:**
Markos, Ereni, et al. "Are data breaches the new norm? Exploring data breach trends, consumer sentiment, and responses to security invasions." Journal of Consumer Affairs 57.3 (2023): 1089-1119.


