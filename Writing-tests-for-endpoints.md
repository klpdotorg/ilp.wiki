[How to run tests](https://github.com/klpdotorg/ilp/wiki/Writing-tests-for-endpoints#how-to-run-tests)
[Writing tests for endpoints](https://github.com/klpdotorg/ilp/wiki/Writing-tests-for-endpoints#writing-tests-for-endpoints)- Where the code lies
- [How to create fixtures](#how-to-create-fixtures)
- Writing an actual test

# How to run tests

To test a particular app, under the virtual environment, type:

      ./manage.py test <app name>

For example, to run all tests for the **boundary endpoint**, type:

      ./manage.py test boundary

If there are any failures in the console, that's a RED FLAG!

# Writing Tests for Endpoints

## Where the code lies

Under apps, there's a "tests" folder. In this folder, there's a base `IlpTestCase` defined in the test_case.py class. This base class loads fixtures once per TestCase making tests run faster.<em> **This should be sub-classed everywhere for efficient running of tests and loading fixtures** </em> 

Test fixtures data is checked in under `apps/tests/fixtures`. Please read on below for more info on fixtures. Any new fixture that's created should be checked into this folder with an appropriate name.


## How to create fixtures

Most of the tests for the endpoints are not true "unit tests". Instead, they are more of a hybrid of integration-unit tests. It is easier to test ILP with actual production data because there are so many tables and inter-dependencies. The approach that has been taken so far is to dump data using the `dumpdata` command and then load them as fixtures using `loaddata`.We really only want these fixtures to be loaded once and not torn down every time a test finishes. This is done via Django's `setUpTestData` method under `/apps/tests/test_case.py`:

    @classmethod
    def setUpTestData(self):
        #Load fixtures
        print ("loading fixtures")
        call_command('loaddata', 'apps/tests/fixtures/common', verbosity=0)
        call_command('loaddata', 'apps/tests/fixtures/test_boundary', verbosity=0)

So, if a new fixture file has to be loaded here, just add another call_command line to the above and check-in the fixture file under `apps/tests/fixtures`

## Writing tests

1. Under your app, create a test_api.py file
2. Import `common.test_case.IlpTestCase`
3. Subclass IlpTestCase
4. Load your fixtures by modifying `setUpTestData` in `IlpTestCase`. See above sections for more info on creating fixtures.
5. Now write your tests and see them fly!

Please check out a sample under `apps/boundary/test_api.py`. Other tests can follow a similar pattern.