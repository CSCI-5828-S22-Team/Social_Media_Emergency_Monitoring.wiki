## **Data Acquisition Tests** 
test locations: `tests/data_acquisition`
to run: `python3 run_tests.py`

These tests use a mock Twitter API response, without making a true call to the API due to the need to keep our API keys private as well as our number of API calls to a minimum (as to not exceed the bounds of our free academic account).

The tests check that the mock data can be accessed, is formatted correctly, contains the correct fields, is the correct and expected length, and can be fed without errors to the EDA functions which will be accepting this information in order for further processing. 

Here is a copy of the expeced output from the data acquisition tests:
![Example test output](https://github.com/CSCI-5828-S22-Team/Social_Media_Emergency_Monitoring/blob/main/images/test_out.png)

We hope to have these tests automated with GitHub Actions for the next iteration cycle of the application.