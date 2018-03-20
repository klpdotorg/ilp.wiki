# How to add/edit/delete users  
This functionality is only available for superusers/admins primarily for use by the TADA admin dashboard.    

### To Create users:    
POST to `/api/v1/tada/users/` with JSON as follows:   
`{
                "email": "tadadeo1@klp.org.in",
                "mobile_no": "5555533321",
                "password": "sametime",
                "first_name": "Tada",
                "last_name": "DEO",
                "groups": ["tada_deo"],
            }`