# Reading & Write Files
## Learning Objectives
- Reading a data file
- Writing a data file
## Reading Data Files
- It is always good to be able to create a dataframe by hand. But, generally, we don’t create our own data by hand. We work on the data that already exists.
- Data exists in number of formats. The most basic of these is the __csv__ file. __csv__ stands for __comma-separated-value__
## What is a CSV file?

![pasted image 0](https://user-images.githubusercontent.com/65155038/156903092-396f25ad-f7a0-4dd5-b470-fedf9daae3cf.png)

- CSV files are normally created by programs that handle large amounts of data. They are a convenient way to export data from spreadsheets and databases as well as import or use it in other programs. 
- CSV (Comma Separated Values) is a simple file format used to store tabular data, such as a spreadsheet or database. 
- A CSV file stores tabular data (numbers and text) in plain text. 
- Each line of the file is a data record. 
- Each record consists of one or more fields, separated by commas. 
- The use of the comma as a field separator is the source of the name for this file format.
## How does CSV look like?

![pasted image 0](https://user-images.githubusercontent.com/65155038/156903112-ccec2e3d-9572-468f-87c3-bee312268d95.png)

## Working with CSV files in Python
- For working CSV files in python, there is an inbuilt function named read_csv.
- However, a common method for working with CSV files is using Pandas. It makes importing and analyzing data much easier.
- One crucial feature of Pandas is its ability to write and read Excel, CSV, and many other types of files. 
## Pandas read_csv
- Functions like the Pandas read_csv() method enable you to work with files effectively. 
- The read_csv() function reads the CSV file into a DataFrame object.
- A CSV file is similar to a two-dimensional table and the DataFrame object represents two dimensional tabular view.
- The most basic way to read a csv file in Pandas: 

![Screenshot from 2020-05-28 16-57-09](https://user-images.githubusercontent.com/65155038/156903139-923d0c85-7f64-4c6d-85ca-d0ce3e25f36b.png)

- Now, let's understand how to provide filename

![pasted image 0](https://user-images.githubusercontent.com/65155038/156903150-502cbd1f-0e59-412c-bc36-7d6a0a5d8ced.png)

- There are many other things one can do through this function only to change the returned object completely. 
- For instance, one can read a csv file not only locally, but from a URL through read_csv or one can choose what columns needed to export so that we don’t have to edit the array later.
- These modifications can be done by the various arguments it takes.
- We don’t need to memorise all the arguments though, let’s have a look at few important ones in the next two slides.
## Pandas to_csv with example
- The easiest way to write DataFrames to CSV files is using the Pandas to_csv function.
- __Syntax:__

![Screenshot from 2020-05-28 17-00-09](https://user-images.githubusercontent.com/65155038/156903180-b9481dae-064f-47e4-8208-2b26fa5c2960.png)

Where df is the name of your DataFrame

- If you want to export without the index, simply add index=False

![Screenshot from 2020-05-28 17-01-14](https://user-images.githubusercontent.com/65155038/156903205-3b4703d1-aa33-497b-90d8-3f11d99c1929.png)

Example:

![pasted image 0](https://user-images.githubusercontent.com/65155038/156903246-5b19abb1-271d-46a5-8021-7b26d667a54b.png)

# Basic Methods/Attributes of Dataframe
## Dataset: Exam Scores

This dataset contains marks secured by different students in an examination and their background information.
The dataset can be found here:

[https://github.com/josephalbaph/DataScience3/blob/main/Datasets/exam_scores.csv](https://github.com/josephalbaph/DataScience3/blob/main/Datasets/exam_scores.csv)
​​
## Read The dataset
- So far you have learned how to read a csv file using read_csv() function. Let’s see the practical implementation 
- read_csv() function is of pandas library. So the first task is always to import/load the library we will use.

![pasted image 0](https://user-images.githubusercontent.com/65155038/156903464-623c9947-e185-4d04-a3c4-5f9e2ba5b5ba.png)

- To read a csv file, use read_csv() function of pandas library.

![pasted image 0](https://user-images.githubusercontent.com/65155038/156903477-f657b4be-65cd-44f7-88e3-7a047205f6f1.png)

- The csv file ‘exam_scores’ is located in the current working direcroy 
## Methods/Attributes of Dataframe
### shape attribute
- shape: It will help you to know what is the shape of your Dataframe i.e. (number of rows, number of columns) 
- After we have loaded the data we can check the shape of the Dataframe using shape attribute.

![pasted image 0](https://user-images.githubusercontent.com/65155038/156903497-c0be0d1e-bd0d-401c-b745-1ee58908a141.png)

- So our DataFrame has 1000 rows and 8 columns. From here we can also say that our DataFrame has 8000 entries.
### head( ) method
- __head( )__: It will help you to see the first five observations of your dataframe. You can get some idea about the content of your dataframe.
- To get some idea about the content in the dataframe we can use head() or tail() method. Any one of the two can give us some idea about the content in the dataframe

![pasted image 0](https://user-images.githubusercontent.com/65155038/156903682-696bce23-607b-445e-ba83-fcb70c227cde.png)

- We can see the first five observation of the dataset in the above table. 
### tail( ) method
- __tail( )__: This method is similar to head() method but instead of first five it will give you the last five observation from your dataset.

![pasted image 0](https://user-images.githubusercontent.com/65155038/156903707-a457b98c-39d8-4ed2-a75c-1596d00a6cd2.png)

- __We can see the last five observation of the dataset in the above table.__
### head( ) and tail( )

We can also add the number of rows to be displayed in both head( ) and tail( ). See the example below:

![pasted image 0](https://user-images.githubusercontent.com/65155038/156903722-e7179300-f96d-4438-8718-5d3f22c21e9b.png)

*** dtypes
- __dtypes__ attribute: It will help you know about the data types of each column.
- To know the data types associated with each column, we can use dtypes attribute.

![pasted image 0](https://user-images.githubusercontent.com/65155038/156903742-ff3d0ced-73f6-41e6-af23-67f610a6b28c.png)

We can observe here that the columns -

- 'gender', 'race/ethnicity', 'parental level of education', 'lunch' and 'test preparation course' are of data type - object.
- 'math score', 'reading score' and 'writing score' are of data type - int64 (i.e. integer)
### info( )
- __info( )__ method: This method will return you a concise summary about the dataframe.

![pasted image 0](https://user-images.githubusercontent.com/65155038/156903769-fefcb81d-2fff-4a78-846d-7f9fd2b98ac7.png)

What you get using info() method?

![pasted image 0](https://user-images.githubusercontent.com/65155038/156903779-99054263-38bd-4d32-b5bb-11eca865f081.png)

