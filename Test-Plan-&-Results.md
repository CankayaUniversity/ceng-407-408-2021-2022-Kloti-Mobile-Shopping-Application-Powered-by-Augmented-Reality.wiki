# 1.INTRODUCTION
This test plan has been created to organize the test processes to be applied for the Kloti Online Shopping System application. This document is intended to be a reference for team members on features to be tested or not tested, details of test cases, workflow and methods planned to be tested.
## 1.1 Version Control
![version_control](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Kloti-Mobile-Shopping-Application-Powered-by-Augmented-Reality/blob/main/photo/version_control.PNG)
## 1.2 Overview
In this document, we aim to check how well the AR feature of the mobile application pages fulfills the features we specified in the SRS and SDD sections. Each of the pages in the Kloti Online Shopping Application will be subjected to a test.
## 1.3 Scope
This document contains test cases for two types of users. It includes test scenarios for customers to login, register, log out, checkout, add to cart, edit cart, select product, try selected product with AR, edit profile and view profile pages. For employees, it includes test scenarios for viewing the map, viewing past orders, viewing current orders, logging into the system, exiting the system and editing the order status. Each page and its functions will be examined in detail. This document explains the test requirements, test scenarios, how tests will be passed or failed, and test scenarios. The purpose of the document is to explain what to test and how to perform test cases.
## 1.4 Terminology
![Terminology](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Kloti-Mobile-Shopping-Application-Powered-by-Augmented-Reality/blob/main/photo/terminology_table.PNG)

# 2. FEATURES TO BE TESTED
The user interface of Kloti Online Shopping application contains 16 pages where users (registered customer and employee) can communicate with the application. We classify the pages as Sign In(SI), Sign Up(SU), Sign Out(SO), Add To Cart(ATC), Edit Cart(EC), Augmented Reality(AR), Edit Profile (EP), Google Maps Navigation(GMN), Past Orders (PO), Order Status(OS). Brief descriptions of all the major features to be tested are listed in below.
## 2.1 Main Page (MP)
The first page users will see when entering the app. It has a different interface for two types of users. Customer main page slider, buttons with products, a hamburger menu located on the left side of the appbar, buttons for sign in and sign up in the hamburger menu. If the user is logged in, there will be edit profile and sign out in the hamburger menu.
## 2.2 Sıgn Up (SU)
Customers enter an email, password and personal phone number. Then the user presses the Sign Up button, after this process their profiles are created successfully.
## 2.3 Sıgn In (SI)
Users (employee and customer) enter their email and password. After clicking the Sign In button, customers are directed to the main menu prepared for users, and employees are directed to the main page created for employees.
## 2.4 Add To Cart (ATC)
Customers click the Add To Cart button on the product page, then the product is successfully added to the cart.
## 2.5 Edit Cart (EC)
By clicking the My Cart button, customers view their carts and either remove the product in the cart or increase the amount of products.
## 2.6 Augmented Reality (AR)
Customer clicks the camera icon on the product page. Afterwards, the product they want to try is successfully seen on their cameras.
## 2.7 Edit Profile (EP)
Users click on the My Profile button from the hamburger menu. Then they are successfully redirected to my profile page and edit their profile.
## 2.8 Past Orders (PO)
Employees click on my previous orders button on the down bar. Then they are directed to my previous orders page.

# 3.  FEATURES NOT TO BE TESTED
The hardware of the mobile device will not be tested. In the test scenario, features such as problems with the camera, whether the device is AR compatible, whether the internet connection is working properly will not be tested.

# 4. ITEM PASS/FAIL CRITERIA
The criteria for deciding under which conditions the test case succeeds and under which conditions it fails.
## 4.1 EXIT CRITERIA
The conditions under which the product test was successful are described below.
* 90% of Test Scenarios run successfully.
* 85% of test cases passed successfully.


# 5. REFERENCES
* Group4_SDD, JANUARY 1, 2022
* Group4_SRS, JANUARY 5, 2022

# 6. TEST DESIGN SPECIFICATIONS
## 6.1 Customer Operations(CO)
#### 6.1.1 Subfeatures to be tested for customer
##### 6.1.1.1 Sign Up Button (CO.SU_BTN)
The customer goes to the sign up page by clicking the "Sign Up" button in the hamburger menu. 
##### 6.1.1.2 Sign Up Page (CO.SUP)
The customer writes the required information and clicks the "Sign Up" button. 
##### 6.1.1.3 Login Button (CO.LG_BTN)
The customer goes to the login page by clicking the "Login" button in the hamburger menu. 
##### 6.1.1.4 Login Page (CO.LP)
The customer writes the required information and clicks the "Login" button. 
##### 6.1.1.5 Edit Profile Page (CO.EPP)
Customers can edit their profile.
##### 6.1.1.6 Choose Catalog Page (CO.CCP)
The customer selects the catalog by clicking the pictures in the main menu. 
##### 6.1.1.7 Choose Product Page (CO.CPP)
The customer selects the product by clicking the images on the product page.
##### 6.1.1.8 Product Review Page (CO.PRP)
The customer sees the product information and, if desired, tries on it by clicking the camera icon. 
##### 6.1.1.9 Product Trial Button (CO.PT_BTN)
The customer presses the camera icon.The phone's camera turns on and the customer tries on the outfit. 
##### 6.1.1.10 Add To Shopping Cart Button (CO.ATC_BTN)
The customer adds the product to the cart by pressing the cart icon. 
##### 6.1.1.11 Edit The Shopping Cart Page (CO.ETCP)
The customer edits the shopping cart. 
##### 6.1.1.12 Confirm Cart Button (CO.CC_BTN)
The customer clicks the "Confirm Cart" button and goes to the payment page. 
##### 6.1.1.13 Payment Page (CO.PP)
The customer chooses the payment method and confirms the contracts.
##### 6.1.1.14 Confirm And Finish Button (CO.CAF_BTN)
Customer clicks "Confirm And Finish" button.

#### 6.1.2 Test Cases For Customer

##### 6.1.2.1 Sign Up Button (CO.SU_BTN)
![Sign Up Button ](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Kloti-Mobile-Shopping-Application-Powered-by-Augmented-Reality/blob/main/photo/CO.SU_BTN.PNG)

##### 6.1.2.2 Sign Up Page (CO.SUP)
![Sign Up Page](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Kloti-Mobile-Shopping-Application-Powered-by-Augmented-Reality/blob/main/photo/co.sup.PNG) 

##### 6.1.2.3 Login Button (CO.LG_BTN)
![Login Button](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Kloti-Mobile-Shopping-Application-Powered-by-Augmented-Reality/blob/main/photo/co.lg_btn.PNG)

##### 6.1.2.4 Login Page (CO.LP)
![Login Page](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Kloti-Mobile-Shopping-Application-Powered-by-Augmented-Reality/blob/main/photo/CO.LP.PNG)

##### 6.1.2.5 Edit Profile Page (CO.EPP)
![Edit Profile Page Customer](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Kloti-Mobile-Shopping-Application-Powered-by-Augmented-Reality/blob/main/photo/co.epp.PNG)

##### 6.1.2.6 Choose Catalog Page (CO.CCP)
![Choose Catalog Page ](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Kloti-Mobile-Shopping-Application-Powered-by-Augmented-Reality/blob/main/photo/co.ccp.PNG)

##### 6.1.2.7 Choose Product Page (CO.CPP)
![CCp](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Kloti-Mobile-Shopping-Application-Powered-by-Augmented-Reality/blob/main/photo/co.cppp.PNG)

##### 6.1.2.8 Product Review Page (CO.PRP)
![CO.PRP](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Kloti-Mobile-Shopping-Application-Powered-by-Augmented-Reality/blob/main/photo/co.prp.PNG)

##### 6.1.2.9 Product Trial Button (CO.PT_BTN)
![pt_btn](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Kloti-Mobile-Shopping-Application-Powered-by-Augmented-Reality/blob/main/photo/co.pt_btn.PNG)

##### 6.1.2.10 Add To Shopping Cart Button (CO.ATC_BTN)
![atc_btn](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Kloti-Mobile-Shopping-Application-Powered-by-Augmented-Reality/blob/main/photo/co.atc_btn.PNG)

##### 6.1.2.11 Edit The Shopping Cart Page (CO.ETCP)
![Edit SC](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Kloti-Mobile-Shopping-Application-Powered-by-Augmented-Reality/blob/main/photo/co.etcp.PNG)

##### 6.1.2.12 Confirm Cart Button (CO.CC_BTN)
![cc_btn](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Kloti-Mobile-Shopping-Application-Powered-by-Augmented-Reality/blob/main/photo/co.cc_btn.PNG)

##### 6.1.2.13  Payment Page (CO.PP)
![paymentp](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Kloti-Mobile-Shopping-Application-Powered-by-Augmented-Reality/blob/main/photo/co.pp.PNG)

##### 6.1.2.14 Confirm And Finish Button (CO.CAF_BTN)
![caf](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Kloti-Mobile-Shopping-Application-Powered-by-Augmented-Reality/blob/main/photo/co.caf_btn.PNG)


## 6.2 Employee Operations(EO)
#### 6.2.1 Subfeatures to be tested for employee
##### 6.2.1.1 Login Button (EO.LG_BTN)
Employee goes to the login page by clicking the "Login" button in the hamburger menu. 
##### 6.2.1.2 Login Page (EO.LP)
Employee writes the required information and clicks the "Login" button. 
##### 6.2.1.3 Edit Profile Page (EO.EPP)
Employees can edit their profile.
##### 6.2.1.4 Accept Order Button (EO.AO_BTN)
The employee accepts the order by clicking the "Accept Order" button. 
##### 6.2.1.5 Reject Order Button (EO.RO_BTN)
The employee rejects the order by clicking the "Reject Order" button. 
##### 6.2.1.6 Previous Orders Button (EO.VPO_BTN)
The employee can view their past orders by clicking the my "Previous Orders" button. 
##### 6.2.1.7 Edit Order Status Button (EO.EOS_BTN)
The employee can update the order status by clicking the "Edit Order Status" button. 
##### 6.2.1.8 View Google Maps (EO.VGM_BTN)
Employee can view the order address by clicking on the map. 

#### 6.2.2 Test Cases For Employee
##### 6.2.2.1 Login Button (EO.LG_BTN)
![loginemployeebutton](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Kloti-Mobile-Shopping-Application-Powered-by-Augmented-Reality/blob/main/photo/EO.LG_BTN.PNG)

##### 6.2.2.2 Login Page (EO.LP)
![loginpageeo](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Kloti-Mobile-Shopping-Application-Powered-by-Augmented-Reality/blob/main/photo/EO.LP.PNG)

##### 6.2.2.3 Edit Profile Page (EO.EPP)
![eo.epp](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Kloti-Mobile-Shopping-Application-Powered-by-Augmented-Reality/blob/main/photo/eo.epp.PNG)

##### 6.2.2.4 Accept Order Button (EO.AO_BTN)
![eo.ao_btn](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Kloti-Mobile-Shopping-Application-Powered-by-Augmented-Reality/blob/main/photo/eo.ao_btn.PNG)

##### 6.2.2.5 Reject Order Button (EO.RO_BTN)
![eo.ro_btn](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Kloti-Mobile-Shopping-Application-Powered-by-Augmented-Reality/blob/main/photo/eo.ro_btn.PNG)

##### 6.2.2.6 Previous Orders Button (EO.VPO_BTN)
![eo.vpo_btn](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Kloti-Mobile-Shopping-Application-Powered-by-Augmented-Reality/blob/main/photo/eo.vpo_btn.PNG)

##### 6.2.2.7 Edit Order Status Button (EO.EOS_BTN)
![eo.eos_btn](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Kloti-Mobile-Shopping-Application-Powered-by-Augmented-Reality/blob/main/photo/eo.eos_btn.PNG)

##### 6.2.2.8 View Google Maps (EO.VGM_BTN)
![eo.vgm_btn](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Kloti-Mobile-Shopping-Application-Powered-by-Augmented-Reality/blob/main/photo/eo.vgm_btn.PNG)


# 7. TEST DETAİLED TEST CASES
## 7.1 CO.LG.01
![CUSTOMER LOGİN 1](https://user-images.githubusercontent.com/93727443/161315522-1bc2be08-2d81-4fb5-a5a2-895884a1e0c1.png)
## 7.2 CO.LG.02
![CUSTOMER LOGİN 2](https://user-images.githubusercontent.com/93727443/161315704-27a96a49-b6ad-41cd-9c7a-8aeb972b6fd1.png)
## 7.3 CO.SU.01
![CUSTOMER SIGNUP](https://user-images.githubusercontent.com/93727443/161315955-67d6755b-5763-4332-b972-9fa2a9d6577b.png)
## 7.4 CO.SU.02
![CUSTOMER SİGN UP 2](https://user-images.githubusercontent.com/93727443/161316026-6f9ef007-5886-4f64-a9ae-f5b5a2320a8e.png)
## 7.5 CO.SU.03
![sign up 3](https://user-images.githubusercontent.com/93727443/161322798-6e30ccc4-4c81-49b1-9c86-45b279db757d.png)
## 7.6 CO.SU.04
![sign up4](https://user-images.githubusercontent.com/93727443/161322877-ce7e63a8-4fef-4997-b02f-1ef147c4a3eb.png)
## 7.7 CO.SU.05
![sign up5](https://user-images.githubusercontent.com/93727443/161322908-f712e259-1e34-4516-a140-fd69ee7dbbcd.png)
## 7.8 CO.EPP_BTN.01
![EDİT PROFİL CUS](https://user-images.githubusercontent.com/93727443/161326185-73c8f493-5e6c-4912-ae9e-7d49b82cf864.png)

## 7.9 CO.ATC_BTN.01
![add shop](https://user-images.githubusercontent.com/93727443/161316650-ec212c05-8605-4f46-87eb-65ae7305c9fd.png)
## 7.10 CO.ETCP_BTN.01
![edit shop](https://user-images.githubusercontent.com/93727443/161316840-2d937cb5-e1ad-4249-805c-37d8398135c5.png)

## 7.11 CO.PP_BTN.01
![PP](https://user-images.githubusercontent.com/93727443/161326675-ddbf0cff-69db-49e6-8fcc-07b7620fb6d4.png)

## 7.12 CO.CCP_BTN.01
![CHOOSE CATALOG](https://user-images.githubusercontent.com/93727443/161317151-e811d676-dcd9-4837-872c-51e8922d37d6.png)
## 7.13 CO.CCP_BTN.01
![CUSTOMER PRODUCTS](https://user-images.githubusercontent.com/93727443/161317242-c2230e88-003d-4b59-bb70-0a164cbd2039.png)
## 7.14 CO.AR_BTN.01

![ar](https://user-images.githubusercontent.com/93727443/161317718-d0a72736-8363-4e1d-b498-68239fccc4c8.png)
## 7.15 EO.LG.01
![EMPLOYEE LOGİN1](https://user-images.githubusercontent.com/93727443/161317829-99480814-fba1-405d-af8a-712c6d3aa454.png)
## 7.16 EO.LG.02
![EMPLOYEE LOGİN2](https://user-images.githubusercontent.com/93727443/161317907-98b6f66a-ff4d-4495-8d04-9320eaaadd0b.png)
## 7.17 EO.LG.03
![eo login3](https://user-images.githubusercontent.com/93727443/161323677-f725d016-1f19-437c-bd1d-16c4ef1f8635.png)

## 7.18 EO.EPP_BTN.01
![EDİT EMPLOYEE](https://user-images.githubusercontent.com/93727443/161318401-dee67c7a-b55a-41e2-abdb-616b0879f696.png)
## 7.19 EO.AO_BTN.01
![ao](https://user-images.githubusercontent.com/93727443/161326351-c132a8b5-9cdb-4e20-bbdb-f45668d2e407.png)

## 7.20 EO.RO_BTN.02
![ro](https://user-images.githubusercontent.com/93727443/161326380-74232bfb-e43a-464d-a817-572099d86c3c.png)
## 7.21 EO.VPO_BTN.01
![VPO](https://user-images.githubusercontent.com/93727443/161329031-b05d7cdd-6547-41be-b7a6-2f845aaa61f8.png)
## 7.22 EO.EOS_BTN.01
![EOS](https://user-images.githubusercontent.com/93727443/161326441-c2c8977c-1fff-4a18-8f46-b444d1cae0c3.png)

## 7.23 EO.VGM_BTN.01

![VGM](https://user-images.githubusercontent.com/93727443/161326471-904a4a2d-a23b-4979-96f9-fd6061ce63ea.png)

# 8 Test Plan Results
## 8.1 Individual Test Results
### 8.1.1 Tables Of Individual Test Results For Customer

<img src="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Kloti-Mobile-Shopping-Application-Powered-by-Augmented-Reality/blob/main/photo/resultemployee.PNG"  height="800" width="500" ><br>

### 8.1.2 Tables Of Individual Test Results For Employee

<img src="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Kloti-Mobile-Shopping-Application-Powered-by-Augmented-Reality/blob/main/photo/employeeresult.PNG"  height="800" width="500" ><br>

## 8.2 Summary Of Test Results
All of the test cases have been executed and evaluated.

<img src="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Kloti-Mobile-Shopping-Application-Powered-by-Augmented-Reality/blob/main/photo/summarytest.PNG"   ><br>


## 8.3 Exit Criteria
Exit Criteria is provided.

<img src="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Kloti-Mobile-Shopping-Application-Powered-by-Augmented-Reality/blob/main/photo/exitcriteria.PNG"   ><br>
