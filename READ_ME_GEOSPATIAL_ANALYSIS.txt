-----------------------------------------USAGE-------------------------------------------------------------
1- Start from the "SETUP" section & run until "FOR ALL APPLICANTS - GEOCODING STEP" to avoid using GoogleAPI.

2- Skip "Geocoding with Google Geocoding API" part and run until "Visualisation by using Geocoded JSON via Google API".
   a- At the 'Geocoding with Nominatum - Totally Free but limited support for addresses' section, 'USER_AGENT = ...' please write a project name and valid email adress (email in paranthesis). 
   b- The geocoding step takes 3-4 hours but can be interrupted & continued later.

3- Skip "Visualisation by using Geocoded JSON via Google API" and contine from "Visualisation by using Geocoded JSON via Nominatum".
   a- It takes 30 seconds to 1 minute to load the widgets and the map. 
   b- When it completes, click "Update map" to call map. Feel free to select/unselect options. 

4- Click the 'Update map' button. 
   a- This button both loads the map first time and also updates it after making any changes in the selections on the widgets (Fields and UP Status).

5- The subsequent cell describes & plots asymptotic increase function. 
   a- It was used to arrange the radii of the bubbles in the map.
   b- It provides an increasing radius proportional with patent counts. But, it also prevents the abrupt growth of bubbles' sizes.

6- Most of the time, there are overlapsing bubbles for different technology fields and the largest one may prevent reading of the smaller ones. 
   a- Unfortunately, this issue can't be solved now. 
   b- The best workaround is to deselecting the related tech field and getting the info for the smaller bubbles.

7- Please keep in mind that the data is drawn from the PATSTAT, then it is preprocessed for having better applicant names and addresses, and finally it is geocoded via Nominatum which is open-source and is contributed by users. 
   a- Therefore, 100% accuracy of the map is not guaranteered.