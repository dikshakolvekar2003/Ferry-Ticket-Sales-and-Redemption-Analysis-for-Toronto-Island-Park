# Ferry-Ticket-Sales-and-Redemption-Analysis-for-Toronto-Island-Park
Project 3 of my Data Analytics internship at Unified Mentor.

## About the project

The ferries from the Jack Layton Ferry Terminal to Centre Island, Hanlan's Point and Ward's Island record the tickets sold and the tickets redeemed (used) every 15 minutes. But this data was not analysed, so it was difficult to say when the ferries are busy, how many tickets are bought compared to the tickets used, and how the demand changes with the season.

In this project I used the data to find:

- the peak and off-peak demand periods,
- the net passenger movement (tickets sold minus tickets redeemed),
- the differences by hour, day, month, season and year.

## Dataset

- One CSV file with 261,538 rows, from 1 May 2015 to 21 December 2025.
- Columns:iD, Timestamp (the 15-minute slot), Redemption Count (tickets used) and Sales Count (tickets bought).
- Total tickets sold: 12,972,051. Total tickets redeemed: 12,785,293.

## Tools used

- Power Query for cleaning and for creating the Timeline table
- Power BI Desktop for the DAX measures and the dashboard

## What I did

1. **Loaded and sorted the data.** The timestamps were converted to date and time, and the rows were sorted from oldest to newest.
2. **Checked and cleaned the data.** No missing values, no duplicates and no negative counts. The file only has the 15-minute slots with some activity (261,538 of 373,189 possible slots). I made a separate Timeline table with every slot and counted the empty slots as zero tickets.
3. **Created the new columns.** Hour, date, year, month, day name, weekday or weekend, season and peak period.
4. **Studied the demand** by hour, day, month, season and year, with the rolling averages (1 hour and 4 hours).

Where the groups have different numbers of days (months, days, seasons), I used the average tickets per day, so that the comparison is fair.

## Key findings

- **The busiest time is the middle of the day.** The four hours from 11:00 to 14:59 bring in about 43% of all the tickets, and the peak hour is 12:00.
- **The demand is very seasonal.** A summer day sells about 17 times more tickets than a winter day. The Off-Season Utilization Index is about 19.5.
- **The weekend is busier in summer only.** Saturday and Sunday sell about 1.7 times more than a weekday in summer, but there is almost no difference in winter.
- **Sales and redemptions are balanced overall.** 98.6% of the tickets sold were redeemed. More tickets are sold than used in the evening and early morning, and more are used from 10:00 to 18:00.
- **Some years are unusual.** 2017 and 2020 are far below the other years, and 2015 and 2025 are partial years.

## Recommendations

- Put the most sailings and staff from 11:00 to 14:59 in summer.
- Add extra capacity on Saturdays and Sundays from June to August.
- Keep a small, steady service in winter and reduce the late evening and night service outside summer.
- Try to spread the demand in the peak hours.
- Check the very high slots and the unusual years with the data owner.

## Limitations

- The empty slots were counted as zero tickets, which is my assumption.
- 133 very high slots could not be confirmed as real.
- 2015 and 2025 are partial years, and the reasons for the low 2017 and 2020 are not in the data.
- The file counts tickets, not people, and it has no information about the boats, the weather or the staff.

**Dashboard file:** download the Power BI file below and open it with Power BI Desktop.

[Download the Power BI file](https://github.com/dikshakolvekar2003/Ferry-Ticket-Sales-and-Redemption-Analysis-for-Toronto-Island-Park/raw/main/Ferry%20Ticket%20Sales%20and%20Redemption%20Analysis%20for%20Toronto%20Island%20Park.pbix)
