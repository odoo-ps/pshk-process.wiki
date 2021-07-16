# New

**Responsibile**: FC  
**Responsibility**: Add details of the task.  
**Next Stage**: Analysis  
**Objective**:  Making client's requirements as clear as possible.

## Setting Fields
Parent Task => Client Pack
Task Owner => FC

## General

FC has to decide whether customization is required for their requirement. Before asking for customization, you can try to see if any workaround solution with standard Odoo is possible. 

When FC has decided that the only solution is through customization, create the task by duplicating Sub-task template. Try to fill in as much detail as possible.

## Writing Details
Here are some suggestions on how to write a task details.

----
(*Upper Section*)  
{SaaS/SH}  v{version number} (i.e. Saas v14}  
If SH, give the link to SH Project Page.  


If Saas, specify:   
TEST DB: ....  
Production DB: ...

----
(*Business Requirement*)  
Write a more abstract analysis. Explain general requirements as to what the client wants to achieve and more importantly **WHY** the client wants it. These details might help a lot in convincing TC to do the development. 

i.e.  
Client would like to .....  
The reason why the client would like this is because ....

----
(*Functional Analysis*)  
Write more detailed analysis on how the requirement should be reflected in odoo system. Elaborating through images/videos/demonstration is highly encouraged.  

Here are some recommended way to write for particular cases:

1. New Fields
- Give the field description label.
- Give calculation formula for compute fields.


2. View Changes (form, list, report, etc.) 

[[https://github.com/odoo-ps/pshk-process/blob/master/img/New/view_change.png]]
[[https://github.com/odoo-ps/pshk-process/blob/master/img/New/report_change.png]]
- Point out where to put the fields if possible
- Elaborate as detailed as possible (name/description)
- For report, try to be specific to the external id of the report itself

3. Backend Flow related customization/development:
[[https://github.com/odoo-ps/pshk-process/blob/master/img/New/business_flow_change.png]]
- Elaborate on the flow that wants to be changed. Present what is the current flow (Odoo standard), and how should it be changed to.
- May need to directly talk to TC if quite complicated to put in words. Or you can do screen record as well.

## On Completion
Once you think the details are filled in and ready for TC to look at, move the stage to **Analysis**.
