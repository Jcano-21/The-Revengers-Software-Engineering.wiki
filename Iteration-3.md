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

## Introduction
### Purpose of the system
Predictive International Space Station Inventory Application utilizes predictive models. The program will query data from a MySQL database and process the data. The data will be used to make predictions to help aid in ISS resupply and flight planning.
### Scope of the system
The system facilitates coordination with supply missions, allowing for seamless replenishment of resources.
### Objectives and success criteria of the project
The objective and success criteria of this application is to provide accurate and precise predictive analytics from accessible data from the Barrios Technology .csv file.
### Definitions, acronyms, & abbreviations
As coded in the very first lines of calculate_consumption_percent_difference.py, we will be conventionally importing pandas module as pd and numpy module as np.

### References
n/a
### Overview
An application that will assist in measuring, and planning for future space flights to the International Space Station with inventory related concerns. 
## Current System
Under the current system the quantities are manually tracked of certain items such as — ACY Inserts, Filter Inserts, Food, Food-RS, Food-US, KTO, Pretreat Tanks— in a csv file. Additionally it tracks other characteristics such as dates, ownership, and location. The system can now calculate consumption rates over a time interval for a certain item and can predict all inventory over the given CSV file. The consummation rates can also show resupply rates and percent differences from thresholds. 

# Proposed System
The system will include queries of an SQL database to collect data to calculate consumption rates, calculate  resupply quantities, and optimize resupply quantities. All data will be packaged into a dataframe and data will be processed using numpy. This data will be processed to be fed to a predictive model and predictions and relevant data will be sent to a user interface.
### Overview
The system is comprised of the back-end Python libraries Pandas, NumPY, SQLAlchemy, MySQL.Connector, Tensorflow, and Django. SQLAlchemy and MySQL.Connector will be used to interface Python with an SQL database alongside quering the database. Pandas will then package all queried data in dataframes. From there, NumPY will process data and make all necessary calculations thereon. The data will be sent back to pandas to be packaged and fed to the predictive model and processes by TensorFlow. All predictions are then sent to the JavaScript based front end via Django for user interpretation.

### Functional Requirements
* Upload data from CSV into SQL database
* Filter data before it reaches SQL database with queries
* Calculate Percent Difference in Consumption Rates
* Determine Resupply Quantities to Sustain Supplies
* Optimize Resupply Quantities
* Predict month in next two years that is most likely to incur a violation of minimum supply threshold.
* Predict which consumable item(s) in the next two years that  are most likely to incur a violation of minimum supply.
* Measure the data and output the historical data in graphical format
* Predict where supply will be at certain date in the future via predictive modeling series
* Compare our predictive data to the correct historical data
* Output data visualization 
* Prompt when supplies approach minimal threshold +10% safety factor
* Use data to find troublesome time periods where supplies are at risk at dropping below the thresholds
* Save data and thresholds
* Adjust thresholds
### Non-functional Requirements
### Usability
Our users will be able to calculate the difference between the historical consumable usage rate and actual calculated usage rate. This can be easily done by importing the required files and looking up the data.

### Reliability
We loop through the required databases in order to attain vital information. In the following steps, we use methods such as .mean() from NumPY to calculate the desired results to display the data as reliably and accurately as possible.

### Performance
We import different modules and use suitable methods from the modules to reduce runtime during calculations.

### Supportability
Our program will be compatible exclusively for desktops in order to provide more convenient user interface.
 
### Implementation
Implementation of HTML and CSS code is utilized inside the front-end for the webpage layout, design and user interaction purposes. Implementation of Python code in the back-end — with methods from other modules— allows for reliable data predictions and calculations.

### Interface
Our interface is simple and only consists of a few buttons and one graph with relevant data shown on screen.

### Packaging
Our software will be deployed and packaged as a JavaScript based Web application.

### Legal
<Old>
 Our project does not deal with sensitive or legal data.
<New>
All data used was cleared for public release by Barrios.

### System Models
![System](https://github.com/Jcano-21/The-Revengers-Software-Engineering/assets/131983721/be73bac3-cdb2-4ab6-bdf4-07c560154e73)

### Scenarios, for Importing a file
![Sequnces drawio](https://github.com/Jcano-21/The-Revengers-Software-Engineering/assets/143526741/7c7402a5-c464-43e1-b4ef-ff0212e39596)

### Use Case Model
![UML Use Case Diagram](https://github.com/Jcano-21/The-Revengers-Software-Engineering/assets/143526741/c79f7b63-630a-4a37-af23-7276972f0d7d)
### Object Model
![Class_Diagram drawio (2)](https://github.com/Jcano-21/The-Revengers-Software-Engineering/assets/143526741/dfbb33f5-8284-45f9-b53f-f624325e7d3e)
### Dynamic Model, for requesting data vizualiation after inputing thresholds
![SequenceDiagram (1)](https://github.com/Jcano-21/The-Revengers-Software-Engineering/assets/131983721/6b2c8da1-769a-40ce-ae91-6edbad4173e9)
### User Interface — Navigational Paths and Screen Mock-ups
![Screens drawio](https://github.com/Jcano-21/The-Revengers-Software-Engineering/assets/143526741/11c7a0d4-5cbf-48c4-97f9-65d00b836998)

**Intermediate Screen* zoomed in for clarity
<img width="896" alt="Intermediate" src="https://github.com/Jcano-21/The-Revengers-Software-Engineering/assets/143526741/f0c02b2f-55ab-4d54-b330-d2aa6f77032b">

## Glossary
When mentioning caterogires we refer to the basic 7 that barrios wanted us to focus on:
ACY Inserts, Filter Inserts, Food, Food-RS, Food-US, KTO, Pretreat Tanks

# First Implementation
We have import the Barrois sample data from the CSV into. The data is then filtered and the user then can select a time frame to view formatted data that shows show quantites of categories, depletion rate, and supply rate.

[SQL Database]
[Database](https://github.com/Jcano-21/The-Revengers-Software-Engineering/blob/main/Barrios.rar)
We have gathered the csv data into an SQL database that holds the quantaties of the categories.

[Machine Learning Prediction Model]
[Prediction Modeling](https://github.com/Jcano-21/The-Revengers-Software-Engineering/blob/main/consumables.py)
 We will be using a neuro network that takes the data we import and feeds it through the a prediction model and essestially makes an accurage regression line that predicts data over a time interval. With it we can make predictions about resuply rates and items that can be in critical condition.

[Data Visualization]
[Visualization](https://github.com/Jcano-21/The-Revengers-Software-Engineering/blob/main/info.css)
For our data visualization methods we will be using Django that shows all of are data in graph form. Showing quantites, spikes/dips, thresholds, and danger levels. 

