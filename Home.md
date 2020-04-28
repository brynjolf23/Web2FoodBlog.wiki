WEB II Documentation
Group 3

Saheera Rambali,
Saleem Ali
Darrien Persad





Specification

Section
Name
Person
1
Overview
Darrien✅
2
Team
Darrien ✅
3
Goals
Darrien✅
4
Phases
Saheera✅
5
Content
S ✅
6
Design
Saheera
7
Functionality
Darrien✅
8
Accessibility
Darrien
9
Browser support
Darrien ✅
10
Hosting
Darrien
11
Ongoing support and maintenance
S  ✅
12
Assumptions
Saheera✅
13
Milestones
s✅
14
Deadlines
Saheera
15
Budget
S ✅



OVERVIEW✅
For this project, the organization named TriniEats was created by our group. The main objective of TriniEats, is to provide persons - both locally, and internationally - with the best of what Trinidad and Tobago’s Cuisine has to offer. 
Currently, there are websites, books and other resources that showcase Trinbagonian Cuisine. They all have shortcomings that TriniEats seeks to address, namely: lack of availability, costs associated with acquiring some of these resources (some recipe books are quite expensive), and the lack of updatability of these resources.
TriniEats addresses these shortcomings, and accomplishes its main objective by utilizing a free-to-use, and publicly available website.
The website allows users to browse and use curated recipes, as well as examine reviews of the local restaurant scene in Trinidad and Tobago. The addition of recipes to the TriniEats website will be based on a very comprehensive addition methodology that aims to guarantee, to a high level of confidence, that only the best recipes are admitted into the website. Similarly, the reviews of restaurants will be based on an established methodology that will facilitate reviews that are fair, unbiased, accurate, and so would act as a ‘review benchmark’ by our audience. 
PROJECT TEAM✅

Name
Email
ID
Role
Darrien Persad    
darrien.persad@my.uwi.edu
814005747
Project Lead 
Saleem Ali
saleem.ali@my.uwi.edu
816007643
Developer
Saheera Rambali
saheera.rambali@my.uwi.edu
816007861
Designer/ Content Creator 

 
GOALS✅
Provide a platform that is easy to use, free, and accessible.
Responsively designed to work on all Desktops, Laptops, Tablets and Smartphone screens.
Provide multiple recipes based on the 5 major cuisine types in Trinidad and Tobago.
Provide multiple reviews based on the major cities in Trinidad.
Allow multiple persons to post, edit and delete recipes and restaurant reviews, based on internal organizational protocols. 


PHASES
Phase 1- Basic informational website
Phase 2- Add more features such as a search bar and a way to let users upvote/downvote recipes/restaurants on the website. Also add more essential information to the recipes such as nutritional facts.
Phase 3- Add e-commerce. Users would be able to order and get their ingredients on desired recipes delivered to their door.
Phase 4- Add advertisements. As a way to generate revenue for the site through traffic we will host advertisements on the website.
Phase 5-Search Engine Optimization. Using yoast SEO platform.


 
CONTENT STRUCTURE
Site map

 
Content types
Custom Content Types:
Recipe
Review
 
 
 
Content type data

Recipe Type
Level     (Difficulty)
Average Cook Time
Rating
Servings
Ingredients
Directions
Thumbnail
Review Type
Star Rating
Value Rating (Average Cost “$$$”)
Review
Thumbnail
Average Wait Time
Customer Service Rating
Restaurant Address
Restaurant Phone Number
Opening Hours
Tags
Dine In
Take Out
Child Friendly
Vegan Options
Vegetarian Options
Halaal Meats
 
 
 
Taxonomies
Category Taxonomies:
Recipe Category
Creole Cuisine
Chinese Cuisine
Italian Cuisine
Spanish Cuisine
Indian Cuisine
Review Category
Arima
Chaguanas
Port Of Spain
Mayaro
Tobago
Sangre Grande
 
 









Page templates
Recipe template:

 
 
 
 
 
 
 
 
 
Review template:

 
As our vision of the website developed, we included we expanded on the fields and information we wanted on both of these templates. This information can be seen above in content data type.

 




DESIGN
The content of this section will depend on whether a design already exists, or whether creating a design is part of the scope of work.
Design exists already
If design work has already been completed, then it can be referenced here.
There are many ways to provide design assets, for example:
PDFs (annotated if possible)
Invision project links
Flat image files
PSD files
Sketch files
It is important to provide a style guide and/or annotations for information such as:
colours
typography rules
hover states
animations
grid systems
spacing
Responsive designs
Today’s websites are viewed on a wide range of devices and screen sizes. It is important to consider how your site will look, especially on small screens such as smartphones.
Mobile designs (and possibly tablet sizes) should be provided along with the usual desktop designs.
Design as part of the project scope
If the visual design is part of the project you will need to give guidance on the constraints and desired stylistic direction.
For example, if your organisation has brand guidelines that should be adhered to, they should be included here.
Each designer will have their own process, but it can help to provide:
Brand guidelines – such as colours, fonts, logos, other graphic
Print material – brochures, business cards, etc.
Analysis of competition – what you like and don’t like about their websites
Examples, and reasons for, websites that you like and dislike

FUNCTIONALITY✅
SSL Support. To be compliant with most browser standards, and for the general safety and privacy of the end user, the website has to provide SSL to ensure that communication between itself and clients is secure.
Support for custom post types, each with custom data and relationships:
Recipes. This is needed to allow the necessary information (such as rating, ingredients list, time to cook, difficulty) related to a recipe, can be created, modified and used on the website, for the recipes section. A generic blog post would not be a sufficiently robust and scalable option.
Reviews. This is needed to allow the necessary information (such as contact information, restaurant rating, price rating, amenities and services information) related to a restaurant review, to be created, modified and used on the website, for the restaurant section. A generic blog post would not be a sufficiently robust and scalable option.
Support for custom users with differing roles and permissions:
Recipe Managers. Save the incumbent Administrator, who has all privileges, the Recipe Managers are a custom user role specific for users of the system who will be charged with creating recipes, based on internal organizational protocol. These persons can also update recipes, and delete them. At this stage, the organization is small and so there is no need to restrict access to only the creators: interoperability yields valuable flexibility. They cannot perform any additional functions on the website.
Restaurant Reviewer. Save the incumbent Administrator, who has all privileges, the Restaurant Reviewers are a custom user role made for users of the system who will be reviewing restaurants, using a given methodology. This user role also allows them to edit and delete recipes. They cannot perform any additional functions on the website.
Performance requirements. 
Load time. The website should load within 30 seconds with a typical internet speed of around 10Mbps. This ensures that it is easy to use, and prevents long load times from increasing the number of bounces on the website.
Downtime. The website should only go down, during non peak hours of 1am-4am. It should not be down for more than two hours at a time in any given week.
 
BROWSER AND DEVICE SUPPORT✅
The website is brand new, and does not need to support older browsers. Using information from this website: Browser Market Share Trinidad And Tobago, we determined that we should provide support for the following browsers, in particular:
Google Chrome 
Safari
Mozilla Firefox
Samsung Internet
Android 
Edge Legacy Browser
We have tested that the website is 100% functional on all these browsers. 
The website should also be accessible on all Smartphones, Tablets, Laptops and Desktops. No effort was made to include it on any wearables, or make the website support VR, as it was not necessary to fulfil the objectives of the organization.
 
HOSTING✅
The website will be hosted on a DigitalOcean Droplet. This offers an affordable, and scalable way to reliably host a VPS instance of Wordpress running on Ubuntu 18.0, with a high Quality of Service, and no read/write caps or data transfer limits that can be exceeded in this use case.
 
ONGOING SUPPORT AND MAINTENANCE
Backing up blogs and the site weekly. Backups will be done using FTP.
Keeping information on recipes and restaurants and their data types up to date.
Optimizing pages to load as fast as possible which also include:
Compressing images.
Removal of unnecessary plugins.
Using a caching plugin.
Preventing vulnerabilities for security reasons:
Keeping plugins up to date.
Using no pirated plugins, only plugins that were bought  and downloaded from trusted sources.
Ensuring users have strong unique passwords and usernames.
Assigning the appropriate users to a suitable role.
Prevent wordpress from running code from unknown folders by using the plugin, MalCare.
Running the website on https.
Using staging sites to test updates to the website instead of doing it on a live server.
ASSUMPTIONS
Content addition- The addition of more recipes and restaurants even though some of the most popular local recipes and restaurants are included on the website.
Ongoing maintenance- When the website goes offline, maintenance would be needed.
Design and layout customisation options- Custom roles such as a Recipe Manager and Restaurant Reviewer were added. 
Migrating the site to the live server-The website is live at  trinieats.varion.co
Hosting- The website will be hosted using DigitalOcean Droplet.

 
 
MILESTONES

Initial Meeting
Assessing Needs
Discussing what the website needs and getting feedback from members.
Creating a site map.

Creating a Description of what recipe and review pages should contain.
Designing the overall theme and aesthetic of the website.
Creating designs for recipe and review page.
Coding the templates for recipes, reviews, categories and pages that use the same template but have different data.
Validating the code.
Populating the website with content.
Cross platform and browser testing.
Final overall review.
 
DEADLINES
 
Even if you don’t have set milestones, it’s still important to have an idea of the timescales involved, especially if there is a fixed deadline – an event, for example.
Add any known deadlines to the specification document.
BUDGETS
Cost of building the website:
Minimum cost of a droplet on DigitalOcean: $33.82 TTD
Domain: $81.17 TTD per year or $6.76 TTD per month.
Total: $40.58 TTD for one month.
Revenue: 
Website will make revenue from Google Ads and sponsors.
TALK: A GUIDE ON HOW TO WRITE A WEB SPECIFICATION DOCUMENT
This was a talk that I gave at the WordPress Glasgow meetup in March of 2019.
IN SUMMARY
A detailed website specification can be the difference between success and failure for a web project. It will help communicate your business goals and requirements to any internal or external teams involved in the project.
It is always worth making the initial investment to get this right at the start as it will save pain further down the line.
Good luck with your web project!


