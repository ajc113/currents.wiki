This page explains how the moving average is calculated and rendered on the map.

Current considers the moving average and standard deviation of the moving averages of the reports to render the data on the map.

Moving average means average of the average.
For example, one week's moving average of the data of the day 8, is the average of the average of day 2 to day 8.
Pre moving average is calculated on the basis of the data of the previous eight days i.e. day 1 to day 7 for one week's pre moving average.

Current renders color on the map on the basis of the standard deviation of the reports.
Standard deviation is calculated by the substraction of the pre moving average from the moving average.

If the standard deviation is greater then 1 - color is #FF3E38
If the standard deviation is less than one and more than zero - color is #C1AF6A
For values zero or less - the color is #4562A8

Most of the times in the development or testing environment, even for very high moving average values, colors don't show up on the map.
It is because the moving average is high but due to lack of new data standard deviation is zero. If no new report is added on the day a user is visiting the map, the standart deviation will be zero.

The tests are written in reference with the excel file in the root folder of the repo which can help understand the concept better.
https://github.com/ajc113/currents/blob/master/spec/models/get_moving_average_spec.rb
