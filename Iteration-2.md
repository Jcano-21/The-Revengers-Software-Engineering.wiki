Attendance on 10/5/2023
-Roberto Lopez
-Mark Cox
-Htoo Myat Maung
-Jose Cano

* Predictive ISS Inventory Application

> ![image](https://github.com/Jcano-21/The-Revengers-Software-Engineering/assets/144146814/e74db3e1-7f90-4361-8f4c-c093aaef8fd0)
* Predictive International Space Station Inventory Application utilizes predictive models. The program will query data from a MySQL database and process the data. The data will be used to make predictions to help aid in ISS resupply and flight planning.
## Functions
* Calculate Percent Difference in Consumption Rates
* Determine Resupply Quantities to Sustain Supplies
* Optimize Resupply Quantities
* Predict month in next two years that is most likely to incur a violation of minimum supply threshold.
* Predict which consumable item(s) in the next two years that  are most likely to incur a violation of minimum supply.
* Measure the data and output the historical data in graphical format
### Additional Functions if time permits:
* Predict where supply will be at certain date in the future via predictive modeling series
* Compare our predictive data to the correct historical data
* Prompt when supplies approach minimal threshold +10% safety factor
* Use data to find troublesome time periods where supplies are at risk at dropping below the thresholds


* UML Use Case Diagram
![Untitled Diagram (2)](https://github.com/Jcano-21/The-Revengers-Software-Engineering/assets/131983721/14b03403-c6a4-435e-9f9a-afc5a02ed831)

* Key Use Cases:
* Calculate Percent Difference in Consumption Rates
> Query each rate category in SQL database and calculate the percent difference between assumed and actual consumption rates.
> Package results in dataframe via pandas and make calculations.
* Determine Resupply Quantities to Sustain Supplies
> Query database for data to calculate necessary resupply quantities to sustain supplies.
> Package results in dataframe via pandas.
* Optimize Resupply Quantities
> Query database for inventory mass data and use with calculated resupply quantity data to optimize resupply to minimize launch mass.
> Package results in dataframe via pandas
* Predict month in next two years that is most likely to incur a violation of minimum supply threshold.
> Process calculated data to make prediction.
* Predict which consumable item(s) in the next two years that are most likely to incur a violation of minimum supply.
> Process calculated data to make prediction.

* Key Use Case Sequence Diagram

![SequenceDiagram (1)](https://github.com/Jcano-21/The-Revengers-Software-Engineering/assets/131983721/6b2c8da1-769a-40ce-ae91-6edbad4173e9)



* UI Sketches | https://www.figma.com/file/tUPL6dXplK61b5G2VRuGgL/Software-Engineering-Project?type=design&node-id=0%3A1&mode=design&t=x4uA1OINP21hcGr7-1

![UI Sketch 1](https://github.com/Jcano-21/The-Revengers-Software-Engineering/assets/131983721/45dbb30f-91a3-4887-b31a-2a6119977e83)
![UI Sketch 2](https://github.com/Jcano-21/The-Revengers-Software-Engineering/assets/131983721/5e7e36da-9708-4bc5-ab7f-e9bdc9819907)

**Architecture and Technology Stack:**
 1.	Frontend:

* JavaScript Frameworks or Libraries:
> For creating a dynamic and interactive user interface.
* HTML/CSS:
> For structuring the frontend and styling the user interface.
* Fetch API:
> For making asynchronous requests to the backend to fetch data.

2.	Backend:

* Django Framework:
> For communications with frontend.
* Python:
> The primary programming language for the backend, including interfacing with TensorFlow for neural network operations.
* TensorFlow:
> For building and training neural networks.
* NumPy, Pandas:
> Libraries for numerical computing and data manipulation in Python, often used in data preprocessing for machine learning.
* MySQL Connector and SQLAlechemy
> For querying database.

3.	Database:
* MySQL
> For storing and accessing data.

4.	Version Control and Collaboration:

* Github
> To track changes and collaborate with team.

5.	Development Environment:
* Microsoft Windows
> Operating System used in development.

* Microsoft Visual Studio 2020
> IDE used for code development.


![ArchitecureDiagram](https://github.com/Jcano-21/The-Revengers-Software-Engineering/assets/131983721/33624f3c-7353-4a39-9175-4daa4ee9c00a)



**Timeline**:
https://github.com/users/Jcano-21/projects/4
![](https://github.com/Jcano-21/The-Revengers-Software-Engineering/assets/143526741/6bb07d3b-d893-4ef4-b6ca-040913208e53)
