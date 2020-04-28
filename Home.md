# WEB II Documentation
# Group #3

Saheera Rambali  
Saleem Ali  
Darrien Persad  
  
# OVERVIEW  
  
For this project, the organization named TriniEats was created by our group. The main objective of TriniEats, is to provide persons - both locally, and internationally - with the best of what Trinidad and Tobago’s Cuisine has to offer.  
   
Currently, there are websites, books and other resources that showcase Trinbagonian Cuisine. They all have shortcomings that TriniEats seeks to address, namely: lack of availability, costs associated with acquiring some of these resources (some recipe books are quite expensive), and the lack of updatability of these resources.  
  
TriniEats addresses these shortcomings and accomplishes its main objective by utilizing a free-to-use, and publicly available website.  
  
The website allows users to browse and use curated recipes, as well as examine reviews of the local restaurant scene in Trinidad and Tobago. The addition of recipes to the TriniEats website will be based on a very comprehensive addition methodology that aims to guarantee, to a high level of confidence, that only the best recipes are admitted into the website. Similarly, the reviews of restaurants will be based on an established methodology that will facilitate reviews that are fair, unbiased, accurate, and so would act as a ‘review benchmark’ by our audience.   
  
  
# PROJECT TEAM  
  
| Name            | Email                      | ID        | Role                      |
|-----------------|----------------------------|-----------|---------------------------|
| Darrien Persad  | darrien.persad@my.uwi.edu  | 814005747 | Project Lead              |
| Saleem Ali      | saleem.ali@my.uwi.edu      | 816007643 | Developer                 |
| Saheera Rambali | saheera.rambali@my.uwi.edu | 816007861 | Designer/ Content Creator |
  
# GOALS  
1. Provide a platform that is easy to use, free, and accessible.  
2. Responsively designed to work on all Desktops, Laptops, Tablets and Smartphone screens.  
3. Provide multiple recipes based on the 5 major cuisine types in Trinidad and Tobago.  
4. Provide multiple reviews based on the major cities in Trinidad.  
5. Allow multiple persons to post, edit and delete recipes and restaurant reviews, based on internal organizational protocols.   
  
# PHASES
* Phase 1- Basic informational website
* Phase 2- Add more features such as a search bar and a way to let users upvote/downvote recipes/restaurants on the website. Also add more essential information to the recipes such as nutritional facts.
* Phase 3- Add e-commerce. Users would be able to order and get their ingredients on desired recipes delivered to their door.
* Phase 4- Add advertisements. As a way to generate revenue for the site through traffic we will host advertisements on the website.
* Phase 5-Search Engine Optimization. Using yoast SEO platform.
  
# CONTENT STRUCTURE  
## Site map  
![alt text](https://github.com/brynjolf23/Web2FoodBlog/blob/master/images/sm2.png "Site Map")

## Content types  
### Custom Content Types:  
* Recipe
* Review
  
## Content-type data  
* Recipe Type
  * Level     (Difficulty)
  * Average Cook Time
  * Rating
  * Servings
  * Ingredients
  * Directions
  * Thumbnail
  
* Review Type
  * Star Rating
  * Value Rating (Average Cost “$$$”)
  * Review
  * Thumbnail
  * Average Wait Time
  * Customer Service Rating
  * Restaurant Address
  * Restaurant Phone Number
  * Opening Hours
  * Tags
  * Dine In
  * Take Out
  * Child Friendly
  * Vegan Options
  * Vegetarian Options
  * Halaal Meats
   
 
 
## Taxonomies  
  
### Category Taxonomies:  
* Recipe Category
  * Creole Cuisine
  * Chinese Cuisine
  * Italian Cuisine
  * Spanish Cuisine
  * Indian Cuisine
  
* Review Category
  * Arima
  * Chaguanas
  * Port Of Spain
  * Mayaro
  * Tobago
  * Sangre Grande
  
## Page templates  
### Recipe template:  
![alt text](https://github.com/brynjolf23/Web2FoodBlog/blob/master/images/recipe.png "Site Map")
### Review template:  
![alt text](https://github.com/brynjolf23/Web2FoodBlog/blob/master/images/review.png "Site Map")
 
As our vision of the website developed, we included we expanded on the fields and information we wanted on both of these templates. This information can be seen above in content data type.  
  
# DESIGN
2 static pages- Home page and the contact page.  
  
### Home  
  
We wanted to include certain sections in the home page such as: 
* Landing image and website introduction 
![alt text](https://github.com/brynjolf23/Web2FoodBlog/blob/master/images/1.png)  
  
* recipe categories  
![alt text](https://github.com/brynjolf23/Web2FoodBlog/blob/master/images/2.png)   
  
* one featured restaurant of the month
![alt text](https://github.com/brynjolf23/Web2FoodBlog/blob/master/images/3.png)   
  
* the latest and greatest recipes
![alt text](https://github.com/brynjolf23/Web2FoodBlog/blob/master/images/4.png)  
  
* one featured recipe
![alt text](https://github.com/brynjolf23/Web2FoodBlog/blob/master/images/5.png)  
  
* a staff introduction
![alt text](https://github.com/brynjolf23/Web2FoodBlog/blob/master/images/6.png)  
  
We added animations and hover states(push) to some of the buttons on the home page and decided to use a customized theme with colors including burgundy, white and black to fit the Trinbagonian aesthetic.  
  
### Contact page:  
  
* Landing image
![alt text](https://github.com/brynjolf23/Web2FoodBlog/blob/master/images/7.png)  
  
* Staff Joining
![alt text](https://github.com/brynjolf23/Web2FoodBlog/blob/master/images/8.png)  
  
* A user interaction section- Messages about anything from anyone.
![alt text](https://github.com/brynjolf23/Web2FoodBlog/blob/master/images/9.png)  
  
### Other pages: (all dynamic)  
  
* List of Recipes- pill feature was used for the recipe categories to create a more refined search in a non-intrusive way. Makes it very easy for the user to select if they already have an idea on what they are looking for.  
![alt text](https://github.com/brynjolf23/Web2FoodBlog/blob/master/images/11.png)  
  
* List of Restaurants- also uses the pill feature.
![alt text](https://github.com/brynjolf23/Web2FoodBlog/blob/master/images/22.png)  
  
* Single Recipe- includes a cover image of the finished product, name of recipe, author of the recipe, level of difficulty, star rating, cooking time, serving size, personal rating, ingredients, and the cooking instructions.  
  
* Single Restaurant review- includes a cover image of the interior/exterior of the place, name of the restaurant, star rating, the restaurant reviewer’s name, the average waiting time at the place, the price range, a customer service rating, a review and some restaurant information(contact, location, opening hours, etc.).  
  
* Recipe Category- uses the card concept as well.  
  
* Restaurant Review Category- same card concept.  
  
We insisted on using the concept of cards because it is scalable on different devices. All images on the recipe and restaurant page were resized to an aspect ratio of 16:9 to ensure all cards were uniformed.  
  
Materialize.css was used to create the frontend of the dynamic pages. It provides a responsive framework and a clean-cut design.  
  
### Responsiveness:  
  
* On a desktop: Preview
![alt text](https://github.com/brynjolf23/Web2FoodBlog/blob/master/images/33.png)  
  
* On a tablet: Preview for 768px
![alt text](https://github.com/brynjolf23/Web2FoodBlog/blob/master/images/44.png)  
  
* On a mobile: Preview for 360px
![alt text](https://github.com/brynjolf23/Web2FoodBlog/blob/master/images/44.png)  
  
# FUNCTIONALITY  
1. SSL Support. To be compliant with most browser standards, and for the general safety and privacy of the end user, the website has to provide SSL to ensure that communication between itself and clients is secure.  
  
2. Support for custom post types, each with custom data and relationships:  
   1. Recipes. This is needed to allow the necessary information (such as rating, ingredients list, time to cook, difficulty) related to a recipe, can be created, modified and used on the website, for the recipes section. A generic blog post would not be a sufficiently robust and scalable option.
   2. Reviews. This is needed to allow the necessary information (such as contact information, restaurant rating, price rating, amenities and services information) related to a restaurant review, to be created, modified and used on the website, for the restaurant section. A generic blog post would not be a sufficiently robust and scalable option.  
  
3. Support for custom users with differing roles and permissions:
   1. Recipe Managers. Save the incumbent Administrator, who has all privileges, the Recipe Managers are a custom user role specific for users of the system who will be charged with creating recipes, based on internal organizational protocol. These persons can also update recipes, and delete them. At this stage, the organization is small and so there is no need to restrict access to only the creators: interoperability yields valuable flexibility. They cannot perform any additional functions on the website.  
   2. Restaurant Reviewer. Save the incumbent Administrator, who has all privileges, the Restaurant Reviewers are a custom user role made for users of the system who will be reviewing restaurants, using a given methodology. This user role also allows them to edit and delete recipes. They cannot perform any additional functions on the website.  
4. Performance requirements.   
   1. Load time. The website should load within 30 seconds with a typical internet speed of around 10Mbps. This ensures that it is easy to use, and prevents long load times from increasing the number of bounces on the website.
   2. Downtime. The website should only go down, during non peak hours of 1am-4am. It should not be down for more than two hours at a time in any given week.
  
# BROWSER AND DEVICE SUPPORT  
  
The website is brand new, and does not need to support older browsers. Using information from this website: [Browser Market Share Trinidad And Tobago](https://gs.statcounter.com/browser-market-share/all/trinidad-and-tobago) we determined that we should provide support for the following browsers, in particular:  
1. Google Chrome 
2. Safari
3. Mozilla Firefox
4. Samsung Internet
5. Android 
6. Edge Legacy Browser  
  
We have tested that the website is 100% functional on all these browsers.  
   
The website should also be accessible on all Smartphones, Tablets, Laptops and Desktops. No effort was made to include it on any wearables, or make the website support VR, as it was not necessary to fulfill the objectives of the organization.  
  
# HOSTING  
The website will be hosted on a DigitalOcean Droplet. This offers an affordable, and scalable way to reliably host a VPS instance of Wordpress running on Ubuntu 18.0, with a high Quality of Service, and no read/write caps or data transfer limits that can be exceeded in this use case.  
  
# ONGOING SUPPORT AND MAINTENANCE  
  
* Backing up blogs and the site weekly. Backups will be done using FTP.
* Keeping information on recipes and restaurants and their data types up to date.
* Optimizing pages to load as fast as possible which also include:
  * Compressing images.
  * Removal of unnecessary plugins.
  * Using a caching plugin.
* Preventing vulnerabilities for security reasons:
  * Keeping plugins up to date.
  * Using no pirated plugins, only plugins that were bought  and downloaded from trusted sources.
  * Ensuring users have strong unique passwords and usernames.
  * Assigning the appropriate users to a suitable role.
  * Prevent wordpress from running code from unknown folders by using the plugin, MalCare.
  * Running the website on https.
* Using staging sites to test updates to the website instead of doing it on a live server.  
  
# ASSUMPTIONS  
* Content addition- The addition of more recipes and restaurants even though some of the most popular local recipes and restaurants are included on the website.
* Ongoing maintenance- When the website goes offline, maintenance would be needed.
* Design and layout customisation options- Custom roles such as a Recipe Manager and Restaurant Reviewer were added.
* Migrating the site to the live server-The website is live at  trinieats.varion.co
* Hosting- The website will be hosted using DigitalOcean Droplet.
  
# MILESTONES  
  
* Initial Meeting
* Assessing Needs
  * Discussing what the website needs and getting feedback from members.
* Creating a site map.
* Creating a Description of what recipe and review pages should contain.
* Designing the overall theme and aesthetic of the website.
* Creating designs for recipe and review page.
* Coding the templates for recipes, reviews, categories, and pages that use the same template but have different data.
* Validating the code.
* Populating the website with content.
* Cross-platform and browser testing.
* Final overall review.
  
# DEADLINES  
* Design of the website pages- April 13th
* Coding- April 21st
* Content addition- April 22nd
* Testing- April 21st
* Overview- April 22nd

# BUDGETS  
  
Cost of building the website:
* The minimum cost of a droplet on DigitalOcean: $33.82 TTD
* Domain: $81.17 TTD per year or $6.76 TTD per month.
* Total: $40.58 TTD for one month.  
  
Revenue: 
* The website will make revenue from Google Ads and sponsors.  
  

<a href="#top">Back to top</a>