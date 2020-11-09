# Design Document
## Web Portal
The web portal uses PHP scripts hosted through the Apache HTTP server. It provides the following views to the users:
1. **Home Page:** Displays all the posts created within the last 60 days. Also provides a feature to search for posts using keywords in title, creator's username, and creation date and the option to subscribe to the mailing service of the portal if logged in.
1. **Register/Login Pages:** User registration/login pages for the users.
1. **Create Post:** Provides the feature to create a new post if the user is logged in.
1. **View Post:** Displays a full post. Also provides the feature to comment on the post if the user is logged in. Also provides the feature to modify post(requires admin approval) if the user is the creator of the post.

It provides the following views to the admin(s):
1. **Login Page:** A separate login page for admin(s).
1. **Admin Dashboard:** Similar to the user home page displays all the posts created. Provides additional features to view and modify the users' list, mail service subscribers' list, and the list of modified posts that need approval by an admin.

## Database
MySQL has been used for implementing the database used in the web application. The following tables with the given schemas have been created:
#### users(stores information of all the registered users)
| id | email | username | password | role | subscriber | created_at |
|----|----|----|----|----|----|----|
#### posts(stores information of all the posts created by users)
| id | user_id | title | description | contact | approved | created_at | 
|----|----|----|----|----| ----| ----|
#### comments(stores comments on the posts)
| id | post_id | user_id | message | created_at |
|----|----|----|----|----|

## Mailing Service
The mailing service will be implemented using a script that will run periodically(say every 7 days) and send the details of `posts` that were `created_at` less than 7 days ago to the `users` who are a `subscriber` of the mailing service.