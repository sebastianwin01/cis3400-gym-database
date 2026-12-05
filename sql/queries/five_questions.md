Five Questions:

1) How does peak gym usage break down?
    a) What days and times have the highest number of member visits?
    b) How many people of each age group attend morning/afternoon/evening?
2) Which membership plans are used most frequently by members?
3) How does gym usage break down by different categories?
    a) What age groups use the gym most regularly?
    b) How does membership break down by age group?
4) How does gym usage compare by location?
    a) Peak time of day morning/afternoon/evening?
5) How does monthly revenue compare by location?
    a) Also revenue by borough?

**Julianna, trying to restructure so they build on each other:**

1) How does peak gym usage break down by day and then morning/afternoon/evening?

2) How does gym usage compare by location?

3) How does gym usage break down by different categories like age?

4) Which membership plans are used most frequently by members?

5) How does monthly revenue compare by location?

**View:**

- View idea: Create a view that lets a manger see the member information and/or payments for their location only

**Trigger:**

- Trigger idea: Before inserting a check-in to gym_visits, check if today falls between that member's
    valid membership dates, if their membership is expired, block the visit and throw an error "Hello! It's time to renew your memberhship to access "Luxury Gym"!"

**Breaking down PPT:**

- We sought to use our data to find out more about how are members were putting their membership to use
- We had 5 main questions. And once we answered them we started combining questions, for example what was peak gym usage by age demographic...
    which we'll get to later

- When did people come to the gym? What do our logins look like per day?
- What time of day was most popular? Morning, evening, or night?
- Combining those two what was the morning/evening/night breakdown per day?
- Then redo all three for per separate location
- Looks like ___ was the busiest morning and ____ was the busiest evening!

- Looking more at our members, we next wanted to learn about our age demographic
- Gym usage by age

- We also wanted to learn which membership plans were most frequently used
- And how about plans per age demographic

- The last question we wanted to answer was the monthly revenue per location!
- As we expected...Manhattan brought in the most revenue...or something like that
