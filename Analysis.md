**Responsible**: TC  
**Responsibility**: Give technical analysis, push back any non-sense requests, give time and L.O.C estimation, ask for peer review on analysis.  
**Next**: Client Validation

## Setting Fields
Reviewer => TC

## General
TC looks at the functional details listed by FC and digs deeper into the problem from a backend perspective.  
Use [Ps Tools](https://ps-tools.odoo.com/) to write the analysis.

## Writing Tech Analysis
Paste the task's ID to Task ID, the details will be filled in afterward. 

1. Keep note of whether the database's platform, SaaS or SH.  
If it's Saas, don't think of overriding functions, add automations or scripts on top of the business flow.  
If it's SH, as much as possible try to override existing functions (and calling the super function itself).

2. Try finding similar previous developments that may help this development to be easier.

## After writing
1. Reviewer ask for review from FJA and/or others. Peers should be making inputs and try to see if it's simiilar to any previous development they did. This may help a lot.

2. Post the analysis to task and move the status to "Waiting For Client Go" as well as informing the Task Owner that estimation is completed. Put the analysis itself on "Posted" state.
