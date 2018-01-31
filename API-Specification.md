# Users   
## Register a new user
> /api/v:version/users/register   
# Boundary
## Admin boundaries
> GET [/api/v:version/boundary/admin1s/](https://github.com/klpdotorg/ilp/wiki/API-Specification#get-apivversionboundaryadmin1s-returns-all-admin1district-boundaries) 

> GET [/api/v:version/boundary/admin1/:id/admin2/](https://github.com/klpdotorg/ilp/wiki/API-Specification#get-apivversionboundaryadmin1idadmin2-returns-all-admin2block-boundaries-in-the-district) 

> GET [/api/v:version/boundary/admin1/:id/admin3/](https://github.com/klpdotorg/ilp/wiki/API-Specification#get-apivversionboundaryadmin1idadmin3-returns-all-admin3cluster-boundaries-in-the-district)

> GET [/api/v:version/boundary/admin2s/](https://github.com/klpdotorg/ilp/wiki/API-Specification#get--apivversionboundaryadmin2s-returns-all-admin2block) 

> GET [/api/v:version/boundary/admin2/:id/admin3/](https://github.com/klpdotorg/ilp/wiki/API-Specification#get-apivversionboundaryadmin2idadmin3-returns-all-admin3cluster-boundaries-in-the-block)

> GET [/api/v:version/boundary/admin3s/](https://github.com/klpdotorg/ilp/wiki/API-Specification#get-apivversionboundaryadmin3s-returns-all-admin1district-boundaries) 
## Boundaries
> /api/v:version/boundaries/  
## ElectoralBoundaries  
> /api/v1/boundary/assemblies    
> /api/v1/boundary/parliaments  
# BoundaryType  
> /api/v:version/boundarytype  
> /api/v:version/boundarytype/<pk>  
# Institutions
> [api/v:version/institutions/](https://github.com/klpdotorg/ilp/wiki/API-Specification#get-apiv1institutions-returns-10-school-name-ids-and-details-paginated)
> [api/v:version/institutions/info/](https://github.com/klpdotorg/ilp/wiki/API-Specification#get-apiv1schoolsinfo-returns-10-school-name-and-ids-paginated)
# InstitutionManagements   
> /api/v:version/institution/managements   
# InstitutionCategories   
> /api/v:version/institution/categories   
# Languages   
> /api/v:version/institution/languages
# StudentGroups
> /api/v:version/institutions/{institutionid}/studentgroups/  
> /api/v:version/studentgroups/  
> /api/v:version/students/{student id}/studentgroups/  
# Students
> /api/v:version/students/  
> /api/v:version/institution/{institutionid}/studentgroups/{id}/students/  
> /api/v:version/studentgroups/{id}/students/  
# [QuestionGroup mapping](https://github.com/klpdotorg/ilp/wiki/API-Specification#questiongroup-institution-mapping)
> [POST /api/v1/questiongroupinstitutionmap ](https://github.com/klpdotorg/ilp/wiki/API-Specification#post-apiv1questiongroupinstitutionmap)  
> /api/v1/questiongroupstudentgroupmap
-------
## Users   
### Register a new user   
POST to the /users/register endpoint with the following fields:   
`{
    "email": [
        "This field is required."
    ],
    "password": [
        "This field is required."
    ],
    "mobile_no": [
        "This field is required."
    ]
}`   

## Boundaries

Supports all CRUD operations for Boundaries (POST, PUT, PATCH, GET, LIST, DELETE). JSON structure is similar to TADA. Currently, delete is not working. TBD later.  

### CREATE 

Sample JSON to post:  
```  
{'parent': '2', 'name': 'test_SD', 'boundary_type': 'SD',
        'type': 'primary','status': 'AC'}  
```
### GET
`/boundaries` returns all boundaries  
Query params:  
`boundary_type` = 'pre' or 'primary'. Will return boundaries of the type if specified. (OPTIONAL)  
`parent` = parent id. Returns all children of a particular parent boundary. (OPTIONAL)  

## Admin Boundaries
### GET /api/v:version/boundary/admin1s/. Returns all admin1(district) boundaries.
Query Params:  
* `school_type` => [all]/primary/pre
* `meetingreport` => true

Response Struct:
```
{
    "count": :total_count,
    "next": "/api/v:version/boundary/admin1s?page=2",
    "previous": null,
    "results": [
        {
            "id": :boundary_id,
            "name": :boundary_name,
            "dise_slug": :boundary_dise_slug,
            "type": "district",
            "school_type": :institute_type,
            "status": :boundary_status
        },
        ...
    ]
}
```


### GET /api/v:version/boundary/admin1/:id/admin2/. Returns all admin2(block) boundaries in the district.
Query Params:

Response Struct:
```
{
    "count": :total_count,
    "next": "/api/v:version/boundary/admin1/:id/admin2/?page=2",
    "previous": null,
    "results": [
        {
            "id": :boundary_id,
            "name": :boundary_name,
            "dise_slug": :boundary_dise_slug,
            "type": "block",
            "school_type": :institute_type,
            "status": :boundary_status
        },
        ...
    ]
}
```


### GET /api/v:version/boundary/admin1/:id/admin3/. Returns all admin3(cluster) boundaries in the district.
Query Params:

Response Struct:
```
{
    "count": :total_count,
    "next": "/api/v:version/boundary/admin1/:id/admin3/?page=2",
    "previous": null,
    "results": [
        {
            "id": :boundary_id,
            "name": :boundary_name,
            "dise_slug": :boundary_dise_slug,
            "type": "cluster",
            "school_type": :institute_type,
            "status": :boundary_status
        },
        ...
    ]
}
```

### GET  /api/v:version/boundary/admin2s/. Returns all admin2(block).
Query Params:
* `school_type` => [all]/primary_school/preschools
* `meetingreport` => true

Response Struct:
```
{
    "count": :total_count,
    "next": "/api/v:version/boundary/admin2s?page=2",
    "previous": null,
    "results": [
        {
            "id": :boundary_id,
            "name": :boundary_name,
            "dise_slug": :boundary_dise_slug,
            "type": "block",
            "school_type": :institute_type,
            "parent": {
                "id": :boundary_parent_id,
                "name": :boundary_parent_name,
                "dise_slug": :boundary_parent_dise_slug,
                "type": "district",
                "school_type": :institute_type,
                "status": :boundary_status
            }
        },
        ...
    ]
}
```

### GET /api/v:version/boundary/admin2/:id/admin3/. Returns all admin3(cluster) boundaries in the block.
Query Params:

Response Struct:
```
{
    "count": :total_count,
    "next": "/api/v:version/boundary/admin2/:id/admin3/?page=2",
    "previous": null,
    "results": [
        {
            "id": :boundary_id,
            "name": :boundary_name,
            "dise_slug": :boundary_dise_slug,
            "type": "cluster",
            "school_type": :institute_type,
            "status": :boundary_status
        },
        ...
    ]
}
```

### GET /api/v:version/boundary/admin3s/. Returns all admin1(district) boundaries.
Query Params:
* `school_type` => [all]/primary_school/preschools
* `meetingreport` => true

Response Struct:
```
{
    "count": :total_count,
    "next": "/api/v:version/boundary/admin3s?page=2",
    "previous": null,
    "results": [
        {
            "id": :boundary_id,
            "name": :boundary_name,
            "dise_slug": :boundary_dise_slug,
            "type": "district",
            "school_type": :institute_type,
            "status": :boundary_status
        },
        ...
    ]
}
```

## School
### GET /api/v1/institutions/. Returns 10 school name, IDs and details. Paginated.
Optional query parameters:

* `geometry` => [no] / yes
* `school_type` => [both] / preschools / primaryschools
* `admin1` => [""] / :admin1Id
* `admin2` => [""] / :admin2Iid
* `admin3` => [""] / :admin3Iid
* `partner_id` => [""] / :partnerId
* `academic_year` => [settings.DEFAULT_ACADEMIC_YEAR] / :academicYear
* `programmes` => [""] / :programme_ids (seperated by commas)

Response Struct:
```
{
    "count": :institution_count,
    "next": /api/v1/schools/list/page=2,
    "previous": null,
    "features": [
        {
            "id": :institution_id,
            "name": :institution_name,
            "boundary": {
                "id": :boundary_id,
                "name": :boundary_name,
                "dise_slug": :boundary_dise_slug,
                "type": "cluster",
                "school_type": :institute_type,
                "status": :boundary_status
            },
            "admin1": :institution_admin1(district),
            "admin2": :institution_admin2(block),
            "admin3": :institution_admin3(cluster),
            "address_full": :institution_address,
            "dise": X12XXXX,
            "type": {
                "id": :institute_type_char_id,
                "name": :institute_type
            },
            "category": 11,
            "languages": [],
            "dise": null,
            "area": null,
            "landmark": "bangalore",
            "pincode": null,
            "gender": "co-ed",
            "management": 1
        },
        ...
    ]
}

When geometry=yes

{
    "count": :institution_count,
    "next": "/api/v1/schools/list/?geometry=yes&page=2",
    "previous": null,
    "type": "FeatureCollection",
    "results": [
        {
            "type": "Feature",
            "properties": {
                "id": :institution_id,
                "name": :institution_name,
                "boundary": {
                    "id": :boundary_id,
                    "name": :boundary_name,
                    "dise_slug": :boundary_dise_slug,
                    "type": "cluster",
                    "school_type": :institute_type,
                    "status": :boundary_status
                },
                "admin1": :institution_admin1(district),
                "admin2": :institution_admin2(block),
                "admin3": :institution_admin3(cluster),
                "address_full": :institution_address,
                "dise": X1XX233,
                "type": {
                    "id": :institute_type_char_id,
                    "name": :institute_type
                },
                "category": 11,
                "languages": [],
                "dise": null,
                "area": null,
                "landmark": "bangalore",
                "pincode": null,
                "gender": "co-ed",
                "management": 1
            },
            "geometry": {
                "type": "Point",
                "coordinates": [
                    75.4726025,
                    16.1007215
                ]
            }
        },
        ...
    ]
}    
```
Some reference to KLP codebase:

SchoolsList: https://github.com/klpdotorg/dubdubdub/blob/develop/apps/schools/api_views/school.py#L30

### GET /api/v1/institutions/info. Returns 10 school name and IDs. Paginated.
Optional query parameters:

* `geometry` => [no] / yes
* `school_type` => [both] / preschools / primaryschools
* `admin1` => [""] / :admin1Id
* `admin2` => [""] / :admin2Iid
* `admin3` => [""] / :admin3Iid
* `partner_id` => [""] / :partnerId
* `academic_year` => [settings.DEFAULT_ACADEMIC_YEAR] / :academicYear
* `programmes` => [""] / :programme_ids (seperated by commas)

Response Struct:
```
{
    "count": :boundary_count,
    "next": "/api/v1/schools/info/?page=2",
    "previous": null,
    "features": [
        {
            "id": :institution_id,
            "name": :institution_name,
            "mgmt": :institution_management,
            "cat": :institution_category,
            "moi": :institution_moi,
            "sex": :institution_gender,
            "address_full": :institution_address,
            "landmark": :institution_landmark,
            "identifiers": :institution_identifiers,
            "admin3": :boundary_serializer(),
            "admin2": :boundary_serializer(),
            "admin1": :boundary_serializer(),
            "buses": #TODO,
            "parliament": {
                "id": :institution.institution_mp_id,
                "name": :institution.institution_mp.name
            },
            "assembly": {
                "id": :institution.institution_mla_id,
                "name": :institution.institution_mla.name
            },
            "ward": null,
            "dise": XX121212X,
            "type": {
                "id": :institute_type_char_id,
                "name": :institute_type
            },
            "num_boys": :insitution.instituionstugendercount.boys,
            "num_girls": :insitution.instituionstugendercount.girls,
            "basic_facilities": {
                #TODO
                "playground": :bool,
                "library": :bool,
                "computer_lab": :bool
            },
            "images": [] #TODO,
            "has_volunteer_activities": :bool #TODO
        },
        ...
    ]
}
```
## Institution Managements   
Lists all types of institution managements possible.    
### GET /api/v1/institution/managements   
```
[{"id":1,"name":"Department of Education"},{"id":2,"name":"SWD"},{"id":3,"name":"Local Body"},{"id":4,"name":"Pvt. Aided"},{"id":5,"name":"Pvt. Unaided"},{"id":6,"name":"Others"},{"id":7,"name":"Approved"},{"id":8,"name":"SSA"},{"id":9,"name":"KGBV"},{"id":10,"name":"Pvt. Aided SC"},{"id":11,"name":"Pvt. Aided ST"},{"id":12,"name":"Jawahar"},{"id":13,"name":"Central"},{"id":14,"name":"Sainik"},{"id":15,"name":"Central Govt."},{"id":16,"name":"NRI"},{"id":17,"name":"Madrasa-Aided"},{"id":18,"name":"Madrasa-Unaided"},{"id":19,"name":"Arabic-Aided"},{"id":20,"name":"Arabic-Unaided"},{"id":21,"name":"Sanskrit-Aided"},{"id":22,"name":"Pvt. Unaided SC"},{"id":23,"name":"Pvt. Aided ST"},{"id":24,"name":"Un-Recognized"},{"id":25,"name":"Tribal/Social Welfare Dept."}]
```
## Institution Categories   
Lists all institution categories available    
### GET /api/v1/institution/categories

```
[{"name":"Model Primary","type":{"id":"primary","name":"Primary School"}},{"name":"Lower Primary","type":{"id":"primary","name":"Primary School"}},{"name":"Upper Primary","type":{"id":"primary","name":"Primary School"}},{"name":"Secondary","type":{"id":"primary","name":"Primary School"}},{"name":"Anganwadi","type":{"id":"pre","name":"Pre School"}},{"name":"Akshara Balwadi","type":{"id":"pre","name":"Pre School"}},{"name":"Independent Balwadi","type":{"id":"pre","name":"Pre School"}}]
```   

## Languages   

### GET /api/v1/institution/languages   

Lists all possible languages for schools   

```[{"char_id":"kan","name":"Kannada"},{"char_id":"urd","name":"Urdu"},{"char_id":"tam","name":"Tamil"},{"char_id":"tel","name":"Telugu"},{"char_id":"eng","name":"English"},{"char_id":"mar","name":"Marathi"},{"char_id":"hin","name":"Hindi"},{"char_id":"kon","name":"Konkani"},{"char_id":"sin","name":"Sindhi"},{"char_id":"oth","name":"Other"},{"char_id":"guj","name":"Gujarati"},{"char_id":"unknown","name":"Not Known"},{"char_id":"multi","name":"Multiple Language"},{"char_id":"nep","name":"Nepali"},{"char_id":"ori","name":"Oriya"},{"char_id":"ben","name":"Bengali"},{"char_id":"mal","name":"Malayalam"},{"char_id":"san","name":"Sanskrit"},{"char_id":"lam","name":"Lamba"}]```

### GET /api/v1/survey/:survey_id/qgroup/:qgroup_id/answers/meta/ .
Returns meta values of a question group separated by sources and respondents. 

Optional query parameters:

* `source` => web / ivrs / sms / mobile / csv / community / anganwadi
* `version` => 
* `institution_type` => [primary] / preschools / all schools
* `institution_id` => [""] / :institutionId
* `admin1_id` => [""] / :admin1Id
* `admin2_id` => [""] / :admin2Id
* `admin3_id` => [""] / :admin3Id
* `mp_id` => [""] / :mpId
* `mla_id` => [""] / :mlaId
* `start_date` => [""] / :startDate
* `end_date` => [""] / :endDate

Response Struct:
```
{
    "respondents": {},
    "web": {
        "stories": 0,
        "last_story": null,
        "verified_stories": 0,
        "schools": 0
    },
    "total": {
        "stories": 0,
        "schools": 44122,
        "schools_with_stories": 0
    },
    "ivrs": {
        "stories": 0,
        "last_story": null,
        "schools": 0
    },
    "sms": {
        "gka_districts": [],
        "stories": 0,
        "last_story": null,
        "schools": 0
    },
    "top_summary": {
        "total_schools": :inst_count,
        "gka_schools": :gka_school_count,
        "children_impacted": :count,
        "education_volunteers": :count
    },
    "mobile": {
        "stories": 0,
        "last_story": null,
        "schools": 0
    },
    "csv": {
        "stories": 83010,
        "last_story": "2017-03-24",
        "schools": 1033
    },
    "community": {
        "stories": 0,
        "last_story": null,
        "schools": 0
    },
    "users": {},
    "anganwadi": {
        "stories": 0,
        "last_story": null,
        "schools": 0
    }
}
```

Some reference to KLP codebase:

StoryMetaView: https://github.com/klpdotorg/dubdubdub/blob/develop/apps/stories/api_views.py#L652
ILP(QGroupAnswersMetaAPIView): https://github.com/klpdotorg/ilp/blob/master/apps/assessments/api_views/answers/meta.py


### GET /api/v1/survey/:survey_id/qgroup/:qgroup_id/answers/volume/ 

Returns the number of stories per month per year.

Optional query parameters:

* `source` => web / ivrs / sms / mobile / csv / community / anganwadi
* `version` => 
* `institution_type` => [primary] / preschools / all schools
* `institution_id` => [""] / :institutionId
* `admin1_id` => [""] / :admin1Id
* `admin2_id` => [""] / :admin2Id
* `admin3_id` => [""] / :admin3Id
* `mp_id` => [""] / :mpId
* `mla_id` => [""] / :mlaId
* `start_date` => [""] / :startDate
* `end_date` => [""] / :endDate
* `response_type` => [call_volume] / 

Response Struct:
```
{
    "user_groups": {},
    "volumes": {
        "2016": {
            "Jan": 0,
            "Feb": 0,
            "Mar": 0,
            "Apr": 0,
            "May": 0,
            "Jun": 3280,
            "Jul": 7133,
            "Aug": 10673,
            "Sep": 12392,
            "Oct": 11883,
            "Nov": 11755,
            "Dec": 9689
        },
        "2017": {
            "Jan": 7995,
            "Feb": 6216,
            "Mar": 1994,
            "Apr": 0,
            "May": 0,
            "Jun": 0,
            "Jul": 0,
            "Aug": 0,
            "Sep": 0,
            "Oct": 0,
            "Nov": 0,
            "Dec": 0
        }
    }
}
```
Some reference to KLP codebase:

StoryVolumeView: https://github.com/klpdotorg/dubdubdub/blob/develop/apps/stories/api_views.py#L286
ILP(QGroupAnswersMetaAPIView): https://github.com/klpdotorg/ilp/blob/master/apps/assessments/api_views/answers/volume.py

## Questiongroup Institution mapping
### POST /api/v1/questiongroupinstitutionmap/    
** Parameters: **   
questiongroup_ids - Comma separated list of ids. If only one id is passed, don't add a trailing comma.     
institution_ids - Comma separated list of ids. If only one id is passed, don't add a trailing comma.     
boundary_ids - Comma separated list of ids. If only one id is passed, don't add a trailing comma.     

This endpoint is used to map assessments to institutions or boundaries. If only boundary ids are specified, the assessment is mapped to all institutions under that particular boundary. If institution ids are specified assessment is mapped to that particular institution. 

**Example:**    

     curl -X POST \
     http://localhost:8000/api/v1/questiongroupinstitutionmap/ \
     -H 'authorization: Token fff1b43cb79a75a82d674f79495173759f566ac2' \
     -H 'cache-control: no-cache' \
     -H 'content-type: multipart/form-data; boundary=----WebKitFormBoundary7MA4YWxkTrZu0gW' \
     -H 'postman-token: 9c2742c5-049b-81a6-2e76-74f94521099f' \
     -F 'institution_ids=44789,13449' \
     -F 'questiongroup_ids=21'

Result:

    {"count":2,"results":[{"questiongroup":21,"institution":44789,"status":"AC"},
    {"questiongroup":21,"institution":13449,"status":"AC"}]}

### POST /api/v1/questiongroupstudentgroupmap/    
This endpoint allows mapping an assessment to a studentgroup or studentgroups under specified institutions/boundaries.   

'/assessmentstudentgroupmap/'

-To create the mapping pass one or more comma separated boundary ids or institution ids, along with one or more assessment ids and student groups in a POST request
e.g.
```
/assessmentstudentgroupmap/?assessmentid=65,66&boundaryid=586&studentgroup=7
```


