# Summary Functions
## Learned Till Now
So far you have learned reading a data file, some methods to check the overview about data and selecting data from a dataframe. 

Those are not well enough information that we got about the data. A data scientist always want to understand the behaviour of data. For numerical columns we may want to know the mean value or median values of the data, the minimum value in the column and the maximum value in the column, etc. For categorical column we are interested to know things like the number of different categories in a column, the count of each category in a column, the maximum occurring category in a column, etc. Here we will look some of the techniques that will help you know the above information about your data.

## What is Summary?
- Summary is a term used for short version for a longer work
- Summary is a brief statement of the main points of something
- Confusing? Let’s understand through an example.
## Summary Functions
- Pandas has many simple "summary functions" (well, this is not an official name) that helps you to restructure your data in a very useful way and displays the useful information about the data
- Do you recall the __info()__ method that we had used in the earlier module? This method has given us 6 to 7 main points about the data like number of observations and their range indices, name of columns with their data types and number of non - null entries in the particular column, etc.
- So __info()__ is also a summary function/method
- Here we will see another summary function - __describe()__
- Import Pandas Library and load the dataset ‘exam_scores.csv’

![image](https://user-images.githubusercontent.com/65155038/156904464-5b62b9df-e946-4b2d-8b1b-896dce83de93.png)

## describe( )
- describe() method by default returns the summary about the numerical columns only. 

![image](https://user-images.githubusercontent.com/65155038/156904499-d261e90d-76c3-4087-9744-89eb6e5e98b4.png)

- Don’t worry if you don’t know what does these terms in red box mean? You will know the meaning of these terms in further content.
- If we want to get summary about categorical column separately then we can use one parameter __'include'__ . 

![image](https://user-images.githubusercontent.com/65155038/156904540-7d27f958-72da-47c2-b7e5-96dd4a516277.png)

Don’t worry if you don’t know what does these terms in red box mean? You will know the meaning of these terms in further slides

- The returned summary is all about the categorical columns.
- Also, we can get the summary about numerical and categorical column together using the same parameter __'include'__ .

![image](https://user-images.githubusercontent.com/65155038/156904571-ec73debe-5e91-4f1f-af4e-c52a8a75e705.png)

Don’t worry if you don’t know what does these terms in red box mean? You will know the meaning of these terms in further slides

- We can see the above table includes the summary about both numerical and categorical column. A categorical column cannot have minimum or maximum values or mean and median. So the entries in these field for categorical column is 'NaN'.
- We had seen in previous module that this dataset has 5 categorical variables (gender, race/ethnicity, parental level of education, lunch and test preparation course) and 3 numerical ( i.e. integer) columns (math score, reading score and writing score).

![image](https://user-images.githubusercontent.com/65155038/156904579-381cad50-1874-45f1-b978-08813aaabef6.png)

- Let's see what information about the data is returned in the above table:
   - __count__ - the count of non - null entries in the particular column. For example, gender column has 1000 non - null entries.
   - __unique__ - the count of unique values in a column. Only for categorical column. For example, gender column has 2 unique values - male and female.
   - __top__ - this is also for only categorical column. This tells which category is occurring maximum number of times. For example in gender column 'female' is occurring maximum number of times.
   - __freq__ - this is again for categorical column only. This tells you the number of occurence of the category that is occurring maximum number of times in the column. For example, 'female' in gender column is occurring 502 times.
   - __mean__ - the mean value of the numerical column. For example, the mean math score is 67.128
   - __std__ - This is standard deviation of the numerical column. This tells you about the variation of data. Don't worry if you don't know about it.
   - __min__ - the minimum value in the numerical column. For example, the minimum math score is 15.0
   - __25%__ - the 25th percentile (or 1st quartile) value in the numerical column. For example, the 25th percentile value for math score is 58.0
   - __50%__ - the 50th percentile (or 2nd quartile or the median) value in the numerical column. For example, the median math score is 67.0
   - __75%__ - the 75th percentile (or 3rd quartile) value in the numerical column. For example, the 75th percentile value for math score is 78.0
   - __max__ - the maximum value in the numerical column. For example, the maximum math score is 100.0
   - __NaN values__ means for a particular column a particular summary value is not available. For example, for column gender ( a categorical column), do not have mean value or median value as these are the properties of numerical columns only.
​
- __We can also use describe() method on a particular column/series.__

![image](https://user-images.githubusercontent.com/65155038/156904648-71a587ea-0492-468b-b631-a4cb5304357d.png)

- If the column name doesn't contain any space in it, you can use attribute style of selecting a column. For example we used attribute style of selection for 'gender' but not for 'math score' as it contains space.
- If you use attribute style of selection for ‘math score’, Python will throw an error.

![image](https://user-images.githubusercontent.com/65155038/156904656-a79a2c76-7cec-437f-a753-5d6195e606c0.png)

# Aggregation Functions
​
- Well, we saw the use of __describe()__ method on a dataframe or a series which returned some information (i.e. the summary) about the data. 
- We can also use the individual methods like __mean(), median(), unique()__ to get those information on a dataframe or a series.
- Examples are shown below:

![image](https://user-images.githubusercontent.com/65155038/156904712-856032ed-ccd1-4bb2-8819-c12883d140e0.png)

- To see all the unique values and the number of times they are occuring in the dataset, we have a method called value_counts().

![image](https://user-images.githubusercontent.com/65155038/156904723-85a570ed-60e3-4b6f-a788-1ec98624593b.png)

- 'female' is occurring 502 times in gender column which we saw in the table returned using describe() method.
