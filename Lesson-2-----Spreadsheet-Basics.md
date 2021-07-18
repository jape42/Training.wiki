These examples use google sheets.  Excel or libreoffice will have similar functionality but might have a slightly different syntax.

# Nomenclature
- each square in a spreadsheet is a cell
- excel refers to the whole document as a "workbook" and each tab in the workbook as a sheet

# Importing/Exporting data

# Referring to Cells and Ranges
## In the same sheet

## In another sheet/tab


# Built in functions

# Graphing

# Sorting and Filtering


# Homework
1. create a new spreadsheet in google sheets
2. Rename a Tab/sheet in the spreadsheet to be "Data"
3. Save this CSV file to your local PC.  It is the covid data for Ottawa
   - https://www.arcgis.com/sharing/rest/content/items/6bfe7832017546e5b30c5cc6a201091b/data
4. Open this file in notepad++ or other text editor to examine it
5. Import the file into your google sheets
   - click in cell A1
   - use File -> Import
6. Make sure the sheet knows that column A is a Date; be default it will treat it like a number or text
   - select the whole A column by clicking on the header of the A column
   - Use the menu Format -> Number -> Date to tell the sheet to treat this column as a date
   - The default american date format is stupid.  Use the Format -> Number -> more formats to format the data as YYYY-MM-DD 
7. Add a new sheet/tab to this spreadsheet; name it "Summary"
   - add some right justified text to cell A1: "last update:"
   - in cell A2 use the built in MAX function to determine the date of the last data item
   - add more info to the summary sheet:
     - use the whole column syntax (ie A:A) to find the MAX of the 7 day average column
     - use min function to show the start data of the data
     - average of the daily cases by episode date
     - use the row range syntax (ie G5:G10) with the appropriate row numbers to find the average number for the Daily Cases by Reported Date for May 2021


