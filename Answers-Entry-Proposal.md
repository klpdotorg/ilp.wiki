Answers can be entered for three different question groups(assessments): institution/studentgroup/student. There will be three different endpoints (as it is currently in TADA) for these three question group types.

The URLS will be like:    
### For Students:    
 /api/v1/surveys/id/qgroup/id/students/id/answers/'

### For Studentgroups:     

 http://localhost:8000/api/v1/surveys/id/qgroup/id/studentgroups/id/answers/'

### For Institutions:    

TO POST answers and create answergroup simultaneously:

` http://localhost:8000/api/v1/surveys/id/qgroup/id/institutions/id/answers/'` .  

For institutions, the following fields are expected to be posted in the JSON (See examples below):

group_text — if valid and applicable     
date_of_visit    
comments     
is_verified      
entered_at (optional)     
status_id (Assumed Active if not specified) .         
respondent_type_id            
answers (array of question id/answer responses)

To post new answers to institution: (POST) .  

`/api/v1/survey/<id>/qgroup/<id>/institution/<id>/answers` .     

To post new answers to existing answergroup:      

`/api/v1/survey/<id>/qgroup/<id>/institution/<id>/answergroup/<id>/answers` .     

To edit an answergroup: (PATCH)

`/api/v1/survey/<id>/qgroup/<id>/institution/<id>/answergroup/<id>`        

To fetch all answers for an answer group: (GET) .     

`/api/v1/survey/<id>/qgroup/<id>/institution/<id>/answergroup/<id>/answers` .      

To fetch specific answer: (GET)

`/api/v1/survey/<id>/qgroup/<id>/institution/<id>/answergroup/<id>/answers/<id>`

To edit a specific answer: (PATCH)

`/api/v1/survey/<id>/qgroup/<id>/institution/<id>/answergroup/<id>/answers/<id>`





**Double-entry**
When an answer is first posted, if the qgroup is double-entry enabled, then server will set double entry flag to 1. Subsequent PATCH or UPDATE by a different DEO to the same qn will result in double entry verification and the flag will be set to 2. 

Respondent Types can be one of the following:
`          name          | char_id 
------------------------+---------
 Parents                | PR
 Children               | CH
 Teachers               | TR
 Volunteer              | VR
 CBO Member             | CM
 Head Master            | HM
 SDMC Member            | SM
 Local Leader           | LL
 Akshara Staff          | AS
 Educated Youth         | EY
 Educational Officer    | EO
 Elected Representative | ER`      

### Examples
**POST answers:** .  

`curl -U admin:admin -H "Content-Type:application/json" -H "Authorization: Token 70b0eb043ca0d71d3434ad8cd395c79db140ef6a" -X POST -d '{"group_value":"Subhashini","created_by":null,"date_of_visit":"2016-08-20T00:00:00Z","respondent_type":"VR","comments":"sample","is_verified":true,"status":"IA","sysid":null,"entered_at":"2017-06-06T00:00:00Z","answers":[{"question":271,"answer":"Yes"},{"question":272,"answer":"Yes"},{"question":273,"answer":"No"},{"question":274,"answer":"No"},{"question":275,"answer":"Yes"},{"question":276,"answer":"Yes"},{"question":277,"answer":"Yes"},{"question":278,"answer":"Yes"},{"question":279,"answer":"Yes"},{"question":280,"answer":"Yes"},{"question":281,"answer":"No"},{"question":282,"answer":"Yes"},{"question":283,"answer":"Yes"},{"question":284,"answer":"Yes"},{"question":285,"answer":"Yes"},{"question":286,"answer":"Yes"},{"question":287,"answer":"Yes"},{"question":288,"answer":"Yes"},{"question":289,"answer":"Yes"},{"question":290,"answer":"Yes"},{"question":130,"answer":"4"},{"question":291,"answer":"Female"}]}' "http://127.0.0.1:8000/api/v1/surveys/2/qgroup/21/institution/4464/answers/"`

RESPONSE JSON:

`{"id":84127,"double_entry":false,"questiongroup":21,"institution":4464,"group_value":"Subhashini","created_by":null,"date_of_visit":"2016-08-20T00:00:00Z","respondent_type":null,"comments":null,"is_verified":true,"status":"IA","sysid":null,"entered_at":"2017-06-06T00:00:00Z","answers":[{"id":19123260,"question":271,"answer":"Yes","answergroup":84127,"double_entry":1},{"id":19123261,"question":272,"answer":"Yes","answergroup":84127,"double_entry":1},{"id":19123262,"question":273,"answer":"No","answergroup":84127,"double_entry":1},{"id":19123263,"question":274,"answer":"No","answergroup":84127,"double_entry":1},{"id":19123264,"question":275,"answer":"Yes","answergroup":84127,"double_entry":1},{"id":19123265,"question":276,"answer":"Yes","answergroup":84127,"double_entry":1},{"id":19123266,"question":277,"answer":"Yes","answergroup":84127,"double_entry":1},{"id":19123267,"question":278,"answer":"Yes","answergroup":84127,"double_entry":1},{"id":19123268,"question":279,"answer":"Yes","answergroup":84127,"double_entry":1},{"id":19123269,"question":280,"answer":"Yes","answergroup":84127,"double_entry":1},{"id":19123270,"question":281,"answer":"No","answergroup":84127,"double_entry":1},{"id":19123271,"question":282,"answer":"Yes","answergroup":84127,"double_entry":1},{"id":19123272,"question":283,"answer":"Yes","answergroup":84127,"double_entry":1},{"id":19123273,"question":284,"answer":"Yes","answergroup":84127,"double_entry":1},{"id":19123274,"question":285,"answer":"Yes","answergroup":84127,"double_entry":1},{"id":19123275,"question":286,"answer":"Yes","answergroup":84127,"double_entry":1},{"id":19123276,"question":287,"answer":"Yes","answergroup":84127,"double_entry":1},{"id":19123277,"question":288,"answer":"Yes","answergroup":84127,"double_entry":1},{"id":19123278,"question":289,"answer":"Yes","answergroup":84127,"double_entry":1},{"id":19123279,"question":290,"answer":"Yes","answergroup":84127,"double_entry":1},{"id":19123280,"question":130,"answer":"4","answergroup":84127,"double_entry":1},{"id":19123281,"question":291,"answer":"Female","answergroup":84127,"double_entry":1}]}`   

**GET LISTS OF ANSWERS:**

`curl -U admin:admin -H "Content-Type:applicion/json" -H "Authorization: Token 70b0eb043ca0d71d3434ad8cd395c79db140ef6a" "http://127.0.0.1:8000/api/v1/surveys/2/qgroup/21/institution/4464/answergroup/84139/answers/"
{"next":"http://127.0.0.1:8000/api/v1/surveys/2/qgroup/21/institution/4464/answergroup/84139/answers/?page=2","previous":null,"count":22,"results":[{"id":19123498,"question":271,"answer":"Yes","answergroup":84139,"double_entry":1},{"id":19123499,"question":272,"answer":"Yes","answergroup":84139,"double_entry":1},{"id":19123500,"question":273,"answer":"No","answergroup":84139,"double_entry":1},{"id":19123501,"question":274,"answer":"No","answergroup":84139,"double_entry":1},{"id":19123502,"question":275,"answer":"Yes","answergroup":84139,"double_entry":1},{"id":19123503,"question":276,"answer":"Yes","answergroup":84139,"double_entry":1},{"id":19123504,"question":277,"answer":"Yes","answergroup":84139,"double_entry":1},{"id":19123505,"question":278,"answer":"Yes","answergroup":84139,"double_entry":1},{"id":19123506,"question":279,"answer":"Yes","answergroup":84139,"double_entry":1},{"id":19123507,"question":280,"answer":"Yes","answergroup":84139,"double_entry":1}]}`     

**GET ANSWER:**

http://127.0.0.1:8000/api/v1/surveys/2/qgroup/21/institution/4464/answers/19123279/

`curl -U admin:admin "http://127.0.0.1:8000/api/v1/surveys/2/qgroup/21/institution/4464/answers/19123279/"`

_**Response:**_

`{"id":19123279,"question":290,"answer":"Yes","answergroup":84127,"double_entry":1}`


**PATCH ANSWERS:**

`curl -U admin:admin -H "Content-Type:application/json" -H "Authorization: Token 70b0eb043ca0d71d3434ad8cd395c79db140ef6a" -X PATCH -d '{"question":291,"answer":"Male"}' "http://127.0.0.1:8000/api/v1/surveys/2/qgroup/21/institution/4464/answers/19123303/"`

Response:

`{"id":19123303,"question":291,"answer":"Male","answergroup":84128,"double_entry":1}`

**POST NEW ANSWERS with existing answergroup:**

`curl -U admin:admin -H "Content-Type:application/json" -H "Authorization: Token 70b0eb043ca0d71d3434ad8cd395c79db140ef6a" -X POST -d '{"answers":[{"question":291,"answer":"Male"}]}' "http://127.0.0.1:8000/api/v1/surveys/2/qgroup/21/institution/4464/answergroup/84139/answers/"`


**GET ANSWERGROUP:**

`curl -U admin:admin -H "Content-Type:application/json" -H "Authorization: Token 70b0eb043ca0d71d3434ad8cd395c79db140ef6a" "http://127.0.0.1:8000/api/v1/surveys/2/qgroup/21/institution/4464/answergroup/84139/"
{"id":84139,"double_entry":false,"questiongroup":21,"institution":4464,"group_value":"Subhashini","created_by":null,"date_of_visit":"2016-08-20T00:00:00Z","respondent_type":null,"comments":null,"is_verified":true,"status":"IA","sysid":null,"entered_at":"2017-06-06T00:00:00Z"}`


