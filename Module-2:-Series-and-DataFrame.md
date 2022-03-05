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

