# Promoting students from one academic year to next

During the month of June, a new academic year starts for Karnataka schools and hence the existing students need to be promoted to the next class.

ilp app has a few scripts to help this migration. All scripts need to be executed in the following order for the migration to work correctly.

## Promote pre-primary and primary classes

`python manage.py promote_pre 1819` - This will promote all pre-primary children to academic year 1819.

The primary classes need to be promoted one by one because they contain a lot more children than the pre-classes and hence it might overload the server. To promote a primary class, say 1st standard - 

`python manage.py promote_primary 1819 1`

The first argument is the target academic year and the second one is the class.

This process has to be repeated for classes upto 10. If you wish to run the script in background, you can do so by running `nohup python manage.py promote_primary 1819 ` 1>output 2>error &`

## Insert the new academic year for clasess 4 & 5 in assessments_surveytagclassmapping

```
insert into assessments_surveytagclassmapping (sg_name, academic_year_id, tag_id) values ('4', '1819', 'gka');
insert into assessments_surveytagclassmapping (sg_name, academic_year_id, tag_id) values ('5', '1819', 'gka');
```

## Copy IDs of schools that are going to conduct GKA program in the new academic year to assessments_surveytaginstitutionmapping

You can do a direct import to assessments_surveytaginstitutionmapping via sql/csv of list of schools. If the new year has same list of schools as any of the previous years, there is a management command to help this process. You can call it like this - 

`python manage.py copy_survey_tag_institution --tag=gka --source=1718 --target=1819`. You have to pass the surve tag, previous academic year and the new academic year values.

## Change the default academic year in Django settings file
Put `DEFAULT_ACADEMIC_YEAR = '1819'` in `ilp/settings/base.py`

## Change GKA dashboard filter boxes default year values
Inside `klp.init` function in `static/js/gka/dashboard.js`, change the following lines - 

```
$('#startDate').yearMonthSelect("init", {validYears: ['2016', '2017', '2018', '2019']});
        $('#endDate').yearMonthSelect("init", {validYears: ['2016', '2017', '2018', '2019']});
        $('#startDate').yearMonthSelect("setDate", moment("20180601", "YYYYMMDD"));
        $('#endDate').yearMonthSelect("setDate", moment("20190331", "YYYYMMDD"));
```

## Refresh the materialized views
Once you are in ilp root, run -
`psql -d ilp -U klp < imports/aggregates/refresh_materialized_views.sql`

Make sure that you are passing the correct Postgresql params above. If ilp db is running on a RDS instance, pass the host parameter as well. 

Also note that this process, refreshing the materialized views, can take more than 3 hours (as of June 2018).

## Restart ilp application
Depending on your setup, you need to restart the ilp process running in the server. On an Ubuntu box with gunicorn setup to run ilp, it would be something like -
`sudo systemctl restart ilp.service`