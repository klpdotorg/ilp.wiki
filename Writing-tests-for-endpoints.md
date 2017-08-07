* [Running Tests](#how-to-run-tests)
* [Writing tests for endpoints](#writing-tests-for-endpoints)
* * [Where the code lies](#where-the-code-lies)
* * [How to create fixtures](#how-to-create-fixtures)
* * [Testing with materialized views](#handling-materialized-views)
* [Writing your first test](#writing-tests)

# How to run tests

To test a particular app, under the virtual environment, type:

      ./manage.py test <app name>

For example, to run all tests for the **boundary endpoint**, type:

      ./manage.py test boundary --keepdb

If there are any failures in the console, that's a RED FLAG!

# Writing Tests for Endpoints

Most of the tests for the endpoints are not true "unit tests". Instead, they are more of a hybrid of integration-unit tests. It is easier to test ILP with actual production data because there are so many tables, materialized views and inter-dependencies. We use test fixtures to setup data for our tests.

## Where the code lies

Under apps, there's a "tests" folder. In this folder, there's a base `IlpTestCase` defined in the test_case.py class. This base class loads fixtures once per TestCase making tests run faster.<em> **This should be sub-classed everywhere for efficient running of tests and loading fixtures** </em> 

Each app has its own test_*.py file. To test API endpoints, name the file test_api.py. 

`Example: apps/boundary/test_api.py`

Test fixtures data is checked in under `apps/tests/test-fixtures`. Please read on below for more info on fixtures. Any new fixture that's created should be checked into this folder with an appropriate name.

## How to create fixtures

The approach that has been taken so far is to dump data from each app using the `dumpdata` command and then load them as fixtures using `loaddata`. 

    Example: dumpdata boundary --indent 4 > test_boundary.json

We really only want these fixtures to be loaded once and not torn down every time a test finishes. This is done via Django's `setUpTestData` method under `/apps/tests/test_case.py`:

    @classmethod
    def setUpTestData(self):
        #Load fixtures
        print ("loading fixtures")
        call_command('loaddata', 'apps/tests/fixtures/common', verbosity=0)
        call_command('loaddata', 'apps/tests/fixtures/test_boundary', verbosity=0)

So, if a new fixture file has to be loaded here, just add another call_command line to the above and check-in the fixture file under `apps/tests/fixtures`

## Handling materialized views

ILP will rely on a lot of materialized views for queries and hence, the test infra should mirror this. The approach taken is to create a django-admin management command that will run custom SQL to create the materialized views. This django-admin command is invoked from the setUpTestData method in IlpTestCase.

The django-admin command is called `run_materialized_view` and resides under `apps/common/management/commands`. This file invokes a script inside the `imports/aggregates` folder to create materialized views.

To test the django-admin command outside of tests, try:

    python manage.py run_materialized_view

This should attempt drop/re-creation of materialized views

## Writing tests

1. Under your app, create a test_api.py file
2. Import `common.test_case.IlpTestCase`
3. Subclass IlpTestCase
4. Load your fixtures by modifying `setUpTestData` in `IlpTestCase`. See [How to create fixtures](#how-to-create-fixtures) for more info on creating fixtures.
5. Now write your tests and see them fly!

Please check out a sample under `apps/boundary/test_api.py`. Other tests can follow a similar pattern.




## Where the code lies

Under each apps, there is a "tests" folder (if not try to split tests.py file). This tests folder contains test_fixtures/ and test_*.py (can split up if needed).

## How to create fixtures.

You can use [https://github.com/davedash/django-fixture-magic](django-fixture-magic) to create fixtures, so you don't need to dump all the data instead you can specify PK of the model and get a dump of that particular object and its related data alone.

- Add up `django-fixtures` to INSTALLED_APPS.
- `python manage.py dump_object APP.MODEL PK1 PK2 PK3 ... > test_fixtures/new_fixture.json`
- You can load up the fixtures in your test like 
  `call_command('loaddata', 'apps/schools/tests/test_fixtures/institution')` in your testcases.
- if needed you can create a `meta.py` file inside `test_fixtures/` and store infos about the fixtures, so that you can compare the details in your test cases.
- to run materialized_view. you can use `call_command('run_materialized_view')` (common/management/commands/run_mat_view.py).

Sample setUpTestData() looks like this:
```
    @classmethod
    def setUpTestData(cls):
        call_command('loaddata',
                     'apps/schools/tests/test_fixtures/institution')
        call_command('run_materialized_view')
```