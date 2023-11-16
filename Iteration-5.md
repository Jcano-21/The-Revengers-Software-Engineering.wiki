## [System Design Document (SDD)](https://github.com/edogdu/software-engineering-course/wiki/Iteration-5:-Final-Design#system-design-document-sdd)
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
 The current software arcituecture only utilizes an SQL database to hold the data. For the front end we will use ploty and Flask to visualize the data.

3. Proposed software architecture
* Overview
 The system is comprised of the back-end Python libraries Pandas, NumPY, SQLAlchemy, MySQL.Connector, Tensorflow, and Flask . SQLAlchemy and MySQL.Connector will be used to interface Python with an SQL database alongside quering the database. Pandas will then package all queried data in dataframes. From there, NumPY will process data and make all necessary calculations thereon. The data will be sent back to pandas to be packaged and fed to the predictive model and processes by TensorFlow. All predictions are then sent to the JavaScript based front end via Flask for user interpretation.
* Subsystem decomposition
[UML Package Diagram]
![SubsystemDecomposition](https://github.com/Jcano-21/The-Revengers-Software-Engineering/assets/131983721/4087b0bc-e852-4728-a1eb-55f2eda189da)

* Hardware/software mapping
[UML Deployment Diagram]
![Deployment](https://github.com/Jcano-21/The-Revengers-Software-Engineering/assets/131983721/a837c790-808b-4f00-9381-bb6be87a1e2b)

* Persistent data management MySQL Server
[Entity-Relationship Diagram]
![EntityRelationship (1)](https://github.com/Jcano-21/The-Revengers-Software-Engineering/assets/131983721/55d22427-6100-4d46-94bc-edf9e84d9d8d)



* Access control and security
Access matrix, which users access which parts of the software.
![AC_Matrix drawio (1)](https://github.com/Jcano-21/The-Revengers-Software-Engineering/assets/143526741/ccc76319-fe2d-40b1-abf1-406d82b186df)

* Global software control
 Since the data is being held on mySQL there is no synchorization issues as the database will be updated as Barrios sees fits. Barrios will be the only company to adjust the database and software.
* Boundary conditions
 The software will only be used by Barrios and they can easily add users that can start the software with access controls and will also have the power to shutdown the system if there is a breach with a command. Errors will be prompted on the screen If for instance they import the wrong file type or input the wrong value/characters in thresholds.


4. Subsystem services
UML Class Diagram for each subsystem in 3.ii

* Presentation Layer
> ![PresentationLayer (1)](https://github.com/Jcano-21/The-Revengers-Software-Engineering/assets/131983721/c84a7b9e-a3da-4967-9302-446732805f4e)

* Inventory Data
> ![InventoryData (1)](https://github.com/Jcano-21/The-Revengers-Software-Engineering/assets/131983721/1bd87447-7396-42d5-b4af-592f85d60453)

*  Predictive Modal
> ![Predictions (1)](https://github.com/Jcano-21/The-Revengers-Software-Engineering/assets/131983721/ca92fb32-62f3-4fb9-a8aa-5570a565ebcf)

5. Implementation
* Project Folder Structure
> The main project folder contains all Python files. .idea, .vs, .vscode, and _pycache_ are used by Visual Code IDE and Python for project management. The venv folder contains the virtual environment files used by Flask to run in a virtual environment. 
> > Main responsible developers: Joses Cano, Mark Cox, and Htoo Myat. 

> The static folder contains css, js, images, and other static files accessed by Flask. The templates folder contains all HTML files accessed by flask.  
> > Main responsible developers: Roberto Lopez and Erik Zuniga.

* User view of current system. Find Range of Dates.
![FindRangeOfDates](https://github.com/Jcano-21/The-Revengers-Software-Engineering/assets/131983721/a126b863-0603-4aa6-9b83-f547729debba)

* Dev view of current system. Calculate consumptions and resupply, awaiting presentation layer implementation.
![resupply](https://github.com/Jcano-21/The-Revengers-Software-Engineering/assets/131983721/643261d9-4465-432a-8bc8-caee91b8cd59)

* Glossary
### Appendix. Project Plan

* Project tasks (product backlog) and time needed to implement with a deadline.
![Progress drawio](https://github.com/Jcano-21/The-Revengers-Software-Engineering/assets/143526741/7c19af69-87c6-4566-a71d-112b2953b87d)



