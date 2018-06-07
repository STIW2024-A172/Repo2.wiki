**1. USE CASE: MANAGE ADD INCIDENT (IMS_01)**  

1.1	 BRIEF DESCRIPTION  
This use case is initiated by the employee. This use case will enable employee to insert new incident, choose incident type, and submit incident report.

1.2	 PRE-CONDITIONS  
	Employee is logged in to the system with authorized access.

1.3	 CHARACTERISTIC OF ACTIVATION  
Event driven by the employee.

1.4	 FLOW OF EVENTS 
 
1.4.1	Basic Flow (IMS_01_01)  
•	This use case begins when the employee clicked on the “Add Incident” on the menu.  
•	The system shall display Add Incident Panel on the screen.  
•	The employee will insert incident that had happened.  
•	The employee will choose the incident type and insert necessary info.  
•	Employee clicked ‘_submit_’ button.  
•	The system shall add the incident inserted to the _Incident Report_ use case.  

1.5	POST-CONDITIONS  
•	Incident has been added

1.6	 RULE(S)  
       	Not applicable.

1.7	 CONSTRAINT(S)  
       	Not applicable.

___________________________________________________________________________________________________________________________
**2. USE CASE: MANAGE INCIDENT REPORT (IMS_02)**  

2.1	 BRIEF DESCRIPTION  
This use case is initiated by the employee or admin. This use case will enable employee to edit incident report they have submitted and enable the admin to approve or reject the incident report.  

2.2	 PRE-CONDITIONS  
	Employee or admin is logged in to the system with authorized access.

2.3	 CHARACTERISTIC OF ACTIVATION  
Event driven by the employee and admin.

2.4	 FLOW OF EVENTS 
 
2.4.1 Basic Flow (IMS_02_01)  
•	This use case begins when the employee or admin clicked on the “Incident Report” on the menu.  
•	The system shall display Incident Report Panel on the screen.  
•	The system shall display all the incident reports that has been submitted, together with the status of the report.  
•	The system shall display the description of the incident report when employee or admin click on the incident report.  
•	The employee can update the content of the incident report that they submit. (A-1: Update Incident Report)  
•	The employee can delete the incident that they submit. (A-2: Delete Incident Report)  
•	The admin can approve the incident report. (A-3: Approve Incident Report)  
•	The admin can reject the incident report. (A-4: Reject Incident Report)  

2.4.2 Alternative Flow  

A-1: Update Incident Report. (IMS_02_02)  
•	The employee shall select incident report that needed to be edited.  
•	The system shall display the incident report on the Incident Report Panel.  
•	Employee clicked on the "_Edit_” button.  
•	The employee will edit the existed incident report.  
•	Employee clicked ‘_Update_’ button.  
•	The system shall update the incident report.  
•	The system shall display “_incident updated!_” message. 

A-2: Delete Incident Report. (IMS_02_03)  
•	The employee shall select incident report that needed to be edited.  
•	The system shall display the incident report on the Incident Report Panel.  
•	Employee clicked on the "_Edit_” button.    
•	Employee clicked ‘_Delete_’ button.  
•	The system shall display confirmation message to delete the incident report.  
•	The system shall delete the incident report.  
•	The system shall display “_incident deleted!_” message.  


A-3: Approve Incident Report. (IMS_02_04)  
•	The admin shall select incident report that needed to be approved.  
•	The system shall display the incident report on the Incident Report Panel.  
•	Admin clicked on the "_Approve_” button.     
•	The system shall display confirmation message to approve the incident report.  
•	The system shall approve the incident report.  
•	The system shall display “_incident approved!_” message.  


A-4: Reject Incident Report. (IMS_02_05)  
•	The admin shall select incident report that needed to be rejected.  
•	The system shall display the incident report on the Incident Report Panel.  
•	Admin clicked on the "_Reject_” button.     
•	The system shall display confirmation message to reject the incident report.  
•	The system shall reject the incident report.  
•	The system shall display “_incident rejected!_” message.  


2.5	POST-CONDITIONS  
•	Incident has been edited, approved, or rejected.

2.6	 RULE(S)  
       	Not applicable.

2.7	 CONSTRAINT(S)  
       	Not applicable.

___________________________________________________________________________________________________________________________
**3. USE CASE: MANAGE INCIDENT CHART (IMS_03)**  

3.1	 BRIEF DESCRIPTION  
This use case is initiated by the employee or admin. This use case will enable employee and admin to view the statistics of the incident report.  

3.2	 PRE-CONDITIONS  
	Employee or admin is logged in to the system with authorized access.

3.3	 CHARACTERISTIC OF ACTIVATION  
Event driven by the employee and admin.

3.4	 FLOW OF EVENTS 
 
3.4.1 Basic Flow (IMS_03_01)  
•	This use case begins when the employee or admin clicked on the “Incident Chart” on the menu.  
•	The system shall display Incident Chart Panel on the screen.  
•	The system shall display all the overall incident reported in pie chart form, incident statistics for a year, and incident statistics for five years.  
•	The employee can change the to view incident statistics for a year, for past year. (A-1: View other year)  

3.4.2 Alternative Flow  

A-1: Update Incident Report. (IMS_03_02)  
•	The employee shall select year they want to view the incident statistics.  
•	Employee clicked on ‘_Ok_’ button.  
•	The system shall display the chart for the incident statistics for the selected year.  

3.5	POST-CONDITIONS  
       	Not applicable.

3.6	 RULE(S)  
       	Not applicable.

3.7	 CONSTRAINT(S)  
       	Not applicable.


