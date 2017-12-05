Answers can be entered for three different question groups(assessments): institution/studentgroup/student. There will be three different endpoints (as it is currently in TADA) for these three question group types.

The URLS will be like:    
### For Students:    
 /api/v1/surveys/id/qgroup/id/students/id/answers/'

### For Studentgroups:     

 http://localhost:8000/api/v1/surveys/id/qgroup/id/studentgroups/id/answers/'

### For Institutions:    

 http://localhost:8000/api/v1/surveys/id/qgroup/id/institutions/id/answers/'

For institutions, the following fields are expected to be posted in the JSON:

group_text — if valid and applicable     
date_of_visit .   (required?)
comments .    
is_verified (optional?) .   
entered_at (optional?) .     
status_id (Assumed Active if not specified?) .      
respondent_type_id (optional?)               
Question_id (required).          
Answer (required)          

When an answer is first posted, if the qgroup is double-entry enabled, then server will set double entry flag to 1. Subsequent PATCH or UPDATE by a different DEO to the same qn will result in double entry verification and the flag will be set to 2. 