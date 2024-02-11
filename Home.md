![Supported Python Versions](https://img.shields.io/badge/Supported_Python_Version-3.10-brightgreen)

# Spit Lab Data Management
SPIT Lab Data Management (SLDM) is a python tool for organizing PCR machine files.

## Compatibility

SLDM only works on Windows. SLDM requires Quant Studio 1.5.2 in order to convert .eds files. SLDM requires python 3.10 or later.

## Usage

Make sure that Quant Studio 1.5.2 is already installed on your machine.

Download spitlabtool.exe and open the command line (Win + R, "cmd"). Navigate to the folder containing spitlabtool.exe using cd command.
```
cd C:\Users\USERNAME\Desktop
```
Then you can run the tool by typing,
```
.\spitlabtool.exe --help
```

## The --Help Command

If you are at any point confused with the following commands if you follow the command with --help (ex. `.\spitlabtool.exe init --help`) you will get options for how the command should be used.

## Initial Build of the Database

Create the Inital Database ent the command:
```
.\spitlabtool.exe init
```

You will then be asked to enter your desired file Destination if you want to use the base one (The one seen in between the square brackets simply enter nothing and press enter).
After entering the file you should recieve a confermation that that database is at your given location.

## Importing Data

Importing data is done with the import-data command executed as seen bellow:
```
.\spitlabtool.exe import-data "Input Folder File Path" "Output Folder File Path"
```

Input is the location of the eds files that are intended to be imported.
Output is the location that the converted xls files will end up.
These can be the same location if desired. 

## Querying Data

Querying is done with query-data as seen bellow:
```
.\spitlabtool query-data "An SQL Querry"
```

**NOTE: Any queries that do not return an output such as when modifying data will throw an error but the command will still be executed.**

Pulling Data:

The result of the querry will be put into a file in the same folder as this file and will be named data.csv. This can be opened and viewed in a variety of ways including Excel.

If you are unformiliar with SQL that we recomend using the the following prompt with square bracket areas replaced in ChatGPT to create the SQL querry:
```
Write a single line SQL query that selects [Column Name(s)/All Columns] from [Table Name] where [Specifications]. Handle Columns with spaces in the name
```

Example:
Write a single line SQL query that selects Batch Number, and Well from Results where (CT>20 and CT does not equal Undetermined) or Result=NEGATIVE.  Handle Columns with spaces in the name
Returns:
```
SELECT [Batch Number], Well FROM Results WHERE (CT > 20 AND CT != 'Undetermined') OR Result = 'NEGATIVE';
```
Query Use:
```
.\spitlabtool.exe query-data "SELECT [Batch Number], Well FROM Results WHERE ([CT] > 20 AND [CT] != 'Undetermined') OR Result = 'NEGATIVE'"
```

Adding another collumn:

```
ALTER TABLE [Table Name] ADD [Column Name] Text
```
Example:
```
.\spitlabtool.exe query-data "ALTER TABLE Result ADD [Extra Result] Text"
```

For additional help visit https://www.w3schools.com/sql/

## List Columns

Used to list all collumns that make up the given table used as seen bellow:
`.\spitlabtool.exe list-columns --database-table "Table Name"`

Example:
```
.\spitlabtool.exe list-columns --database-table "Raw Data"
```

## List Tables
Used to list all tables that make up database used as seen bellow:
```
.\spitlabtool.exe list-tables
```

Takes no arguments

## Client

Gabriela Iglesias-Mendoza, Quality Manager, University of Denver- Molecular Diagnostics Laboratory, Gabriela.Iglesias-Mendoza@du.edu

Vicente Contreras, Molecular Diagnostics Technical Leader, Department of Biological Sciences, University of Denver, vicente.contreras@du.edu

## Description

From November 2020 to March 2023, the Molecular Diagnostics Laboratory (MDL) performed over 550,000 COVID-19 tests for the university’s student, faculty, and staff population to monitor positive rates and mitigate virus spread. Data gathered by the laboratory include quantitation curves, cycle thresholds (CT), patient viral load, and variant strain. The MDL requires a data management software solution to organize these results for future evaluation. With this information, students will also be able to create graphical representations of epidemiological data across the testing timeline. This project presents the exciting opportunity to work with data sourcing and analysis within the public health and medical realm. Student will also engage in proposing future uses of this software as the MDL expands its testing menu.