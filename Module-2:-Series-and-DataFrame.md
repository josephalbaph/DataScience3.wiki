# Series
## Learning Objectives
- What is Series?
- Create a Series
## Pandas Objects

Before we dive into series, let’s do a quick recap of pandas ‘objects’. At the core of the pandas library there are two fundamental data structures/objects:

- Series
- Data Frames

## What is Series?
- A one dimensional labeled array
- Can hold data of any type
- Are like a column in a table
## What can a Series have?
- A Series can have all the elements as numbers in it

![pasted image 0](https://user-images.githubusercontent.com/65155038/156902683-7b4d22a1-8062-4988-8e41-316bd500064d.png)

- A Series can have all the elements as strings in it

![pasted image 0](https://user-images.githubusercontent.com/65155038/156902692-c1487abd-f6c4-4bb2-a754-af4d45998b76.png)
​
- A Series can have its elements as both numbers and strings. 
- But the data type of the Series is always ‘object’ in this case

![pasted image 0](https://user-images.githubusercontent.com/65155038/156902713-9d9284ea-eb74-4cd9-9522-ea77730f02a8.png)
​
- Series is like a list in Python which can take any type of value like integer, strings, float (or decimal value), etc
- All the items in series are labeled with indexes

![pasted image 0](https://user-images.githubusercontent.com/65155038/156902725-be8ffd21-6cc7-45be-a35c-55c5a330dd6e.png)

By default indexing starts from 0 in Series. 

## Human vs Python Index
- Indexes that we (Human) understand

![image 41](https://user-images.githubusercontent.com/65155038/156902739-d1b0e9f3-e404-4b7c-984f-b6fb7fda17e4.png)

- Indexes that Python Understand

![image 40](https://user-images.githubusercontent.com/65155038/156902755-56726a3d-a4be-4f84-b908-8d3073b9a93f.png)

Well, it all starts with ‘0’. That’s the only difference.

## Create a Series
- Remember to import library before using it!

```
import pandas as pd
```

- You can create your own Series using list

![pasted image 0](https://user-images.githubusercontent.com/65155038/156902772-2936a1df-8543-43d8-96a7-853f7b1f574a.png)

- You can create your own Series using a dictionary

![pasted image 0](https://user-images.githubusercontent.com/65155038/156902783-1d3881b6-e61b-4c82-ade3-358199f62bde.png)

# DataFrame
## Learning Objectives
- What is DataFrame?
- Create a DataFrame
## What is a DataFrame?
- Two dimensional table
- Made up of a collection of Series
- Structured with labeled axes (rows and columns)

A data frame looks like a table as shown in the image here:

![pasted image 0](https://user-images.githubusercontent.com/65155038/156902833-9a8a1fc4-8a98-4438-9390-91856df7ea65.png)

## Create a DataFrame
- You can create a DataFrame using a Python list or a NumPy array

![pasted image 0](https://user-images.githubusercontent.com/65155038/156902852-de7e7130-3af8-4a73-886a-1ef1faef341a.png)

- Exercise: Try creating a dataframe using a NumPy array 
- Don’t like python default index starting from ‘0’? Well, you can give your own column and row indexes

![pasted image 0](https://user-images.githubusercontent.com/65155038/156902877-450c94ce-5001-4a50-942e-32cd2acd8fa5.png)

- You can create a dataframe using dictionary

![pasted image 0](https://user-images.githubusercontent.com/65155038/156902905-6351df86-f705-4e56-8004-6338e459e5bd.png)

## A Column is a Series
- A DataFrame is a collection of series.
- A series is a column in a table or a dataframe.

![pasted image 0](https://user-images.githubusercontent.com/65155038/156902927-2458da7f-b6a3-4aad-85da-746777136db7.png)

There are 3 series in the given dataframe - ‘Regd. No’, ‘Names’ and ‘Marks%’