## Real-World Use Case

One of the very first thing you should learn is selecting the relevant data quickly and effectively from a dataframe. This is a very basic step that is needed in almost any data operation that you will run.

For example:

Say, you are a data scientist at Amazon. During the time of New Year, your supervisor asked you to give a discount of 50% for all the electronic items available at Amazon. 

You will never want to go to each electronic item and assign a discount of 50% to each of them. This would be a lot of time consuming task. Instead you would want to select all the items that falls under the category ‘electronics’ and then give all the item a discount of 50% at one go. So easy, right? This is where you will need indexing, selecting and assigning data in a dataframe.

# Indexing
## What is Indexing in Pandas?
- Indexing in Pandas means selecting particular rows and columns from a DataFrame
- Indexing in Pandas is same as we did for a Python List and a NumPy array
- Pandas has two known operators used for indexing.
- There are two different methods of indexing in Pandas:
   - __loc - label based selection__
   - __iloc - index based selection__

## Index Based Selection
- Index - based selection is to select data based on its numerical position in dataframe.
- __iloc__ is used for selecting data based on numerical position
- The syntax for using __iloc__ operator is df.iloc[ ], where df is a dataframe name. You can pass the numerical positions of rows and columns to select in the square bracket.
- Do you remember the indexing in a NumPy array? If not, don’t worry, you will soon see its implementation on a dataset.
- Import Pandas Library and load ‘exam_scores.csv’ file

![pasted image 0](https://user-images.githubusercontent.com/65155038/156903869-b57c5445-a92e-41d2-986c-c2b8208f6431.png)

- __Selecting data based on its numerical position. Used operator - iloc__

![iloc](https://user-images.githubusercontent.com/65155038/156903907-1452126d-7ab0-443e-9b74-3f0707dec5f7.png)

- __Selecting data based on its numerical position. Used operator - iloc__

![image](https://user-images.githubusercontent.com/65155038/156903925-d33a74e7-4dd1-49ec-a506-79fc50a59295.png)

- __Selecting data based on its numerical position. Used operator - iloc__
- You can also pass __list of indexes__

![image](https://user-images.githubusercontent.com/65155038/156903945-4f1143fb-d375-4f8a-a4d2-5fa1c9740676.png)

- Selecting data based on its numerical position. Used operator - __iloc__
- You can also pass __negative indexes__

![image](https://user-images.githubusercontent.com/65155038/156903977-5ece5eec-5f93-4d3d-91e2-a8321075a58a.png)

## Label Based Selection
- Label based selection selects data based on the column or row names/index. This becomes important while selecting data from a dataframe
- Label based selection is done with loc
- Do you remember the python default indexing of the dataframe and the indexes/names that you changed in the previous topics?
- loc and iloc are conceptually similar. The difference is that iloc considers the default indexing while loc ignores the default indexing
- __loc__ is used for selecting data based on the data index value/name, not the numerical positions.
- The syntax for loc is similar to iloc: df.loc[ ], df is a dataframe.
- We will learn about its implementation on a dataset soon.
- Selecting data from a dataframe using column and row names/index. Used operator - loc

![image](https://user-images.githubusercontent.com/65155038/156904016-ad288273-8f30-4d28-9755-2e8f7c3d3b73.png)

# Selecting
## Attribute(Dot) Based Selection
- We used shape attribute to know the shape of the dataframe. Do you recall this? If you don’t remember, follow the code below.

![image](https://user-images.githubusercontent.com/65155038/156904245-7fcb2870-180c-439b-be8c-6eb44de6a6f1.png)

- Similar to that, you can use a particular column name as an attribute to select a column.

## Dictionary(Bracket) Based Selection
- Do you recall getting a value from a dictionary using key? If you don’t remember, follow the code below.

![image](https://user-images.githubusercontent.com/65155038/156904278-81c7f657-8de2-4966-aa97-ec1b7aa8311c.png)

- Similarly you can use a column name to select a column from a dataframe. df[column_name]
## Selecting Multiple Columns
- While selecting multiple columns we use double square brackets [[]].

![image](https://user-images.githubusercontent.com/65155038/156904301-fc090718-c2ea-4433-a977-f07038c30bcb.png)

## Conditional Selection
- Suppose you are interested to get data of ‘Jose’ from the given dataframe. 

![image](https://user-images.githubusercontent.com/65155038/156904309-73fa0939-833f-45ce-8dac-4358015a5cc1.png)

- We can make a condition using any conditional operators discussed in ‘Introduction to Python’ course. Let’s say we want the record where ‘Name’ is ‘Jose’. We can make condition here using == conditional operator

- This will return a series of True/False values

![image](https://user-images.githubusercontent.com/65155038/156904324-fb1f27d5-70ec-4520-9a27-0d4a20cfeeeb.png)

- Get all the columns of the row that satisfies the condition. Here the condition is to get the rows where Name is ‘Jose’

![image](https://user-images.githubusercontent.com/65155038/156904328-c9dc4379-c67e-4577-9b22-13e3b3a2126c.png)

# Assigning
- Assigning a data to a DataFrame is very easy. You can do this using one line of code as shown below.
- Say you want all the entries in Names column to be ‘DPhi’

![image](https://user-images.githubusercontent.com/65155038/156904357-0e9fca83-3434-4845-b48e-3635901e4fcc.png)

- __Assigned ‘DPhi’ to all the Names__

![image](https://user-images.githubusercontent.com/65155038/156904361-5aa7d4db-6a25-4994-a8dd-ea7649ad6e6d.png)
