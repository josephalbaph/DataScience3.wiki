# What is a Missing Value?
- If in any row or column in a dataframe, the value is not available, it is said as the missing value.

- So defining missing data: __Missing data (or missing values) is defined as the data value that are not stored in a column or row.__

- Consider this small dataset which has some missing values in it (shown in the red box).

![image](https://user-images.githubusercontent.com/65155038/156905191-4b15fe54-f520-4dcf-b802-493c9277ed18.png)

- Well this is a small dataset so we can easily observe the missing values here. But real data are very large in size and you cannot easily see the missing values in the dataframe.
 
- Pandas provides __isnull(), isna()__ functions to detect missing values. Both of them do the same thing.

- __df.isna() or df.isnull()__ returns the dataframe with boolean values indicating missing values.

![image](https://user-images.githubusercontent.com/65155038/156905244-7a07735f-c900-4adc-b765-d4adc282c83d.png)

- We can get column wise count of all the missing values using the aggregation function sum()
​
![image](https://user-images.githubusercontent.com/65155038/156905255-0230fbf3-dbc3-4682-b54b-c1ec91a8dfc9.png)

- Both the columns 'Names' and 'Marks%' have one missing values in each. 'Regd. No' has no missing values so the value is 0.

- Pandas also provides fillna() method to fill the missing values. fillna() provides many different strategy to fill the missing values.

- Let's say we want to fill the missing values in 'Names' column with 'unknown'.

![image](https://user-images.githubusercontent.com/65155038/156905279-cef32bbc-917d-4486-899e-4ffe919d25e1.png)

- But the changes are not made inplace.

- The dataframe still contains missing values in the 'Names' column.

![image](https://user-images.githubusercontent.com/65155038/156905295-6b693e90-d661-4175-98a1-f13842bda585.png)

- We can pass 'inplace' parameter as True in fillna() method. It will make the changes in the original dataframe.

![image](https://user-images.githubusercontent.com/65155038/156905304-62b26d49-769c-4c1e-b032-08fe11cc9978.png)

- There is still a missing value in 'Marks%' column. Let's say we want to fill the missing value in this column with the mean of the marks scored by other people.

![image](https://user-images.githubusercontent.com/65155038/156905320-ad4e766f-2859-4eba-bfb9-b53d36164593.png)

- Now, our dataframe has no missing values.
