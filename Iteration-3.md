# Attendance on 10/16/2023
* Roberto Lopez
* Jose Cano
* Erik Zuñiga
* Mark Cox
* Htoo Myat

# Requirement Analysis Document
## Proposal Barrios Technologies 
* Roberto Lopez
* Jose Cano
* Erik Zuñiga
* Mark Cox
* Htoo Myat

## Table of Contents
* Introduction	        3
* Current System	3
* Proposed System	3
* Glossary	        4

## Introduction
### Purpose of the system
The purpose of the inventory tracking system for the International Space Station (ISS) is to provide meticulous and static data management of all essential supplies and equipment onboard.
### Scope of the system
It facilitates coordination with supply missions, allowing for seamless replenishment of resources
### Objectives and success criteria of the project
The main objective of this application is to provide accurate and precise predictive analytics from accessible data from the Barrios Technology .csv file. The application would be successful if it follows the given criteria
### Definitions, acronyms, & abbreviations
### References
### Overview
An application that will assist in measuring, and planning for future space flights to the International Space Station with inventory related concerns. 
## Current System
The current system utilizes Python and SQL queries that pulls data from the .csv file and imports the data into an SQL database that holds quantities of the established categories — ACY Inserts, Filter Inserts, Food, Food-RS, Food-US, KTO, Pretreat Tanks — and runs Python scripts on the data that finds the consumption rate of each category. 

# Proposed System
The system will include queries of an SQL database to collect data to calculate consumption rates, calculate  resupply quantities, and optimize resupply quantities. All data will be packaged into a dataframe and data will be processed using numpy. This data will be processed to be fed to a predictive model and predictions and relevant data will be sent to a user interface.
### Overview
The system is comprised of the back end python libraries pandas, numpy, SQLAlchemy, MySQL.Connector, and Tensorflow. SQLAlchemy and MySQL.Connector will be used to interface python with an SQL database and query the database. Pandas will then package all queried data in dataframes. From their numpy will process data and make all necessary calculations

### Functional Requirements
* Calculate Percent Difference in Consumption Rates
* Determine Resupply Quantities to Sustain Supplies
* Optimize Resupply Quantities
* Predict month in next two years that is most likely to incur a violation of minimum supply threshold.
* Predict which consumable item(s) in the next two years that  are most likely to incur a violation of minimum supply.
* Measure the data and output the historical data in graphical format
* Predict where supply will be at certain date in the future via predictive modeling series
* Compare our predictive data to the correct historical data
* Prompt when supplies approach minimal threshold +10% safety factor
* Use data to find troublesome time periods where supplies are at risk at dropping below the thresholds
### Non-functional Requirements
### Usability
Our users will be able to calculate the difference between the historical consumable usage rate and actual calculated usage rate. This can be easily done by importing the required files and looking up the data.

### Reliability
We loop through the required databases in order to attain our important information. In the next step, we use methods such as .mean() of numpy to calculate the desired results to display the data as reliable as possible.

### Performance
In stead of repeating lines of codes, we imported different modules and use suitable methods from the modules to reduce the amount of runtime during the calculations.

### Supportability
Our program will be compatible exclusively for the desktops in order to provide better interface and more convenient user interface.
 
### Implementation
### Interface
Our interface is simple and only consists of a few buttons and one graph with relevant data shown on screen.


### Packaging
### Legal
 Our project does not deal with sensitive or legal data.
### System Models
### Scenarios
### Use Case Model
### Object Model
### Dynamic Model
### User Interface — Navigational Paths and Screen Mock-ups
**Home Screen**
![image](https://github.com/Jcano-21/The-Revengers-Software-Engineering/assets/107773377/0d10edf7-d7b5-43dc-a4c5-27fbd9b01a8e)

**Data Screen** _(Missing graph data)_
![image](https://github.com/Jcano-21/The-Revengers-Software-Engineering/assets/107773377/a7c74c69-384f-4f6a-a2f7-2333fc655769)

## Glossary
### Table of Contents

**Introduction**
* Purpose of the system
* Scope of the system
* Objectives and success criteria of the project
* Definitions, acronyms, and abbreviations
* References
* Overview

**Current System**

**Proposed System**
* Overview
* Functional requirements
* Non functional requirements
* Usability: 
* Reliability
* Performance
* Supportability
* Implementation
* Interface
* Packaging
* Legal


