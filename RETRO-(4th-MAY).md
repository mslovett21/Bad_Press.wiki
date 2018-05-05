## Renat
### What worked well?
Input data into sqlite. Added some articles for candidates who didn't have articles. 

### What did not work well?
Input data into sqlite did not go well with some fields. Didn't have time to implement search bar.

### What actions can I take to improve our process going forward?
Implement the search bar functionality.

## Ricky
###  Worked well
Added fading note on candidate/issue article search. Added img folder to static, with test backgrounds. Fixed news-feed style. Styled candidate page (really just added grey header to data pieces) Fixed word cloud not taking variables with Patrycia.
###  Not so well
Added backgrounds, issues with taking away user focus. Will send some background images for us to play with.
### Improvements
Need to fix radial progress bar, does not with variables. Just fixed uneven containers in profile page; will push later.
Convert px styles to use vh and vw to standardize views across machines with different resolutions.

## Patrycja
### What worked well?
Renat and I were able to add data to database using ORMs.
### What did not work well?
Some models had to be changed. I couldn't satisfy one to one relationship while loading data and had to redesign our models. We used Sqlite because it is default for Django and there are plenty of tutorials. However, while importing data I got the database locked up due to too much data. Sqlite will not scale for our website. 
### What actions can I take to improve our process going forward?
Be more productive during class time. Ask for feedback from our teachers in residence. 

## Sarah
### What worked well?
I was able to get the popularity (# articles for the past year) for each candidate. I also cleaned the data, and got the top 20 words and their corresponding scores for each candidate.

### What did not work well?
I processed all the data by checking for null values, or if the candidate wasn't mentioned in the article. After this, there were some candidates without any articles. We need to re-run the scraper and/or do a more lax search for candidates in the articles.

### What actions can I take to improve our process going forward?
If I need a team member to help me with a task, I should ask them/update them asap.