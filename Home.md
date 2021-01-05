# Data visualization system
This desktop application visualizes Google Play datas by using Unity game engine. For scraping datas from Kaggle we need an API, ‌so we used Django Rest Framework to implement that. Dataset has been categorized in beck-end and API sends them to front-end. In the 3D diagram, spheres represent records of our database (applications on Google play), by clicking on each of them, you can see more details.
## How it works?
_Here's the deployment diagram of our system that shows you how our data visualization system works._

![](https://github.com/gha7all/SWE_images/blob/master/img.png)

# Features
* 3D diagram
* visualizing the most popular categories
* showing details of each sphere of the 3D diagram

# Technologies used
* Unity game engine
* DRF(Django Rest Framework)

The visualization methods are implemented in the front-end. Back-end just reads the database and sends datas to front-end by using an API.
# Who is it for?
* Application developers who want to know more about Google Play dataset
* Analysts
# API
**API domain:**
[mehranehjafari.ir](https://mehranehjafari.ir)
## API Paths:
1. **/api/post** ([mehranehjafari.ir/api/post](https://mehranehjafari.ir/api/post))
Method: POST
Data Format: JSON

Post Data Sample = `{
        “application_name”: ““,
        “category_the_app_belongs”: ““,
        “overall_user_rating_of_the_app”: ““,
        “number_of_user_reviews_for_the_app”: ““,
        “size_of_the_app”: ““,
        “number_of_user_downloads_installs_for_the_app”: ““,
        “paid_or_free”: ““,
        “price_of_the_app”: ““,
        “age_group_the_app_is_targeted_at_children_mature_adult”: ““,
        “an_app_can_belong_to_multiple_genres”: ““,
    }`

Post data to database using POST Method with provided data.
If you request POST successfully you will receive a HTTP_200_OK response with a JSON like the example below:
`{“data“:“App Name“}`

2. **/api/get** ([mehranehjafari.ir/api/get](https://mehranehjafari.ir/api/get))
Method: GET
Data Format: JSON

_Optional header:_
_if you want to get a result as JSON, you should pass the parameter below inside of your GET request:_

_format=json ( [mehranehjafari.ir/api/get?format=json](https://mehranehjafari.ir/api/get?format=json) )_

This method will return all existing records in database in the provided format:

`{“APP Name”:[“ Category”:” Category”, “OverallUserRating”:” OverallUserRating”, “NumberOfUsersReviews”:” NumberOfUsersReviews”, “Size”:” Size”, “NumberOfUserDownloads”:” NumberOfUserDownloads”, “PaidOrFree”:” PaidOrFree”, “Price”:” Price”, “AgeGroup”:” AgeGroup”, “Genres”:” Genres”]}`

3. **/api/get_by_download** [(mehranehjafari.ir/api/get_by_download )](https://mehranehjafari.ir/api/get_by_download ))

Method: GET
Data Format: JSON

_Optional header:
if you want to get the result as JSON, you should pass the parameter below inside of your GET request.
Header data:
Number = Set how many apps you want to get as a result
Sample:_
_[mehranehjafari.ir/api/get_by_download?number=1&format=json](https://mehranehjafari.ir/api/get_by_download?number=1&format=json)
This request will respond to you with only a single app data._

