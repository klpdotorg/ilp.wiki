# How to add/edit/delete users  
This functionality is only available for superusers/admins primarily for use by the TADA admin dashboard.    

### LOGIN:     
POST to `/api/v1/tada/users/login` with username and password. username will be the mobile_no/email. 200 OK is returned for successful logins.    

### To Create users:    
POST to `/api/v1/tada/users/` (Sample JSON provided below). `mobile_no`, `password` are mandatory. `mobile_no` must be unique. `email`, if provided, needs to be unique. All other fields are optional. If no `groups` field is provided, users will be added automatically to the `ilp_konnect_user`, `ilp_auth_user` and `tada_deo` roles.    
    
**Sample POST data:    **
`{
                "email": "tadadeo1@klp.org.in",
                "mobile_no": "5555533321",
                "password": "sametime",
                "first_name": "Tada",
                "last_name": "DEO",
                "groups": ["tada_deo"],
            }`  

**Response:**    
200 OK - if user is created properly.
403 Forbidden - if user issuing the call is not allowed to create users.      
401 Unauthorized - if user issuing the call is not authenticated at all. Even if user is authenticated, he/she has to have the right permissions to create users.    
`{'id': 21113, 'groups': <QuerySet [{'name': 'tada_deo'}]>, 'last_login': None, 'email': 'tadadeo1@klp.org.in', 'mobile_no': '5555533321', 'mobile_no1': None, 'first_name': 'Tada', 'last_name': 'DEO', 'is_active': True, 'is_staff': False, 'is_superuser': False, 'sms_verification_pin': None, 'is_mobile_verified': False, 'dob': None, 'source': None, 'changed': '2018-03-20T10:31:05.516840+05:30', 'created': '2018-03-20T10:31:05.491077+05:30', 'opted_email': False, 'image': None, 'about': None, 'twitter_handle': None, 'fb_url': None, 'website': None, 'photos_url': None, 'youtube_url': None, 'user_type': None, 'user_permissions': []}`    

### To view user details for a particular user id
GET `/api/v1/tada/users/<userid>/`

### TO EDIT USERS:

PATCH/PUT to `/api/v1/tada/users/<userid>/` with partial or complete data about users.   

`{
            "first_name": "Firstname",
            "last_name": "Lastname"
        }`

Administrators will be able to edit any user and a logged in user will be able to edit his/her own profile.     

Status code 200 OK is returned on successful edit. 403 forbidden if user doesn't have permissions to edit. 401 Unauthorized if user is unauthenticated/anonymous.     

### To DELETE users    
DELETE to `/api/v1/tada/users/<userid>/`  

204 is returned on successful delete. No content is there in the response .   

### To LIST all users   
GET to `/api/v1/tada/users`      

`{
    "next": "http://localhost:8000/api/v1/tada/users/?page=2",
    "previous": null,
    "count": 18482,
    "results": [
        {
            "id": xxx,
            "is_active": true,
            "is_staff": false,
            "is_superuser": false,
            "is_email_verified": true,
            "is_mobile_verified": false,
            "groups": [
                "ilp_auth_user",
                "ilp_konnect_user"
            ],
            "last_login": "2014-10-10T12:31:59.950024+05:30",
            "email": "yrdy@gmail.com",
            "mobile_no": "32342342344",
            "mobile_no1": null,
            "first_name": "Suma",
            "last_name": "CN",
            "dob": null,
            "source": null,
            "changed": "2014-10-10T12:33:22.585294+05:30",
            "created": "2014-10-10T12:31:58.625452+05:30",
            "opted_email": false,
            "image": null,
            "about": "",
            "twitter_handle": "",
            "fb_url": "",
            "website": "",
            "photos_url": "",
            "youtube_url": "",
            "user_type": null,
            "user_permissions": []
        },
        {
           "more user data...."
         }  
    ]
}`

### TO VIEW PROFILE:    

GET to `/api/v1/users/profile`

JSON will look this this:    
`{
    "id": 21078,
    "is_active": true,
    "is_staff": true,
    "is_superuser": true,
    "is_email_verified": false,
    "is_mobile_verified": false,
    "groups": [
        "tada_admin"
    ],
    "last_login": null,
    "email": "superuser1@klp.org.in",
    "mobile_no": "3333322222",
    "mobile_no1": null,
    "first_name": "",
    "last_name": null,
    "dob": null,
    "source": null,
    "changed": "2018-03-08T10:26:31.091885+05:30",
    "created": "2018-03-08T10:26:30.727228+05:30",
    "opted_email": false,
    "image": null,
    "about": null,
    "twitter_handle": null,
    "fb_url": null,
    "website": null,
    "photos_url": null,
    "youtube_url": null,
    "user_type": null,
    "user_permissions": []
}`    

