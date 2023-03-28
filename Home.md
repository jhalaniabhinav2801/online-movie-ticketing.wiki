Welcome to the online-movie-ticketing wiki!

# Scope of the Application

Provide an application which allows the Movie theatre partners  to register there theatres along with  the seats, category and prcing along with the seat map in various geo location across a county. Also the users can book a ticket, reserve a seat accordingly and do the payment accordingly.

Generating keys/tokens to integrate with Threatre admin app for integration if requried


Out of scope : Offers on tickets, marketing , Integration with distributor for new releases, integration with other facilities provided by theatres like cafe .. mobile apps

# High Level Product Components

## Partner Onboarding
Allows Partner to signup and register themselves. Which will include legal data reuired for onboarding.
Register there multiple threates , each threatre can have multiple screen, each screen can have seat map , category of screen ,category of seats and maximum number of seats accordinlgy.
Theatre address will also have google pin attached for geo location based search.

Payment gateway to transfer the booking amount based on the subscription

Integration with our payment gateway to pay subscription fees ( for the initial scope only one plan upfront fees )



## Partner Theatre Screen show management

Allows partner to define shows for each screens , with time slot , prices per category and available seats
It will also provide an API to Block/release/resevee allocation to provide real time availability
It will also have functionality to book a seat for a particular show , release or hold it for temporary period till payment is completed.
Also provide seat availability view

## Partner View on the order management

This module provide a view to the partner to see all the orders which are generated and for which payment has been released. Possibility to provide multiple dashbard and searches

## Partner Offline Requirement
Should be able to download for offline viewing on there maching for a given range of date
1. Future shows
2. Revenue / ticket sales
3. Availability of seats in all theatres / screen


## Ticket Booking System

### Customer Onboarding 

Customers can signup using social-signon or by creating the user or via phone number ... other than few mandatory parameter like name phone and email .. option thing they can setup is there payment preference and addresses

## Theatre and show booking
Allows Customers to browse show or theatre or category of screen ( based on the geo location ( city restrictions ) or selected address )
Allows to navigate to particular threatre and screen and check for availability based on category
Allows to select number of seats and soft book the seats ( which will be reserved for 2 minutes )
Allows them to complete the bookings
Bookign would be completed when following steps are done
1. Payment completed
2. Commit of the seats - if nor payment is reversed or asked to select diff seats . in case they cancel payment is reversed
3. Generation of ticket

other parallel tasks would be 
1. Send e-tickets to whatsapp is subscribed or to the message or to the mail


### Customer Profile

Can manage profile and see the booking history

## ADMIN Component

Show dashboard on the partner onboarding, Customers onborading , orders created
Release payment for the particular partner by selecting active order
On Behalf editing 



