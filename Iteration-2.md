Attendance on 10/5/2023
-Roberto Lopez
-Mark Cox
-Htoo Myat Maung

* Predictive ISS Inventory Application

> ![image](https://github.com/Jcano-21/The-Revengers-Software-Engineering/assets/144146814/e74db3e1-7f90-4361-8f4c-c093aaef8fd0)
* Predictive International Space Station Inventory Application utilizes predictive models. The program will transfer data from Excel data sheets from CSV format and enter the information to be processed. The information will be used to generate graphs to compare historical and predictive data.
## Functions
* Calculate Percent Difference in Consumption Rates
* Determine Resupply Quantities to Sustain Supplies
* Optimize Resupply Quantities
* Predict month in next two years that is most likely to incur a violation of minimum supply threshold.
* Predict which consumable item(s) in the next two years that  are most likely to incur a violation of minimum supply.
* Measure the data and output the historical data in graphical format
### Additional Functions if time permits:
* Predict where supply will be at certain date in the future via predictive modeling series
* * Compare our predictive data to the correct historical data
* * Prompt when supplies approach minimal threshold +10% safety factor
* * Use data to find troublesome time periods where supplies are at risk at dropping below the thresholds
* * Determine which month and supplies will provide challenges and incur violations using predictive modeling


* UML Use Case Diagram
![UseCaseDiagram (1)](https://github.com/Jcano-21/The-Revengers-Software-Engineering/assets/131983721/a7d49789-46fe-4f23-9d08-f5da858ce1c4)


* UI Sketches | https://www.figma.com/file/tUPL6dXplK61b5G2VRuGgL/Software-Engineering-Project?type=design&node-id=0%3A1&mode=design&t=x4uA1OINP21hcGr7-1

![UI Sketch 1](https://github.com/Jcano-21/The-Revengers-Software-Engineering/assets/131983721/45dbb30f-91a3-4887-b31a-2a6119977e83)
![UI Sketch 2](https://github.com/Jcano-21/The-Revengers-Software-Engineering/assets/131983721/5e7e36da-9708-4bc5-ab7f-e9bdc9819907)

* Architecture:
> Django framework, Numpy, Pandas, MatPlotlib, ReactPy,Tensorflow, and keras