Welcome to the ClothesWeather wiki!

# My App Name
My app generates outfits based on the weather to allow for easier mornings.

## Audience
Men and female who rush out in the morning or feel lazy to check the weather every day could use this app. 

## Experience
A user opens the app, takes a picture of their item of clothing, choose which category it falls under (Sweater, jeans, shirts, shorts...etc), then click refresh to find an outfit. 

# Technical


## Models
Core Data to hold the data from the user 
`clothes: UIImage`
`color: UIColor`
`typeOfClothing: String`
`title: String`



## Views
-TableView to hold all the pictures
-VC for taking pic of clothes/ choosing category
-VC for refreshing the outfit
-VC for login page 


## Controllers
- Need a tableview to add new clothes, view controller for the login page, view controller for refresh button 


## Other
- Need weather API
​
# Weekly Milestone
## Week 4 - Usable Build
[List of tasks needed to be complete before you can start user testing]
- draw it all out
- set up the API
- being able to upload a picture (the table view)
- scroll to choose which category
- make those pictures go to the next page
​
## Week 5 - Finish Features
[List of tasks to complete the implementation of features]
- create login page
- refresh button
- fix any bugs
- creating another VC as the final view
​
## Week 6 - Polish
[List of tasks needed to polish and ship to the app store]
- polish the UI
- fix bugs
- ship it to app store
- [...]