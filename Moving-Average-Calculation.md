Most of the times, even for very high moving average values, colors don't show up on the map.
It is because the moving average is high but due to lack of new data standard deviation is zero.
I checked the calculation it is correct. I will explain why the colours did not show up.
Both the location had only one report.
Now, to calculate standart deviation we calculate pre-moving average and moving average.
For example, for a report dated 7th Junly pre moving average is average from 1st July to 6th July.
And moving average is average from 2nd July to 7th July.
Now if we see our data - Chatam location's report(location id: 128, report id: 10) is dated 7th July and MA's report(location id: 5, report_id: 10) is dated 5th July.
So when you open the website on 7th July:
- Pre moving average of Chatam location is 0. And Moving average is 0.14 so standard deviation is 0.14
- While for MA pre moving and moving average both the same so standard deviation is zero.
If you see the website today:
- Pre moving and moving average for chatam is also going to be the same. So standard deviation is zero. So for the same location you will not see colours.

Then also, for debugging purpose I have included pre-moving average, moving-average and standard deviation in API. (It will work after I send the PR, and it is deployed)
After logging into the website you can open Network panel of Chrome console. Select the filter XHR and put species_filter into the search box.
You will see all the request going for our data.
Example: https://currents.herokuapp.com/species_filter?species=&state=Offshore+-+East+of+Chatham+and+Georges+Bank
[It will work only if you are logged in. API is not public]

I have written the tests in reference with the excel file you shared with me. It is giving same results as Excel sheet.
https://github.com/ajc113/currents/blob/master/spec/models/get_moving_average_spec.rb

Let me know if you want me to document this example in Wiki on our Github repo for future reference.