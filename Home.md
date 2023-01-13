Welcome to the splunkimport wiki!
This app pulls data from \\lib-mssql-misc\e$\WorkstationStats\Csvsworkstationstats-current.csv and loads it (appends) to the WorkstationStats table in the SplunkData db. This db is the data source for the Tableau dashboard:
https://tableau.admin.uillinois.edu/#/views/WorkstationUsageSplunk-SQLServer/Dashboard1?:iid=2

The app runs on a schedule, running the 5th of each month. The afore mentioned csv file is updated on the 4th of each month. Jason Colwell setup the monthly data fresh of the csv from the Library Splunk data source.

Splunk can only hold data for 180 days at most so this is necessary to have historical reporting.

There is a package pwd on this project, as it is needed in order to run a package with connection string(s) as a job. 

There is no automated way to manage source control w Tableau, so I uploaded a copy of the workbook to this repo.