[[HomePage]]
-----

Describe [[PrideIFS]] here.

*!!! Operations Support Group
*Finance & Logistics
*Quality Process Improvment & Saftey
*IT Facilitation
----
* *CMS Overview*
* PRIDE Industries has developed a web-based software system for management of its diverse government contracts.  This Contract Management System, called CMS, will provide a platform for complete project management. CMS dramatically simplifies the management of custodial, administrative or facilities maintenance contracts, improves quality and timely reporting, and improves communication between the contractor and its government customer.

* Individual Government personnel such as the COTR and Contracting Officer will be given their own user name and password that will allow them access to the system where they can review data in a real-time environment when it is convenient for them. The Contract Management System uses an Apache web-server technology on the Linux operating system.  (Note:  64.4% of all web-sites, over 9.5 million worldwide, use Apache web-servers running on Linux.)

* CMS software resides on a fully redundant, fault-tolerant, scaleable, �virtual� cluster.  All components are fully redundant and automatically fail-over to backup servers if anything goes wrong.  Website traffic is automatically load-balanced across any number of servers. In addition to being fully redundant, all databases are backed up to tape daily. Tape backup media is cycled to a local fire vault and to off-site storage.

----
* *CMS Modules*
* CMS has seven modules attendance, quality, work orders, inventory, scheduling, reports, and data maintenance. Each one of these modules serves a very important role in the overall CMS functionality. Each module allows you to manage your employee�s time & attendance, mange the quality of your site and its performance to determine trends and patterns. CMS allows you users to submit work orders to apply labor, costs, and tasks to your site. You can perform inventory and manage your products by their locations, part number or its quantity. CMS has the ability to create schedules with frequencies that tailor the needs of any situation. The first module is the.
----
**Attendance Module**
*The attendance module is where all your time and attendance is kept each menu has different functionality. The first one we will look at is the time worksheet.

**Time Worksheet*- Was developed to Add or Edit Time clock entries.

*The time worksheet displays the employees clock number, name, date, times in & out, hours, hours type, trade code, WO#(work order assigned), WO line#(number assigned), alternate pay rate, and in device. The time work sheet collects data from a web-based iGuard time clock. The clock automatically imports into CMS time work sheet for approval by Management. The time worksheet allows management to set Flags, OT, set lunch deduction, display a trade code for each employee and imports holiday hours. Please note the time worksheet data will remain on the time worksheet until posted to the Labor Transaction file.

**Hours Detail Report*-Report allows to detail hour by employee.

*Displays productivity ratings. Used to verify data from the Apply Costs or Time Clock screens. Selection is available by date ranges, employee groups and work order groups. You have the ability to export your report into excel and send it to other users.

**Labor Detail Creation-* Creates labor detail for Payroll by pay period.

*Must be run after any data is added from the Apply Costs or Time Clock screens. Calculates Overtime, Double-time and Productivity rates. Shows errors in time overlap.

**Payroll Detail Report Payroll-* Detailed by date range and/or employees.

*This report shows the hours and rates that get loaded to the Ceridian system.

**Employee Timecards-* Employee timecards.

*Selection is available by Location, Employee and date ranges. Results are in PDF format.

**Current Hours Not Download-*

*Shows hourly employees with current hours for the pay period that WILL NOT be downloaded to Ceridian.

**Employee Job Code Audit-*

*Shows Employee Job Codes that are NOT setup in CMS

**Hours Rounding Audit-*

*Shows Hours NOT Rounded to the nearest quarter hour.

**Labor Transaction vs. Employee Codes Audit-*

*Shows Labor Transactions that do NOT match the current Employee Job Code and Rate. This condition occurs when a PSC has been processed in Ceridian AFTER the transaction has been posted in CMS. You must have permission to view pay rates to correctly use this report.

**STD Hours Audit-*

*Shows active hourly employees with STD hours for the pay period.

**Time Study Audit-*

*Shows Trade Code Hours for Employee with missing Time Study entries by Pay Period.

**Zero Hours Audit-*

*Shows active hourly employees with zero total hours for the pay period.

**Employee List-*

*Shows Employee Payroll Rates and Job Codes. Allows update of default Trade Code, Shift and Badge Number.

**Hours by Employee List-*

*Summary listing of hours for each employee per current pay period. Show posted (approved) and worksheet (pending) by hour�s type.

**Hours Detail By Standard-*

*Shows Ratings for Employees by Standard. Use Ctrl key to multi-select employees, standards and trade codes.

**Productivity Rating History-*

*Shows Ratings for Employees that were paid using a Productivity rating by pay period.

**Trade Code Rate List-*

*Shows Trade Codes and Base Rates

**Set Date Status-*

*Maintain date_status table. Dates must be set to COMPLETE before download to payroll.
----
** Quality Module **

*The quality module was established to track the overall quality of schedules, tasks and their frequency's in CMS electronically. Each of these areas can be tracked to determine if trends are occurring or if the overall process can be improved. The quality module has three sub menus, View Locations, CAR�s & NCR's, and Inspections/PDA.

* View Locations- allows managers or inspectors to view a single schedule or multiple schedules across a entire site and view tasks within a schedule and determine how many tasks were identified during an inspection and if all tasks for that schedule were either, (*S*) Completed Task with Quality Measurements-Satisfactory, (*U*) Completed Task with Quality Measurements-Unsatisfactory, (*M*) Completed Task with Multiple Quality ratings, (*S*) Scheduled Task Rework, (*C*) Customer Comment

* Each schedule has a status icon in each of its tasks if it has been inspected by and inspector. If you click on a status icon it will take you into the View Task Inspection Detail table. This table displays the category, task, date & time stamp, status, inspector comments, inspected by, customer comments, and add NCR's. (*Note inspections should be performed on a weekly basis and recorded in CMS to identify trends.)

* Task and Inspection Detail table allows you to view inspection detail. Once a manager or inspector has determined the status of a task he or she can edit the inspection by selecting the edit option. This will take you into the Add/Edit Task Quality Rating where you can change the status of the task inspected and note any additional faults, comments, and submit the rating to that task within the schedule.
----

**Work Orders Module **

*The *Work Order System* allows for the Government customer or Contractor personnel to generate a Work Order Request using pull-down menus with Locations, Work Order Type (Emergency, Routine, Rework, Pest Control, etc.) and CLIN numbers pre-programmed into the system. Once a Work Order Request has been generated, either on-line or from a phone call from a customer, the Work Order Request can be approved via an on-line system directly to the COTR,(Contracting Office Technical Representative)This process is required due to the nature of the work and possible cost associated to request. After approval of the Work Order Request by the Government customer, the Work Order can be scheduled and tracked through the system to completion.  This process reduces paper flow and improves efficiencies in scheduling. The work Order module is a very power full tool within CMS. Work order screens can be modified to include any necessary information. It will also create a Bill of Materials list, which would include all of the disposable supplies and other items required in the contract.  When the Work Order is closed, it will relieve the inventory of those expended supplies for that location and update the supplies quantity in the Inventory Module.

*The work order module sub menus consist of new labor, assign tasks, view tasks, apply costs, cancel, complete IQ's, close, view, add comments, agency temps, REA's etc. The first work order menu we will look at is the routine menu.

**Routine*- The routine sub menu allows the representative taking the request to ask a series of questions before filling out the routine work order form. The work order can be detailed and will normally ask, where will this work be done, who will this work be done for, when was the request made, what work needs to be done, what task are associated with this routine work order, when does the tenant want this work done, and finally Schedule Start and Finish Dates which are optional, and may schedule later. Example of a routine W.O. would be issues that don't meet the criteria of an urgent or emergency call. Routine work order response times differ from the statement of work for that contract. But most calls that don't meet the criteria of an emergency or urgent call fall under routine. To find out exactly what the turn around time is consult with your site manager.

**Urgent*- The urgent work order screen is identical to the routine work order table. The only difference is the urgent work order screen helps call center reps process urgent work orders in a more efficient manner and reduces errors when selecting a W.O. type. Example of an urgent W.O. would be, Failures or deficiencies, which do not immediately endanger the occupants or threaten damage to the property, but would inconvenience and affect the health and well being of the occupants. When an urgent work order is received the call center rep will place work order at the top of the queue and send out the closest dispatcher. *Note an urgent work response time may differ from the statement of work for that contract. To find out exactly what the turn around time is consult with your site manager.

**Emergency*- The emergency work order screen is identical to the routine & urgent work order table. The only difference is the emergency work order screen helps call center reps process emergency work orders in a more efficient manner and reduces errors when selecting a W.O. type. Example of an emergency W.O. would be, correcting failures, which constitute an immediate safety issue, health hazard, and risk of property damage or threat to the environment. When an emergency work order is received the call center rep will place the work order at the top of the queue and send out the closest dispatcher and possibly notify management. *Note an emergency work response time may differ from the statement of work for that contract. To find out exactly what the turn around time is consult with your site manager.

**COM*- (Change Of Occupancy Maintenance) menu called COM is the act of preparing a unit for new occupants. The contractor shall establish and operate a comprehensive change of occupancy maintenance program to inspect, maintain, service, repair and/ or replace all interior and exterior components and accessories listed. The COM is done in a manner to preserve continuous safe habitability, structural integrity and a clean pleasant appearance. Contractor shall turn around COM housing units to include major maintenance in accordance with all rules. This is process is usually filled out by the housing manager or COTR. (Contracting Officer Technical Representative)

**PM*- (Preventive Maintenance) the purpose of this menu is to ensure that a certain type of items receive periodic inspection, repair, maintenance, and service. The work order system ensures the following equipment, items, and/or systems, are kept in such a condition that they remain operational, clean neat in appearance and may be continually utilized safely for their intended purpose as designed.  All recurring maintenance programs schedules are submitted 30 days prior to commencement of the program to the QA personnel.  Some systems that would require pm�s would be HVAC systems, Playground area equipment, gutters cleaning and repair, fireplace chimney cleaning and inspection, Swamp coolers, grounds maintenance, securing of inactive units.

**IQ*- (Indefinite Quantity) menu is for the work order that needs to be processed for something that is not in the scope of the contract.  IQ work orders are created for an unknown amount. It all depends on the statement of work in the contract. Normal call center reps should not be performing IQ�s. A site manager, project manager, IQ specialist or district manager should be the only ones performing this option. Example of an IQ: NBVC Housing processes a routine work order to fix a dishwasher in a unit and it is determined that the dishwasher needs to be replaced once the tech has arrived on site. The site manager would then process an IQ for an undermined amount not within the scope of the contract to replace the dishwasher. This would constitute an IQ work order. Note* Remember each site is different depending on the scope of work being done.

**Scheduled*- The schedule a work order menu allows users to view work orders that are scheduled. They can enter a work order number and search for the status for scheduling purposes. Users can click the W.O. search button to go to the work order search page. You are able to update a schedule in this menu once you have determined the new schedule dates and times.

**Unscheduled*- The unscheduled work order menu allows users to view work orders that are unscheduled. Here you can click a work order to schedule that Work Order. You can view all work orders that have not been scheduled yet. Once you have determined what start dates you want for your schedule you can click the submit scheduled dates button to save the scheduled dates and times.

**Assign Tasks*- The assign tasks menu allows users to assign or schedule work order tasks with a start date, AM/PM; they can assign a person, and enter estimated duration. This table allows to schedule work order menu gives you Task Desc, WO No./Line, Type, Zone Address, Call-in Pref Srvc and Alt Srvc.

**View Tasks*- The view tasks menu allows users to view work order task schedules. They can filter work orders by trade codes, technician, time block, or schedule date from, schedule date to. With these filters users can find any scheduled work order meeting the filter criteria listed. *Note* work orders must have a Status of Open (O), and meet the filter criteria. To be located in the view tasks menu.

**Apply Costs*- The ability to apply cost allows users to apply cost to a work order in the rate of labor apply labor, apply time study, apply sub contract work, apply materials, and [[apply faults]].

**Cancel*- The ability to cancel a work order and its status

**Close*- The ability to close a work order and its status

**View*- View Work Order Click Search button to go to the work order search page, or enter a work order number and click View button to view details of a work order. Then you may click print button to print the work order.

**Add Comments*- Add Comments to a work order enter a work order number and click view work order button to view details of a work order. Click W.O. Search button to go to the work order search page. Then add your comment.

**Agency Temps*- User Maintenance agency temps menu: click user lookup button to lookup existing user profiles using the Username. Add a new non-employee by clicking the Clear Form button. Then complete and submit the form by clicking the Add button. PRIDE employees must be added via the payroll system. Click User Search button to open a search page.

**Approval*- Work Orders for approval menu allows you to click a WO No. and jump to the Approve/Deny Work Order page, or click the magnifying glass to view the Work Order. Click a column heading to sort by that column.

**W.O. Request*- Work Order Request menu allows users, reps and managers to request work that needs to be done. The user will fill in all required fields and click the request work order button.

**Inventory Module **

**Create Part*- The create part menu allows you to create a parts with the following fields.master part numbers, Part number Category, Type, Status, Model, Unit of Measure,Is this part a loaner,Description.

**Edit/Delete*- The edit delete option

**Search*- The search menu allows users to search for item master part number.

**Transactions*- Create an inventory transaction of many people

**Add Serial#*-

* Inventory Module
* Scheduling Module
* Reports Module
* Data Maintenance Module
*Facilities

