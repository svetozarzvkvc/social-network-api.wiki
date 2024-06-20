# Documentation
This project represents a social network where people can share their pictures and videos, as well as leaving comments and connecting with other users.
Administrators have insight into all user activity.
# Database design

Database is made by using Code-first approach in Entity Framework.

![dbNEWNEW](https://github.com/svetozarzvkvc/social-network-api/assets/111775674/8b6399b2-a78a-4be2-8a08-f5ef8b12089a)

# Functionalities

System works with three different roles: unauthorized user, authorized user and administrator.

* **Registration** Unauthorized users can register. During registration, user data is validated, and the user is notified of possible errors.
* **Login** After successful registration users can then login. Email and password are needed during login, and after successful login users are given new JWT token for further access to certain functionalities.
* **Creating category** Administrators can create categories, if all validation criteria are met category is inserted in database, if not user will be notified of the error.
* **Updating category** Administrators can update category data and those data are also being validated on the server.
* **Deleting category** Administrators can delete category from the system.
* **Creating post** Users and administrators can create posts, picture and video files can be uploaded when creating such but one of those need to be uploaded on creating. Also, all validation rules need to be met to create a post.
* **Updating post** Users and administrators can update posts, administrators can update any post while users can update only the posts that they have posted.
* **Deleting post** Users and administrators can delete posts, administrators can delete any post while users can delete only the posts that they have posted.
* **Searching posts** All users can search for posts with some of the following parameters: the post title, the name of the author, a range of two dates or whether the post has comments or not. Also, users can search for categories by entering category name which will also list name of the posts that belong to that category. Data is also being paginated.
* **Sending friend request** Users can send friend requests to other users.
* **Accepting friend request** Users can accept their friend requests.
* **Rejecting friend request** Users can reject incoming friend requests.
* **Creating comment** Users can leave a comment on a post. They can only comment on posts which were uploaded by their friends.
* **Updating comment** Users can update their comment if they wish.
* **Deleting comment** Users and administrators can delete comments, users can delete only comments they have made, and administrators can delete any comment.