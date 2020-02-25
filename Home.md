# Welcome to the Latch wiki!
# Latch our CSCI 152 Project

## What is Latch?
LATCH is a social Web platform aimed towards people who are in the pursuit or already pursuing a career in any STEM field.The application will allow users to document various types of information about themselves such as experience, past projects, major, qualifications…etc. Also the application will allow users to interact with other users by sending in their profile, these ‘other profiles could be companies who have joined the site who have posted any listings on the request board. And the site will have discussion threads for anyone who is seeking answers to questions other users may have the answer to or if anyone wants to  chat.  

## The Purpose
The purpose of LATCH is to create a platform in which people of all STEM careers can discuss about various topics and to create and seek opportunities for themselves. I want this to be a site where anyone no matter the experience whether they are an expert or a complete noob can log on and join a community that will help them further their goals. 

## WireFrame
WireFrame will be linked in the tab pages to the right ->->->

## Functional Requirements
ID: FR1 <br>
TITLE: Users Profile <br>
DESC: We will have database models set for users and users profile being separate because the models will be asking for different information so for the profile model we will having the user fill in information about them. <br>
DEP: Mongoose schema

ID: FR2 <br>
TITLE: Confirmation Emails <br>
DESC: As the user signs up for the site they have to insert their email, and once they submit their account information, the site will use an API to send the user a conformation email or more of an email welcoming them to the site. <br>
DEP: None

ID: FR3 <br>
TITLE: Customize Settings per user. <br>
DESC: More or less just a dark mode feature that will be implemented through css root data-themes that can be changed on command. <br>
DEP: None

ID: FR4 <br>
TITLE: Create Posts that can have sub threads <br>
DESC: So there will be a model in the database about what the post will look like and the user will be able to like or dislike posts and with in the posts create subthreads more of like comments to those posts all comes down to the model and how it is formated. <br>
DEP: Mongoose Schema 

ID: FR5 <br>
TITLE: Friend Requests <br>
DESC: User will be able to send Friend Requests to other users how we plan on doing this is that in the models for users, they will have an array for friends for which other users will put their names in their something like that <br>
DEP: None

ID: FR6 <br>
TITLE: Create Groups and share together <br>
DESC: How we plan on implementing this is that users will be able to create groups and have other users join groups, we will have a model set up in the database for groups and that a user can create a group and have other user join said group. <br>
DEP: FR1, FR5

ID: FR7 <br>
TITLE: Search <br>
DESC: How we plan on implementing a search for users function is that we will issue each user an id upon signing up for the site and the user will be able to create a nickname for their account(if name isn't taken) and the user will pop up and the user who is searching will be able to send a request. <br>
DEP: MongoDB search.

## Non Functional Requirements
ID: NFR1 <br>
TITLE: Only people who have Accounts may use the site <br>
DESC: When users create an account or log into they're account, the site will issue them a token that they will use to navigate the site and you need the token to navigate through and if you do not have the token then the site will direct you to the landing page to sign in or sign up. <br>
DEP: jwtToken

ID: NFR2 <br>
TITLE: Users Password *encrypted <br>
DESC: So for security reasons they password that the user creates must be encrypted encase of security breach of our database. <br>
DEP: bycryptjs

ID: NFR3 <br>
TITLE: Mobile Support <br>
What we mean by Mobile Support is that the site will be able to viewed on Mobile Devices such as Phones and or Tablets, How we plan on implementing this is by using Media Queries that will change the style of the layout of the page based on the width size of the current window, not the screen by default. <br>
DEP: CSS

