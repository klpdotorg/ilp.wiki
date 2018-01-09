ILP supports rendering pages with custom branding for different states/partners through a combination of django settings.

To render templates correctly, ILP app needs the following in it's settings file -

```
ILP_STATE_ID = 'ka'

TEMPLATES = [
    {
        'BACKEND': 'django.template.backends.django.DjangoTemplates',
        'DIRS': ['templates/states/' + ILP_STATE_ID, 'templates'],
        'APP_DIRS': True,
        'OPTIONS': {
            'context_processors': [
                'django.template.context_processors.debug',
                'django.template.context_processors.request',
                'django.contrib.auth.context_processors.auth',
                'django.contrib.messages.context_processors.messages',
            ],
        },
    },
]
```

This will force the app to lookup templates in the default templates directory and the `ka` directory in `templates/states` folder that contains Karnataka state's header, footer and other related templates.

To change the pages and branding to, say Odisha state, change `ILP_STATE_ID` to `od` -
```
ILP_STATE_ID = 'od'
```

## Template directory setup
All the common html files are located in `ilp/tempaltes`. State specific files should go to `templates/states/<state-id>`. For example, Karnataka related html files can be put in `templates/states/ka`.

## The {% load state_variables %} template tag
If you load `state_variables` in any template, you will get a few site specific dynamic values in your template. For example, you can get the current site name by calling `{%get_state_value "long_form" %}`.

Other values you can get through the tag are -
```
'name'
'short_form'
'long_form'
'email'
'site_url'
'home_logo'
'header_logo'
'footer_logo'
```

Using `state_variables` help avoiding the need for creating different templates for simple differences like name, logo etc. For significant differences like an "About Us" page, it is recommended to create different html files and put them into respective folders in `templates/states`.

## Django views
If any python code inside the app views need to access the current site code, it can do so like -
```
from django.conf import settings
print settings.ILP_STATE_ID
```

## Javascript
All the AJAX requests originating from ILP will have a `state` parameter appended to it's data object. So in normal circumstances, one doesn't need to pass the state parameter explicitly. If a state parameter is passed explicitly, the frontend framework uses that instead of the current site/domain that ilp is using.

The current state code can be retrieved during runtime in javascript files using `window.klp.STATE_CODE`.

## Deployment
ILP is currently hosted in a single AWS EC2 server. To run different state sites like klp.org.in, olp.org.in etc from one code base (git repo), different gunicorn instances need to be launched with different `settings.py` files containing site specific template settings as listed above.

Nginx should be setup to act as a reverse proxy pointing domain names to their corresponding gunicorn instances.

### A short note on how data is separated at the DB level
All the data saved in ILP's db is tagged with a state value. All the clients that put data into the db via the ILP API needs to send a `state` parameter to distinguish data from different states.