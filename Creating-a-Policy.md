### Creating a Policy
1. Click on "Policies" on the left-side menu.
1. Click on the “+” icon button on the top left corner or the page.  
![image](https://user-images.githubusercontent.com/46539024/79809391-537af700-833e-11ea-9c06-b83901ac0bf4.png)  
1. Name the Rule (e.g. Zip Code Check, Tax ID Check, etc.)
![image](https://user-images.githubusercontent.com/46539024/79916187-4c172480-83f6-11ea-8e04-a8c104176755.png)
1. Provide a detailed description of the policy.
![image](https://user-images.githubusercontent.com/46539024/79916219-576a5000-83f6-11ea-99ef-849cb3c9e02d.png)
1. Select a rule template from the “Statements” section.   
![image](https://user-images.githubusercontent.com/46539024/79916239-63561200-83f6-11ea-8efa-b1777f371038.png)
1. Populate the required information needed for the policy.
![image](https://user-images.githubusercontent.com/46539024/79916262-6e10a700-83f6-11ea-9a41-3aefb7db7e10.png)
1. You may select additional logical operators from the “+” icon button if needed.
![image](https://user-images.githubusercontent.com/46539024/79916285-7832a580-83f6-11ea-9c49-62dcb3aafbd6.png)
1. Select Permissions. At least one permission group must be given some level of access before you can save the policy.
![image](https://user-images.githubusercontent.com/45692484/111698626-6bd4e980-880d-11eb-9f44-7848671d2f37.png)
1. Click the “Save policy” button.  
![image](https://user-images.githubusercontent.com/46539024/79916309-81237700-83f6-11ea-9450-76d1f60b47d9.png)

**Note:  The naming convention associated with a column title does not have to match any column names in the data source to provide users flexibility on describing data generically.**

**Reconciliation Rules**
The reconciliation feature in the Platform allows you to check whether a values in a field change or do not change from run to run.  To create reconciliation policies, select the "Run over run must change" or "Run over run must not change" in the middle dropdown of a basic policy fragment.


**Cross Table Policies**
Cross table policies allow you to compare data between two or more data sources.  A cross table policy can be configured just like any other regular policy (perhaps you will create a statement of Column A = Column B), or you can use the "Does Exist" or "Does Not Exist" in the middle dropdown of a basic policy fragment.  This will allow you to check a particular value against an entire other data set.

![](https://user-images.githubusercontent.com/63613582/107712370-4e08e780-6c97-11eb-973d-c41d8ec45589.png)