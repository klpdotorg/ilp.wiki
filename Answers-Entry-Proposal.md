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

GET Example:

`curl -U admin:admin "http://127.0.0.1:8000/api/v1/surveys/2/qgroup/21/institution/4464/answers/"` .   
To TURN off pagination, do `?per_page=0` to the above URL. That'll turn off pagination.   

JSON:  
`    {
  "next": "http://127.0.0.1:8000/api/v1/surveys/2/qgroup/21/institution/4464/answers/?page=2",
  "previous": null,
  "count": 23,
  "results": [
    {
      "id": 368899,
      "questiongroup": 21,
      "institution": 4464,
      "group_value": "Sangeetha",
      "double_entry": 0,
      "created_by": null,
      "date_of_visit": "2016-08-20T00:00:00Z",
      "respondent_type": null,
      "comments": null,
      "is_verified": true,
      "status": "IA",
      "sysid": null,
      "entered_at": "2017-06-06T00:00:00Z",
      "answers": [
        {
          "question": 271,
          "answer": "Yes"
        },
        {
          "question": 272,
          "answer": "Yes"
        },
        {
          "question": 273,
          "answer": "No"
        },
        {
          "question": 274,
          "answer": "No"
        },
        {
          "question": 275,
          "answer": "Yes"
        },
        {
          "question": 276,
          "answer": "Yes"
        },
        {
          "question": 277,
          "answer": "Yes"
        },
        {
          "question": 278,
          "answer": "Yes"
        },
        {
          "question": 279,
          "answer": "Yes"
        },
        {
          "question": 280,
          "answer": "Yes"
        },
        {
          "question": 281,
          "answer": "No"
        },
        {
          "question": 282,
          "answer": "Yes"
        },
        {
          "question": 283,
          "answer": "Yes"
        },
        {
          "question": 284,
          "answer": "Yes"
        },
        {
          "question": 285,
          "answer": "Yes"
        },
        {
          "question": 286,
          "answer": "Yes"
        },
        {
          "question": 287,
          "answer": "Yes"
        },
        {
          "question": 288,
          "answer": "Yes"
        },
        {
          "question": 289,
          "answer": "Yes"
        },
        {
          "question": 290,
          "answer": "Yes"
        },
        {
          "question": 130,
          "answer": "4"
        },
        {
          "question": 291,
          "answer": "Female"
        }
      ]
    },]`
### POST example

`curl -U admin:admin -H "Content-Type:application/json" -H "Authorization: Token 70b0eb043ca0d71d3434ad8cd395c79db140ef6a" -X POST -d '{"group_value":"Subhashini","double_entry":0,"created_by":null,"date_of_visit":"2016-08-20T00:00:00Z","respondent_type":null,"comments":null,"is_verified":true,"status":"IA","sysid":null,"entered_at":"2017-06-06T00:00:00Z","answers":[{"question":271,"answer":"Yes"},{"question":272,"answer":"Yes"},{"question":273,"answer":"No"},{"question":274,"answer":"No"},{"question":275,"answer":"Yes"},{"question":276,"answer":"Yes"},{"question":277,"answer":"Yes"},{"question":278,"answer":"Yes"},{"question":279,"answer":"Yes"},{"question":280,"answer":"Yes"},{"question":281,"answer":"No"},{"question":282,"answer":"Yes"},{"question":283,"answer":"Yes"},{"question":284,"answer":"Yes"},{"question":285,"answer":"Yes"},{"question":286,"answer":"Yes"},{"question":287,"answer":"Yes"},{"question":288,"answer":"Yes"},{"question":289,"answer":"Yes"},{"question":290,"answer":"Yes"},{"question":130,"answer":"4"},{"question":291,"answer":"Female"}]}' "http://127.0.0.1:8000/api/v1/surveys/2/qgroup/21/institution/4464/answers/"` .   

Response JSON:

`{"id":84073,"questiongroup":21,"institution":4464,"group_value":"Subhashini","double_entry":0,"created_by":null,"date_of_visit":"2016-08-20T00:00:00Z","respondent_type":null,"comments":null,"is_verified":true,"status":"IA","sysid":null,"entered_at":"2017-06-06T00:00:00Z","answers":[{"question":291,"answer":"Female"},{"question":130,"answer":"4"},{"question":290,"answer":"Yes"},{"question":289,"answer":"Yes"},{"question":288,"answer":"Yes"},{"question":287,"answer":"Yes"},{"question":286,"answer":"Yes"},{"question":285,"answer":"Yes"},{"question":284,"answer":"Yes"},{"question":283,"answer":"Yes"},{"question":282,"answer":"Yes"},{"question":281,"answer":"No"},{"question":280,"answer":"Yes"},{"question":279,"answer":"Yes"},{"question":278,"answer":"Yes"},{"question":277,"answer":"Yes"},{"question":276,"answer":"Yes"},{"question":275,"answer":"Yes"},{"question":274,"answer":"No"},{"question":273,"answer":"No"},{"question":272,"answer":"Yes"},{"question":271,"answer":"Yes"}]}`         