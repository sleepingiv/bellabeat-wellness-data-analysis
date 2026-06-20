# Bellabeat Wellness Technology Data Analysis
## Business Task
Analyze smart device usage data to gain insight into how consumers use non-Bellabeat smart devices (Fitbit), and apply these insights to guide marketing and product strategy for the Bellabeat "Time" wellness watch.
## Tools & Methodologies
Python (Pandas, Matplotlib, Seaborn): Used for data aggregation, merging, and visualization.
Data Merging: Performed LEFT JOINs on daily activity and sleep datasets to correlate physical exertion with resting metrics.
## Data Limitations Addressed
The analysis addresses the limitations of the public Mobius dataset, notably the small sample size (33 users) and the lack of demographic data (gender/age), establishing these findings as broad behavioral trends rather than exact target-audience metrics.
## Key Visualizations & Insights
### Sedentary Lifestyle: Users spend 81% of their day completely inactive.

![](images/chart1_sedentary_donut.png)

### Activity vs. Sleep: Strong negative correlation between sedentary minutes and sleep duration.

![](images/chart2_steps_vs_calories.png)

### Weekend Behavior: Sundays show the lowest physical activity but the highest average sleep.

![](images/chart3_steps_by_day.png)
## Strategic Recommendations
1. "Gentle Nudge" Notifications: Trigger empowering, positive vibration alerts on the Time watch after 90 minutes of inactivity.
2. "Self-Care Sunday" Campaign: Position the watch as a recovery and sleep-tracking tool rather than just a fitness tracker.
3. Dynamic Micro-Goals: Replace rigid 10,000-step goals with AI-driven, achievable daily micro-goals to reduce user churn.
