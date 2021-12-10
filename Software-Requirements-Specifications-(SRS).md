# Table Of Contents

## 1. INTRODUCTION 
The purpose of this document is to describe the shopping application called Kloti. This application aims that customers who will use the application can easily access the clothes (products) they want by minimizing the time they will spend for shopping in the place or time they want, and try these products with their cameras. This document describes the requirements of the project in detail. With SRS, how users and employees interact with the application is explained visually. 
 
### 1.2 Scope of Project
Today, people usually want to spend their remaining time at home after returning from work or to spend time for activities. The number one reason for this is that people's time is valuable today. That's why most people are too lazy to even leave their homes to shop. In order to solve this problem, shopping applications and websites have been created. Even though these applications allow people to easily fulfill their shopping needs from wherever they are, there are still three points where they fall short.

#### 1. Product Reaching Period to the Customer
When we buy a product from any shopping application, it is delivered to the customer after at least 2 days. This delivery time is usually seen in products purchased from another city or products purchased from abroad. In addition to the elapsed time, since the products arrive by cargo and there are dozens of products in these cargo vehicles, damages can be observed in the cargoes.

#### 2. Product Return Process
After the products reach the customer, if the customer wants to return the product, if the return request is approved within 10-15 working days, the money is deposited in their accounts and this time is quite high today. In addition to these, you have to go to the cargo branch and deliver your cargo, which is a waste of time for the customer.

#### 3. Product Trial Process
Since the customer cannot see how the clothes will stand on himself, the products are usually returned without trying when they reach the customer.

There are a few important points that we will use in our application to solve these problems. First of all, Kloti will take the orders to the customers from any clothing store in their province. Since motor couriers will carry out this process, the traffic problem will be solved in this way and the desired order will be delivered to the customer on the same day. In addition, the product will be purchased as much as the load capacity of the motorcycle and the cargo will be ensured to reach the customer in a safe manner.
As for the return process of the product, if the customer wants to return the product, he can contact customer service and return it to the courier who will come to the customer's address the next day. Kloti will receive all purchases in cash only, with payment at the door from the customer. In this way, if the customer wants to return the product, he will not wait for the money to be deposited in his bank account and the courier who comes for the return will be able to give the customer his money in cash at that moment.
As for the "Product Trial Process", which is another problem, customers will be able to try on the clothes they want in real time with the AR software included in Kloti before purchasing the product.

### 1.3 Glossary

![Glossary](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Kloti-Mobile-Shopping-Application-Powered-by-Augmented-Reality/blob/main/photo/glossary.PNG)

## 2. OVERALL DESCRIPTION
In this section, the components needed by the application and the basics of the application are explained in detail.

### 2.1 Product Perspective
Kloti, the mobile shopping application, aims to enable its users to buy the clothes they want from their mobile phones easily and by trying the product with AR software. Our product will serve 2 different types of users. The first of these is the customer (the person who will buy the product) and the second is the courier (the person who will deliver the product to the customer). There will be two different interfaces for these two cases.     

## 2.2 Memory Constraints
Since not much data will be kept in the mobile application, a ram of 100 MB will be needed. Also, the application will need at least 200 MB of free space.

## 2.3 Operations

Users are divided into two as customer and employee, and different functions are allowed for each user type. The operations that customers can see/perform at first will then be explained in detail, respectively, followed by the operations that employees can see/perform.

Customers will be able to see the options to register, login, shopping cart, edit profile and catalog.

**Register:** In this section, the customer must register in our firebase database, which is used by the application and provided by Google. In this way, they will be able to create their own profiles.

**Login:** After the customer registers to the application, they must enter the e-mail addresses and passwords they used while registering on the "login" screen in order to log into their accounts. In this way, they will be able to start shopping through the application.

**Shopping Cart:** In this section, the customer will be able to see the product he bought from the catalog. If desired, the product can be removed from the cart.

**Edit Profile:** If the customer wants to change the information he entered while registering, he will be able to change it through this section.

**Catalog:** It is the part where the customer can see the clothes. In this section, the customer will be able to examine the clothes he likes in detail.


Employees will be able to log in, order accept/reject, google maps, edit profile, activity status and previous orders.

**Login:** Employees will be able to log in to work in our application with their email addresses and passwords they have received from our company.

**Order Accept/Reject:** Employees can accept or reject any order they want.

**Google Maps:** Employees will be able to see their own location and the location of their customers from the map section.

**Edit Profile:** Employees will be able to edit their information.

**Activity Status:** Employees will be able to notify the application when they are available to take orders and when they are not.

**Previous Orders:** Employees will be able to see the orders they have fulfilled before. 	

## 2.4 Product Functions


 

