### Prerequisites to Creating a Workflow
1. Required to set up a Source that includes a wild card, “*” (Asterisk) in the name
2. Required to have a Provider setup for ETL triggers
3. Required to have Pipelines / ETLs already created

### Creating a new Workflow
1. To create a new Workflow, select the Workflows tab in the blue navigation bar on the left side of the screen and then click on the plus sign “+” in the upper right corner, shown below.
![image](https://user-images.githubusercontent.com/45692484/113176005-0aa01380-921a-11eb-85a4-061737e29fe0.png)

2. Type in what you want the Workflow to be named and then select a Provider Instance from the dropdown.
![image](https://user-images.githubusercontent.com/45692484/113176059-18559900-921a-11eb-9935-11e277c75cfc.png)

3. The time selection at the top of the below screenshot is the time that you would like notifications to be sent to designated persons if the ETLs Workflows aren’t triggered by this time. Select one source and one ETL from the two drop-downs, and edit the Min DQ Score if desired.          
![image](https://user-images.githubusercontent.com/45692484/113176120-24d9f180-921a-11eb-939b-a34edf5e4de2.png)

4. To add parent or child dependencies, or to create an ETL trigger dependent on multiple Sources, click the various plus signs “+” circled in the first screenshot below. To create multiple Data Sources, each with their own ETLs, a child dependency must first be created (see #1 in the second screenshot). Only then can a second Data Source with its own ETL trigger can be created (see #2 in the second screenshot).
![image](https://user-images.githubusercontent.com/45692484/113176176-328f7700-921a-11eb-8605-67660cdef4ce.png)
![image](https://user-images.githubusercontent.com/45692484/113176829-e5f86b80-921a-11eb-9886-856e5eb2259b.png)

5. Click Save.