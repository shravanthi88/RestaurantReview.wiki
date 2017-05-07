Welcome to the RestaurantReview wiki!

My project idea is to build a web application for restaurant ratings similar to yelp or zomato.

It allows end users/ customer to have a profile to create/edit their reviews or view any reviews or ratings provided.

The end users need to respond to the  survey provided for the restaurants by the web application and write a review and rate the restaurant.

The admin of the web application can create restaurants for the web application and view the list of customers present in the web application.

Following my domain classes and their relationship of now: Customer,Restaurant,Survey.

Each Customer can have multiple surveys

Each survey belongs to a single customer.

Each restaurant can have multiple surveys

Each survey belongs to a restaurant.

USE CASE:

1. Rep (Admin role)-Application Representative
    * can create restaurants, edit or delete them,
    * view list of customers registered/ present, once logged in as admin.
    * search for restaurants,
    * view the restaurant page, ratings, review and survey.
    * cant write any reviews
2. Customers-
      * provide review and ratings along with the survey based on their individual experience.
      * view their profile, reviews created by them, edit or delete their profiles.
      * search for restaurants,
      * view the restaurant page, ratings, review and survey.
3. Anonymous -
       * search for restaurants,
       * view the restaurant page, ratings, review and survey.
       * cant write any reviews
       * can create new customer(sign up) and login as username provided and password-secret
4. Restaurant- 
         * All the reviews for the restaurant can be displayed under the restaurant page with reviews listed. 
         * The survey tab will display a pie chart based on the average value entered by all customer(s) for for each restaurant provided in the survey for the ambiance, food and hygiene, ratings.
          * There is a search functionality implemented where customers can search based on restaurant name and/or cuisine type.

Login details provided for both admin and customer, so that admin cant write any reviews or surveys or edit them. Only customer can create them.To able to review or create a survey, once has to login.

PS:
Regarding integrating the charts in my application, I referred the below page:
https://grails101.wordpress.com/2012/04/13/how-to-add-a-simple-search-form/
and for displaying the ratings as starts referred online for the design.