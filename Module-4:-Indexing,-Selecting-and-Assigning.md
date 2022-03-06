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

