# How to add/edit/delete users  
This functionality is only available for superusers/admins primarily for use by the TADA admin dashboard.    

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

### TO EDIT USERS:

PATCH/PUT to `/api/v1/tada/users` with partial or complete data about users.   

`{
            "first_name": "Firstname",
            "last_name": "Lastname"
        }`

Administrators will be able to edit any user and a logged in user will be able to edit his/her own profile.     

Status code 200 OK is returned on successful edit. 403 forbidden if user doesn't have permissions to edit. 401 Unauthorized if user is unauthenticated/anonymous.     

### To DELETE users    
DELETE to `/api/v1/tada/users`  

204 is returned on successful delete. No content is there in the response .   

### To LIST all users   
GET to `/api/v1/tada/users`      

`{'next': None, 'previous': None, 'count': 3, 'results': [OrderedDict([('id', 21002), ('is_active', True), ('is_staff', False), ('is_superuser', False), ('is_email_verified', False), ('is_mobile_verified', False), ('groups', <QuerySet [{'name': 'ilp_auth_user'}, {'name': 'ilp_konnect_user'}]>), ('last_login', None), ('email', 'shivananditagi68@gmail.com'), ('mobile_no', '9535552769'), ('mobile_no1', None), ('first_name', 'SHIVANAND'), ('last_name', None), ('dob', None), ('source', None), ('changed', '2018-03-20T10:57:00.749389+05:30'), ('created', None), ('opted_email', False), ('image', None), ('about', None), ('twitter_handle', None), ('fb_url', None), ('website', None), ('photos_url', None), ('youtube_url', None), ('user_type', 'VR'), ('user_permissions', [])]), OrderedDict([('id', 21110), ('is_active', True), ('is_staff', False), ('is_superuser', False), ('is_email_verified', False), ('is_mobile_verified', False), ('groups', <QuerySet [{'name': 'tada_deo'}]>), ('last_login', None), ('email', 'testdeo1@klp.org.in'), ('mobile_no', '5231234532'), ('mobile_no1', None), ('first_name', 'TADA'), ('last_name', 'DEO'), ('dob', None), ('source', None), ('changed', '2018-03-20T10:57:00.732754+05:30'), ('created', '2018-03-15T12:56:37.662000+05:30'), ('opted_email', False), ('image', None), ('about', None), ('twitter_handle', None), ('fb_url', None), ('website', None), ('photos_url', None), ('youtube_url', None), ('user_type', None), ('user_permissions', [])]), OrderedDict([('id', 21021), ('is_active', True), ('is_staff', False), ('is_superuser', False), ('is_email_verified', False), ('is_mobile_verified', False), ('groups', <QuerySet [{'name': 'ilp_auth_user'}, {'name': 'ilp_konnect_user'}]>), ('last_login', None), ('email', 'tnrajanayak@gmail.com'), ('mobile_no', '9686501242'), ('mobile_no1', None), ('first_name', 'RAJANAYAK'), ('last_name', None), ('dob', None), ('source', None), ('changed', '2018-03-20T10:57:00.742230+05:30'), ('created', None), ('opted_email', False), ('image', None), ('about', None), ('twitter_handle', None), ('fb_url', None), ('website', None), ('photos_url', None), ('youtube_url', None), ('user_type', 'VR'), ('user_permissions', [])])]}`

### TO VIEW PROFILE:    

GET to `/api/v1/users/profile`

JSON will look similar to below (this is python DICT):    
`{'next': None, 'previous': None, 'count': 3, 'results': [OrderedDict([('id', 21002), ('is_active', True), ('is_staff', False), ('is_superuser', False), ('is_email_verified', False), ('is_mobile_verified', False), ('groups', <QuerySet [{'name': 'ilp_auth_user'}, {'name': 'ilp_konnect_user'}]>), ('last_login', None), ('email', 'shivananditagi68@gmail.com'), ('mobile_no', '9535552769'), ('mobile_no1', None), ('first_name', 'SHIVANAND'), ('last_name', None), ('dob', None), ('source', None), ('changed', '2018-03-20T10:57:00.749389+05:30'), ('created', None), ('opted_email', False), ('image', None), ('about', None), ('twitter_handle', None), ('fb_url', None), ('website', None), ('photos_url', None), ('youtube_url', None), ('user_type', 'VR'), ('user_permissions', [])]), OrderedDict([('id', 21110), ('is_active', True), ('is_staff', False), ('is_superuser', False), ('is_email_verified', False), ('is_mobile_verified', False), ('groups', <QuerySet [{'name': 'tada_deo'}]>), ('last_login', None), ('email', 'testdeo1@klp.org.in'), ('mobile_no', '5231234532'), ('mobile_no1', None), ('first_name', 'TADA'), ('last_name', 'DEO'), ('dob', None), ('source', None), ('changed', '2018-03-20T10:57:00.732754+05:30'), ('created', '2018-03-15T12:56:37.662000+05:30'), ('opted_email', False), ('image', None), ('about', None), ('twitter_handle', None), ('fb_url', None), ('website', None), ('photos_url', None), ('youtube_url', None), ('user_type', None), ('user_permissions', [])]), OrderedDict([('id', 21021), ('is_active', True), ('is_staff', False), ('is_superuser', False), ('is_email_verified', False), ('is_mobile_verified', False), ('groups', <QuerySet [{'name': 'ilp_auth_user'}, {'name': 'ilp_konnect_user'}]>), ('last_login', None), ('email', 'tnrajanayak@gmail.com'), ('mobile_no', '9686501242'), ('mobile_no1', None), ('first_name', 'RAJANAYAK'), ('last_name', None), ('dob', None), ('source', None), ('changed', '2018-03-20T10:57:00.742230+05:30'), ('created', None), ('opted_email', False), ('image', None), ('about', None), ('twitter_handle', None), ('fb_url', None), ('website', None), ('photos_url', None), ('youtube_url', None), ('user_type', 'VR'), ('user_permissions', [])])]}`    

