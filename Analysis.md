**Responsible**: TC  
**Responsibility**: Give technical analysis, push back any non-sense requests, give time and L.O.C estimation, ask for peer review on analysis.  
**Next**: Client Validation  
**Objective**: Giving a backend/technical analysis that is implementable during development.

## General
TC looks at the functional details listed by FC and digs deeper into the problem from a backend perspective.  
Use [Ps Tools](https://ps-tools.odoo.com/) to write the analysis.

## Setting Task Details
[[https://github.com/odoo-ps/pshk-process/blob/master/img/Analysis/analysis_assigned.png]]
Set the reviewer to TC

## Writing Tech Analysis
Paste the task's ID to Task ID, the details will be filled in afterward. 

1. Keep note of whether the database's platform, SaaS or SH.  
If it's Saas, don't think of overriding functions, add automations or scripts on top of the business flow.  
If it's SH, as much as possible try to override existing functions (and calling the super function itself).

2. Try finding similar previous developments that may help this development to be easier.

## After writing
1. Reviewer ask for review from FJA and/or others. Peers should be making inputs and try to see if it's simiilar to any previous development they did. This may help a lot.

2. Once it has passed review, copy the Analysis and put it on task under "Technical Analysis" Section. Move the analysis itself to "Posted" stage.  
[[https://github.com/odoo-ps/pshk-process/blob/master/img/Analysis/copy_analysis.png]]
