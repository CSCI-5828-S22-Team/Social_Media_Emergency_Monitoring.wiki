In order to manage user stories and the smaller associated tasks, we are maintaining [Pivotal Tracker](https://www.pivotaltracker.com/n/projects/2557033) (Though currently we are past their free trial limit and cannot update this site). You can also see which tasks are complete, in progress, or completed [here](https://github.com/CSCI-5828-S22-Team/Social_Media_Emergency_Monitoring/wiki/Progress-Tracking). To ensure these tasks are completed on time, we have also set up an [Asana Project](https://app.asana.com/0/1202052999895037/overview). You can join our Asana project to follow our progress [here](https://app.asana.com/share/colorado/emergency-alerting-system/221372384534556/cb3741b01edb6f51336fab7d8fd7306f).

Our burndown chart for this week:
![image](https://github.com/CSCI-5828-S22-Team/Social_Media_Emergency_Monitoring/blob/main/images/tracking_week.png)

To summarize the working state of our prototype, along with the recent progress made, generally all pieces of our system work independently but still need to be integrated into a single steam-lined application.

The EDA model and NLP work is being fine-tuned. Much of the exploratory analysis here has been completed (NLP analysis based on word counts, parts of speech, etc. and time series analysis based on tweet frequency, etc.) Still to come is the final binary decision of "emergency" vs "no emergency".

![Time series](https://github.com/CSCI-5828-S22-Team/Social_Media_Emergency_Monitoring/blob/main/images/time_series.png)
![Frequency](https://github.com/CSCI-5828-S22-Team/Social_Media_Emergency_Monitoring/blob/main/images/time_series.png)

The data acquisition has been largely completed. Currently, our application is registered with a Twitter developer account and is able to pull 1,000,000 tweets/month (but no more than 15,000/15 minutes) in accordance with their free academic accounts. Data acquisition is flexible and able to accommodate any learning with ML or NLP which may be introduced at later stages, if time permits. Data acquisition is done with the Twitter API, but a mock API call response and test functions are present in `tests/data_acquisition` and can be run with the `python3 run_tests.py` command.

![Tweepy Twitter API call response](https://github.com/CSCI-5828-S22-Team/Social_Media_Emergency_Monitoring/blob/main/images/tweepy.png)

The front-end system has largely been built with python/Flask, though still needs to be persistently hosted on a platform (This is a key task we have scheduled to implement next week). However, the new user sign up feature is not yet completed, though we are actively working on it presently.

![Front-end](https://github.com/CSCI-5828-S22-Team/Social_Media_Emergency_Monitoring/blob/main/images/Front_End_website.png)

The back-end system has not yet been finalized, and is listed for completion during our next cycle of tasks. However, we have created our database, which communicated with our front-end system and allows for dynamic acquisition of stored information.

To read more about our tests, please refer to the `README.md` located in the `tests` directory of our repo [here](https://github.com/CSCI-5828-S22-Team/Social_Media_Emergency_Monitoring/tree/main/tests). Or our `Tests` wiki page [here](https://github.com/CSCI-5828-S22-Team/Social_Media_Emergency_Monitoring/wiki/Tests), which will be updated as more tests become available in the coming weeks. Next week we hope to add tests to our front-end system, but we are holding off posting those to Github until our application is persistently hosted.

![Example test output](https://github.com/CSCI-5828-S22-Team/Social_Media_Emergency_Monitoring/blob/main/images/test_out.png)
