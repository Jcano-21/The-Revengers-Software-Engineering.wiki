## [System Design Document (SDD)](https://github.com/edogdu/software-engineering-course/wiki/Iteration-4:-Design#system-design-document-sdd)
1. Introduction
* Purpose of the system
 The purpose of the inventory tracking system for the International Space Station (ISS) is to provide meticulous and static data management of all essential supplies and equipment onboard.

* Design goals
 The main design goals of the software are to: 
* Calculate Percent Difference in Consumption Rates
* Determine Resupply Quantities to Sustain Supplies
* Optimize Resupply Quantities
* Predict month in next two years that is most likely to incur a violation of minimum supply threshold.
* Predict which consumable item(s) in the next two years that  are most likely to incur a violation of minimum supply.
* Measure the data and output the historical data in graphical format
* Definitions, acronyms, and abbreviations
 As coded in the very first lines of calculate_consumption_percent_difference.py, we will be conventionally importing pandas module as pd and numpy module as np.

* References
n/a
* Overview
 An application that will assist in measuring, and planning for future space flights to the International Space Station with inventory related concerns.

2. Current software architecture
 The current software arcituecture only utilizes an SQL database to hold the data. For the front end we will use ploty and Django to visualize the data.

3. Proposed software architecture
* Overview
 The system is comprised of the back-end Python libraries Pandas, NumPY, SQLAlchemy, MySQL.Connector, Tensorflow, and Django. SQLAlchemy and MySQL.Connector will be used to interface Python with an SQL database alongside quering the database. Pandas will then package all queried data in dataframes. From there, NumPY will process data and make all necessary calculations thereon. The data will be sent back to pandas to be packaged and fed to the predictive model and processes by TensorFlow. All predictions are then sent to the JavaScript based front end via Django for user interpretation.
* Subsystem decomposition
[UML Package Diagram]
![Packages](https://github.com/Jcano-21/The-Revengers-Software-Engineering/assets/131983721/af992c9b-4899-49c5-9a27-fc303b01c226)

* Hardware/software mapping
[UML Deployment Diagram]
![Hard](https://github.com/Jcano-21/The-Revengers-Software-Engineering/assets/143526741/81353853-85b9-4d2c-a5da-61bb1a2987a5)

* Persistent data management
[Entity-Relationship Diagram]
![Relationship](https://github.com/Jcano-21/The-Revengers-Software-Engineering/assets/143526741/63cf833b-fedf-4bf2-986e-ff104841da93)


* Access control and security
Access matrix, which users access which parts of the software.
![AC_Matrix drawio (1)](https://github.com/Jcano-21/The-Revengers-Software-Engineering/assets/143526741/ccc76319-fe2d-40b1-abf1-406d82b186df)

* Global software control
 Since the data is being held on mySQL there is no synchorization issues as the database will be updated as Barrios sees fits. Barrios will be the only company to adjust the database and software.
* Boundary conditions
 The software will only be used by Barrios and they can easily add users that can start the software with access controls and will also have the power to shutdown the system if there is a breach with a command. Errors will be prompted on the screen. If for instance they import the wrong file type or input the wrong value/characters in thresholds.
4. Subsystem services
UML Class Diagram for each subsystem in 3.ii
![Sub](https://github.com/Jcano-21/The-Revengers-Software-Engineering/assets/143526741/f55b9ec5-003f-46bb-b757-cfbeae2a0d37)


* Glossary
### Appendix. Project Plan

* Project tasks (product backlog) and time needed to implement with a deadline.
![Progress drawio](https://github.com/Jcano-21/The-Revengers-Software-Engineering/assets/143526741/7c19af69-87c6-4566-a71d-112b2953b87d)
