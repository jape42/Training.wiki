These examples use google sheets.  Excel or libreoffice will have similar functionality but might have a slightly different syntax.

# Nomenclature
- each square in a spreadsheet is a cell
- excel refers to the whole document as a "workbook" and each tab in the workbook as a sheet

# Importing/Exporting data
- spreadsheets are useful ways for entering data into databases
- there are also useful for generating reports an doing data analysis
- to import data into a spreadsheet often CSV (Comma separated values) are used
  - sometimes delimiters other than commas are used: Tabs, other characters 
- modern spreadsheets can also load data directly from databases or URLs

# Referring to Cells and Ranges
## In the same sheet
- cells have "addresses" which are their row and column ie A1 is the top left cell
- the = operator tells the spreadsheet you want it to perform a calculation
- =A1 means pull the value from A1 into my cell
- =MAX(A:A) means run the built in MAX function on all of column A and put the result in this cell 
- =MAX(A5:A10) means run the MAX function on the cells between A5 and A10
## In another sheet/tab
- to refer to a cell in another sheet you need to specify the sheet name in the address.  If you have a sheet called Data them the first cell in that sheet is Data!A1

# Built in functions
- part of the power of spreadsheets comes from the built in functions.  It is easy to find the min, max, average, etc of a column of numbers using these functions
  - https://support.google.com/docs/table/25273?hl=en

# Calculator operations
- spreadsheets have the same calculator operator functions:
  - \/ is divide
  - \* is multiply
  - \+ plus
  - \- minus

# Graphing
  - creating bar charts or scatter plots is easy with spreadsheets, though getting them into preferred format may be trickier

# Sorting and Filtering
- spreadsheets have advanced sorting and filtering capabilities
  - they can act as primitive GUI apps when looking at data
- click on the header of the column or row to select the entire row or column

# Homework
0. create a new spreadsheet in google sheets
   - https://docs.google.com/spreadsheets/?usp=mkt_sheets
1. Note how spreadsheets recalculate
    - enter a number in call A1
    - in A2 cell enter "=A1" (without the quotes)
    - in another cell enter "=A1+1"
    - in another cell enter "=A2+7"
    - cells should reflect the A1 value in their computed value
    - update the number in A1
      - all cells should recompute
2. Rename a Tab/sheet in the spreadsheet to be "Data"
3. Save this CSV file to your local PC.  It is the covid data for Ottawa:
   - https://www.arcgis.com/sharing/rest/content/items/6bfe7832017546e5b30c5cc6a201091b/data
4. Open this file in notepad++ or other text editor to examine it
5. Import the file into your google sheets
   - click in cell A1
   - use File -> Import
6. Make sure the sheet knows that column A is a Date; by default it will treat it like a number or text
   - select the whole A column by clicking on the header of the A column
   - Use the menu Format -> Number -> Date to tell the sheet to treat this column as a date
   - The default american date format is stupid.  Use the Format -> Number -> more formats to format the data as YYYY-MM-DD 
7. Add a new sheet/tab to this spreadsheet; name it "Summary"
   - add some right justified text to cell A1: "last update:"
   - in cell B1 use the built in MAX function to determine the date of the last data item
     - don't forget to specify the sheet name in the address
   - add more info (with labels) to the summary sheet:
     - use the whole column syntax (ie Data!A:A) and the MAX function to find the overall MAX of the 7 day average column
     - use min function to show the start date of the data
     - average of all the daily cases by episode date
     - use the row range syntax (ie Data!G5:G10) with the correct row numbers to find the average number for the Daily Cases by Reported Date for May 2021
     - find the max 
     - use the / operator to add a cell that contains the ratio of the minimum number of cases to the maximum number of cases (from the 7 day average column) for May
8. create a new sheet.  Use the builtin IMPORTDATA() function to pull the data into this sheet
   - find the IMPORTDATA() function in the google web page listing the built in functions; read about it
   - use the url in #3
   - the URL may need to be in quotes or double quotes
   - Using IMPORTDATA means that the data will auto update every day/hour
9. create a new sheet.  Add a graph.
   - Insert -> chart or double click on existing chart to edit it
   - X-axis should be the date column
   - Series is the Y axis - use 7 day average column for this
   - Add a title, label for x axis, and label for y axis to the graph.  Double click on the graph to bring up edit menu of needed.
10. Create a simple filter
    - We will use this data: 
      - https://docs.google.com/spreadsheets/d/1B27_j9NDPU3cNlj2HKcrfpJKHkOf-Oi1DbuuQva2gT4/edit#gid=0
    - use File -> Make a copy to get a copy of the spreadsheet you can modify
    - select the header row by clicking on the row header
    - use Data -> Create a Filter 
    - now there are little icons in the right side of each header
    - Change the filter to only show M2 drives made by Samsung
      - click the icon to filter the data - ie clear all; select a value; OK
    - use Data -> turn off filter to remove the filter

11. Update the Lesson 2 issue on the training project page
    - add a comment/note to the issue when you want to schedule the next session
    - drag the note to the done column


