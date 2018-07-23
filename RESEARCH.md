<b><pre>Name: Ashutosh Ghildiyal
Course: CS 5610-4550: WebDev Summer 2 2018
Document: Project Proposal</pre></b>





* _**Rev-Socia: A review forum.**_ 

* _**50-Words: Summarize news articles resulting in a concise brief read.**_
 
* _**Easy-Money: An ad promoting network.**_
 
# Rev-Socia:

### Problem Statement:
Rev-Socia is a social platform for reviewers. The platform will have reviews about 
movies, products, automobiles, books, restaurants, hotels, food etc. This data will be
fetched using apis from yelp, amazon and google. A product can have different reviews 
fetched from different sources.
Rev-socia can also be used by a user to get a review of his own personal work. Suppose 
you are a chef and you want to get reviews on how to improve your recipe for “Palak 
Paneer”. 

You can search for reviewers on Rev-Socia and can select the reviewer (or reviewer) 
from the list once you are satisfied with their profile. If the reviewer accepts your offer,
some points will be transferred from your account to reviewer’s account. It will make use
of points as a way of reward for reviewing somebody’s work.


### Target Audience:
Anyone interested in reading or writing reviews - Students,Chefs,Poets,Columnist etc.

Prerequisite: Ability to read and write English.

### Solution Proposal:
#### Key Functions:
Every user can act both as a reviewee and as a reviewer. He can earn points if someone selects him as a reviewer and he can further use these points to get his work reviewed. These points can also be converted to cash once they reach a certain value.

There will be a rank associated with every reviewer. A reviewer can have multiple ranks if he has proficiency in more than one skill. For example, user ‘A’ may hold rank 1 in reviewing articles related to ‘sports’ but may rank 10 on reviewing articles related to ‘fashion’. 

The rank associated with a user improves:

If he receives a positive feedback from the reviewee. 
* The meta* review he receives on his review is positive.
* Higher the rank of the user, higher will be the chance of him getting selected as a Reviewer.

A user can even post his work and reviewers can post their feedbacks there. Reviewers will not be reimbursed in this case. However if they receive a positive feedback from the reviewee their rank will improve.


#### Key Features:
In order to maintain the authenticity of the reviews, users will be asked to sign-up with their existing social network account or to provide some sort of payment details.

At the time of sign up, user will be asked the fields in which he is interested as well as his proficiency level in those fields like art, culinary, literature, science, computers etc.

Location-Based-Functionality: The user will be asked for his location at the time of his sign-up and whenever he searches for services like restaurant, hotels etc.

Users will have the option to submit a text review or star-based rating or both if possible. Users will have to follow a rubric** when they are reviewing someone’s work (for which they are paid in terms of points).


* meta review: A review of someone else’s review. It is a measure of how efficient/helpful was the original 
review.

** rubric: A guideline on how the review should be done (what topics they have to cover in the review).

### Datasource(s):
* https://www.yelp.com/fusion (Yelp Fusion API)

* https://developer.walmartlabs.com/docs/read/Reviews_Api (Walmart Reviews API)

* https://www.programmableweb.com/api/usa-today-movie-reviews (USA -Today-Movie-Reviews API)

* https://www.programmableweb.com/api/high-gear-media (High-Gear API)

* https://www.programmableweb.com/api/foodspotting (Foodspotting API)



# 50-Words:


### Problem Statement:

“When the world is going 'mobile' we have less time to go through the things and that is
why, for the sake of brevity, we want everything that we can go through in a jiffy!”
50-words is the concept of providing a quick summary of news articles. Apart from news
articles, users can upload any article and receive a concise summary of it. The article
can be of any sort and genre.


### Target Audience: 
Anyone interested in reading news articles in a summarized way. Anyone interested in receiving a summary of a article.Someone with a hectic schdule want to go through news quickly.

Prerequisite: Ability to read English.

### Solution Proposal:

#### Key Functions:

Allows users to obtain a precise summary of an article quickly.

User can follow editors, columnists, channels and they will be shown latest releases from these sources.

Users can make a playlist of articles,stories and can publish that playlist on his timeline. (Eg. Top 10 stories of the month)

A single story/news can be fetched from different sources depending on user’s preference.

  
       
#### Key features:

Admin can perform CRUD on other users.

Customers can register, login, view and update their profile information.

Users can see the top news articles (say 10) as per their interest (mentioned on their profile). The interests would be limited to 2. (This number can be scaled as needed once the basic application is implemented.) And for each interest, the user will see 5 articles that would be summarized. These would contain a link in the end to view the entire document if the user is interested.

User can submit article(s) for which they need a summary, view the requested summary and save the summary in their account space. There will be an option of downloading the summary as a pdf file too.



### Datasource(s):


* https://www.npmjs.com/package/inshorts ( inshorts API )



# Easy-Money:


## Problem Statement:

Social media is an increasingly popular advertisement strategy. Companies use Twitter, Facebook, LinkedIn and Pinterest to reach customers in the middle of browsing. However, there is one untapped space: the user’s actual post. Advertisers love word of mouth marketing, and having users post the actual ads themselves would be a great way to confuse others in their newsfeed.This site would allow users who want to make a little extra cash, to volunteer to post information themselves, and advertisers to briefly hijack a post with an ad. Users get paid on a per-view basis or another method. Now, ads can reach eyeballs in new and innovative ways!
Individual users must be able to create an account with info like: location, age, interests, and family status so advertisers can pick who they want to post about their product. Users will be asked about their social info like the followers they have on Instagram, Twitter or the number of friends they have on Facebook. Advertisers must be able to create an account and post about their brand identity, and who they are looking to reach. Each user must be able to reach out to an advertiser to talk about their interest in creating a post. Each advertiser must be able to search all users by criteria like age, gender etc. and send a mass message to the users who meet this criteria.

### Target Audience: 
Anyone interested in making money via social network.
Anyone interested in publicising products on demand.
Prerequisite: Account on a social networking site like Facebook.

 
### Solution Proposal:

#### Key Functions:

Chosen demographic about interest in posting/promoting an ad.

Users and advertisers must agree on a payment method: pay-per-like, pay-per-view, pay-per-click or other.

#### Key Feature Decisions:

Search functionality will be a big deal for the advertisers. How do you represent each search result? May want to use data visualization like Google Analytics.

How can you get the most info out of users? Integrating with a social media account? Perhaps paying them more based on how much info they offer?

What power dynamics are there between advertisers and users? Do users get input on the ad text and picture? Or do advertisers make all the decisions on what gets shown?

People will not want $10 a week out of this. They will probably want more like $100 at minimum. How can you balance this with the number of ads they will likely need to show to get there? Nobody wants to completely pollute their news feed.

How sly do you want the ads to be? Should it be obvious, or should it feel more like an authentic post?


#### Datasource(s):

* https://advertising.amazon.com/API (Amazon Advertising API)




## References:

* https://theappsolutions.com/blog/development/app-like-yelp-development/

* https://www.quora.com/How-can-I-build-an-app-like-News-in-Shorts-What-are-the-prerequisites-What-is-the-legal-work-Ill-have-to-do

* https://medium.freecodecamp.org/6-absurd-ideas-for-building-your-first-web-application-24afca35e519



