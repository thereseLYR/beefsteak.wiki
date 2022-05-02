## Technical Review

#### 1) What went well? Please share a link to the specific code.    
- Charting - managed to abstract functions to 'clean up' data retrieved from SQL query to make it more suitable to feed into chart's data array
- Not having to pay for SVGs from a logo generator :D (I essentially just inspected the generator page and copied the SVG element)
- Routes generally don't have very long params, which I felt was better for myself at least - each route has a very clear action without having to rely on params to sort it out)

#### 2) What were the biggest challenges you faced? Please share a link to the specific code.  
- Charting - actual SQL queries are quite repetitive and could have probably been  generated using a function.
- Seeding data - because charting was very dependent on timestamps, I basically 'seeded' data by running the app myself, because a fixed data seed would eventually not appear in the user charting after a week

#### 3) What would you do differently next time?
- Sequelize might actually come in super handy for this kind of long repetitive charting query, if i can figure out how to execute it
- Better user design (currently 100% vanilla Bootstrap, and it shows)
- Start feature development earlier - certain functions (e.g. group task assignment) were cut from the demo version because of time constraints

***

## Process Review

#### 1) What went well?
- Nothing broke (obviously) during the demo :V

#### 2) What were the biggest challenges you faced?
- Unclear feature prioritization - I tried to work on charting and grouping concurrently at first, which did not turn out very well
- The base level of the app took too long to complete as I had gotten stuck on timers (e.g. how to render time display locally while keeping server-side rendering for most components)

 #### 3) What would you do differently next time?
- Create fallback plans for feature development - if feature X takes too much time to complete, adopt feature Y instead
- Ask for help and feedback sooner lmao. Too much time was spent on the base version of the app, and not all features were fleshed out in time for the demo as a result.