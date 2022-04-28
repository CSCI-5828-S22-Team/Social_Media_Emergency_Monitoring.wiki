## **Data Acquisition Tests** 
test locations: `tests/*module_type*`
to run: `python3 run_tests.py`

Among other things, these tests use a mock Twitter API response, without making a true call to the API due to the need to keep our API keys private as well as our number of API calls to a minimum (as to not exceed the bounds of our free academic account).

The tests check that data can be accessed, is formatted correctly, contains the correct fields, is the correct and expected length, and can be fed without errors to the EDA functions which will be accepting this information in order for further processing. 

Here is a copy of the expeced output from the data acquisition tests:
![Example test output](https://github.com/CSCI-5828-S22-Team/Social_Media_Emergency_Monitoring/blob/main/images/test_out.png)

Tests were integrated with Github Actions so that every time code is pushed to our repo, the tests will run. 

If tests run successfully, the updated build is then pushed to Heroku, thus we have both continuously integrated testing and deployment.