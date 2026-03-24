# Intent

The intent of this is to update or generate any files on the fileshare(s) that need data from our warehouse. 

## Entrypoints

The main entry point for scheduled reporting is /report/scheduled/main.py

This will be setup to run on a scheduled pipeline in Gitlab using the Gitlab Runner we have hosted on our Finance VM. 

## Updating Statistical Database  

The statistical database, an excel sheet called Statistical dBase, is used by the finance team for various reporting efforts. 

The excels files we are attempting to update can be found at:
* Locally - ${workspaceFolder}/data/finance/MONTHLY FINANCIAL REPORTING/PRH Natural Class/<yyyy>/Monthly Financial Reporting*- Full Year.xlsx
* Finance VM - /home/prefect/MonthlyFinancialReporting/PRH Natural Class/<yyyy>/Monthly Financial Reporting*- Full Year.xlsx

### The flow of the code visualized

**_We had to make some assumptions please read those at the end as they will make more sense after you step through the flow._**

We initially check to make sure we can get to the paths that are defined and then attempt to find the "Statistical dBase" worksheet in each workbook. 

<img width="1412" height="735" alt="image" src="https://github.com/user-attachments/assets/5eb41048-ea2c-427f-88b5-a901681fc955" />

Next we are looking for all the "Stat Report Card" headings in the first 10 rows to identify which ones we need to update.

<img width="961" height="476" alt="image" src="https://github.com/user-attachments/assets/4b75c2d3-2b0e-421c-98ef-7adc8a58feb9" />

We shift down 2 rows and over 1 column to get the date that is listed. If any of these do not have a date then they need to throw an error as it is incorrectly formatted.

<img width="960" height="444" alt="image" src="https://github.com/user-attachments/assets/0ad15d10-6b26-4dad-8ba6-643221f4889c" />

Starting from the first heading in the list that we have defined in the system; we start to make pairs based on the high level Primary heading and then the subheading along with they year: Orange would be the Primary heading (STAT REPORT CARD IS INCLUDED) and yellow would be the subheading. Note that some subheadings don't really belong to the Primary heading but that is fine it's simply to make a map of where things are at. 

<img width="950" height="434" alt="image" src="https://github.com/user-attachments/assets/19716ad9-74a4-4b21-987d-7647a1ea9277" />

Now that we have (Primary heading, subheading, cell location of subheading, and the year) we take that and map it to a big list of translations to their respective metrics. This gets us the metric we need to look up for each row. 

We make the assumption that month/year is always Jan - Dec in sequential order. If the headers were to change the code does not adapt to that.

We take all of our combinations and create yyyy-mm combos so we can look up the values from the metrics data based on the param value in the metrics table. 

We then make a list of values that need to be updated. We keep all values even when not defined or 0 as 0 that way we will always overwrite data in cells. 

We then write data to all of the cells using a lambda function on the dataframe. 

If all is successful, we then save the workbook, close it, and move onto the next workbook if one exists. 

### Assumptions that were made
* Columns for the years will always be Jan - Dec of a given calendar year in sequential order.
* We simply skip a worksheet/workbook when/if it errors. We don't halt everything. Figured we should update the ones we can.
* All headers will always be in line with the STAT REPORT CARD heading.
* That the subheadings will not be moved under another Primary heading without us knowing about it. 
* That the first date reference for STAT REPORT CARD is always down 2 rows and over 1 column.
* When we reach a cell with "Production" in it we have gone as far as we should. 
