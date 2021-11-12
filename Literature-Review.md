# Kloti:Mobile Shopping Application Powered By Augmented Reality

Oğuzhan Tarhan, Laçin Boz, and Cemre Özmen 

{c1711062,c1811014,c1711053}@student.cankaya.edu.tr

Department of Computer Engineering, University of Çankaya

November 2,2021 

 ## Abstract :

Today, mobile applications are used very frequently in many areas such as education, health, finance, shopping.Especially in the last two years, shopping applications have come to the fore due to the pandemic, and since most of us stayed at home, we were able to reach our needs such as food, cleaning, etc., thanks to some mobile applications.Since we could not go to places such as shopping malls during this pandemic process, we shopped for clothes from some mobile applications, but you may have noticed that some of the clothes we buy sometimes do not suit some of us as much as we thought.Afterwards, the product has to be returned, which can be a tiring process for both the company and the customers at times.Whereas, wouldn't it be better if we could see the product as if it were on it without applying it before buying it? This project aims to show in advance how the users will stand on any product they will buy. Augmented Reality is used in the application so that users will be able to see with their phone cameras as if they are actually on the product.In addition, thanks to the location information of the users in the application, fast delivery will be possible to the users.
With this literature review, we aim to learn the methods and systems to be used while developing the mobile application, and to present the difference of the application from other applications.

Keywords: Augmented Reality, Mobile Application, Shopping

## Özet :

Günümüzde mobil uygulamalar çok sık kullanılmaktadır eğitim sağlık finans alışveriş gibi bir çok alanda özellikle geçtiğimiz son iki senede pandemiden dolayı alışveriş uygulamaları daha çok ön planda oldu çoğumuz evlerde kaldığımızdan dolayı gerek gıda gerekse evde ki herhangi bir şeye olan ihtiyaçlarımızı bazı mobil uygulamalar sayesinde elimize ulaşabildi bu pandemi sürecinde avm gibi yerlere de gidemediğimizden dolayı kıyafet alışverişlerini yine bazı mobil uygulamalarından yaptık fakat bu süreçte şunu fark etmiş olabilirsiniz bazen almış olunan bazı kıyafetler sanıldığı kadar bazılarımıza yakışmıyor olabiliyor  sonrasında alınan ürün geri iade edilmek durumunda kalıyor bu hem firma için hem de müşteriler için yorucu bir süreç olabiliyor bazı zamanlar oysa ki ürünü almadan önce uygulamadan ürün sanki üzerimizdeymiş gibi görebilsek daha iyi olmaz mıydı .Bu proje kullanıcıların alacakları herhangi bir ürünün üzerlerinde nasıl duracaklarını önceden göstermeyi amaçlamaktadır uygulama da artırılmış gerçeklik kullanılmaktadır böylelikle kullanıcılar kendi telefon kameraları ile  sanki ürünün gerçekten üzerlerindeymiş gibi görebileceklerdir.Ayrıca uygulama da kullanıcıların konum bilgileri sayesinde kullanıcılara hızlı teslimat da yapılabilecektir .
Bu literatür taraması ile mobil uygulamayı geliştirirken kullanılacak olan yöntemleri sistemleri öğrenmeyi yapacağımız uygulamanın diğer uygulamalardan farkını da sunmayı hedefliyoruz .

## Introduction :

Today, mobile applications have been developed to meet many needs of people. With Kloti, we aim to enable users to shop more efficiently.
This application can show users how the product they want to buy will look on them with the help of augmented reality technology. For this, all users have to do is click on the product they want to buy, and then hold their phone towards them from the camera window that opens, so that they can see the product as if they are really on them , users will be able to make a clear decision as to whether the product suits them or not, so that users will not waste time with returns afterward.
In addition, thanks to the location information of the users in the application, the product can reach their hands during the day since the delivery will be made from the store closest to the users' homes.On the other hand , users will not have to wait for the product to reach their hands to try it with the help of augmented reality , so that their shopping will be more efficient .
In this project, we will use the Flutter language because Flutter is one of the most up-to-date languages ​​to develop mobile applications today and allows the application to work on both Android and IOS operating systems.

## Major Ideas :
While researching studies developed with Flutter that focus on online shopping, our general impression is that there are many resources about Flutter, but few resources for applications that work with augmented reality. That's why we had a bit of a hard time searching for sources. In general, in the articles we read, we realized that there are too few applications that use flutter and augmented reality at the same time, so we wanted to deal with flutter and augmented reality separately. We have numbered the 3 main findings section below according to their subjects.

 * ### Flutter


When we examined the articles and documents on flutter, the reason why flutter was preferred was that the developed application allows it to work simultaneously on both platforms (ios/android) without using any other coding language. Flutter has several unique features that it offers us. Flutter is an open source SDK, it allows us to develop applications fast, has a single codebase, contains many intuitive widgets and allows us to compile programs quickly[1]. Apart from these features, other reasons for using flutter is that Flutter is outstanding as it uses device OEM widgets instead of using webviews. [2] Contrary to popular belief, Flutter does not use JavaScript. We generally do the calculations using the Dart language (see 3.2). Flutter helps developers to theme their own apps. Thus, even if the developer has no knowledge of design, he can easily create a visualization for his program using the widgets provided by Flutter. Flutter draws the entire user interface by itself using the Skia graphics engine, which is also used in Chromium-based web browsers.[3] 

* ### Dart
Dart is a code language that forms the basis of Flutter.
When developing applications with Flutter, we use Widgets created using dart. This language was created by Google. The reason why Google developed this language was to replace JavaScript and make it successful.[2] Dart language is based on C language. Although it is similar to the C language, it has an important difference. Dart language allows users to use null safety. So values cannot be null unless you say they can. With robust null security, Dart can protect you from null exceptions at runtime through static code analysis. [6] 

* ### Augmented Reality
AR is the process of blending real-world images with artificial objects or computer-generated information. It is defined as an extension of the user environment.[10] In the documents we examined, it is generally stated that the purpose of AR is to visualize an object or an abstract thing, to adapt it to the real world and to increase its intelligibility. We've come to the conclusion that AR is mostly used by marketers today. We can say that the reason why marketers use AR more is that it can show the products to the customer with a better visual. When customers use AR, most of their focus is on the product. AR enables companies to extend their elaborate in-store experiences to smartphones (Cehovin and Ruban, 2017; Swilley, 2016) by providing a more direct and engaging experience. A drop in returns is expected when a consumer offers an AR-based trial opportunity before making a purchase decision. [9] Finally, I can say that augmented reality allows users or customers to see products on their mobile phones instead of in stores, without wasting any time.

## Functional Articles :
We selected the articles that will support the main idea of our literature and enable us to learn more detailed information about the subject.When we reviewed the articles in general , there were few resources for mobile applications where Flutter and augmented reality were used together . For this reason , we have entered the details of our research by selecting the articles on 2 different topics and combining them . First, we selected the articles describing the mobile applications developed with Flutter. After learning the main ideas of our research, we selected the articles describing the mobile applications created with augmented reality, which is the main subject of our research.Although the reason we chose these articles was to learn the necessary information to do our project, it was not the only reason.  The main reasons for choosing these articles were to observe the experiences of people who develop mobile applications and make their applications available to customers, and to use their experiences in a way that will be useful to our project. 

In the article “Application Development Using Flutter”, the origin story of Flutter and the advantages of using it are mentioned. Since Android and iOS are different platforms, the skills required to develop applications on these platforms are also different. For example, Android requires learning Java or Kotlin, while iOS requires learning Object-C or Swift. For this reason, companies such as Facebook and Google have developed two different SDKs, React Native and Flutter, that will work on both platforms.With the information we gained from this article, we decided to create our project with Flutter.The most important of these are the hot reload feature of Flutter, which allows the changed code to be loaded quickly, and the cross-platform feature of the application by making the application with Flutter. 

In the article “Augmented Reality Based Smart Supermarket System with Indoor Navigation using Beacon Technology (Easy Shopping Android Mobile App)” , describes a mobile application that allows ordering grocery products remotely. According to the mobile application described in this article, the user can search for their products manually and after confirming the shopping list resulting from the products they have added, this list is sent to the courier who will make the delivery. As a result of reading this article, we decided to use Google Place API for the courier to find out the location of the customer, and to use the Google Map API for the courier to reach the customer's location and also for the customer to track the delivery.


In the article “Implementation Of An Application Using Augmented Reality Environment”, detailed information is given about the working logic of AR, its components and how it calculates the position of objects mathematically.AR adds computer-generated three-dimensional objects to the existing environment.AR consists of 3 parts with minimum requirements. These parts are the camera, screen and calculation unit.[8] In the calculation unit, the image of the current environment is taken, the position of the formed 3D object is calculated and adapted to the real world. With this article, we have learned in detail about the logic of AR and how we can use it.


In the article named “Augmented reality marketing: How mobile AR-apps can improve brands through inspiration”, the difference of VR and AR and the effect of AR on marketing are mentioned. While VR sends the user to a completely virtual world, AR increases the perception of reality in the existing world. With this article, we examined the issues that we should consider when presenting our project to the marketing world.


The article titled "Service innovation: Using augmented reality in the IKEA Place app" by Selcen Ozturkcan describes the mobile application called "IKEA Place", created by IKEA using augmented reality. Inspired by this application, which eliminates the problems of not fitting the product or not liking the fabric when purchasing a product from IKEA for the customer's home, we decided to make an application where the customer can try on the clothes they want to buy. In this way, customers would be able to do their shopping without leaving their home or trying on the clothes they want to buy. 

## Conclusion :

In line with the increasing online shopping demands of people with the pandemic process, we decided to develop an application that allows users to shop for the clothes they want to buy without leaving their home, without thinking about what the clothes will look like on them, and without wasting time trying on these clothes. As a result of the articles we reviewed, we realized that there are few mobile applications that use Flutter and augmented reality at the same time, and we can turn this into an advantage, so we decided to combine these two different topics in one mobile clothing application. 


## References:

[1] https://medium.com/flutter-community/what-makes-flutter-such-a-powerful-popular-sdk-85cb550935b8#:~:text=The%20one%20feature%20of%20Flutter,multiple%20codes%20for%20different%20platforms.

[2] Aakanksha Tashildar, Nisha Shah, Rushabh Gala, Trishul Giri, Pranali Chavhan. APPLICATION DEVELOPMENT USING FLUTTER. 4SPPU, Department of Computer Engineering, Vishwakarma Institute of Information Technology, Pune, Maharashtra, India, 2020.

[3] Kuinam J. Kim , Hye-Young Kim. Information Science and Applications. ICISA, 2019 .

[4] P.K.V Jayananda ,D.H.D. Seneviratne , Dodampege L.N, Lakshani A.M.B , Pradeep Abeygunawardhana. Augmented Reality Based Smart Supermarket System with Indoor Navigation using Beacon Technology (Easy Shopping Android Mobile App).Department of Information Technology,Sri Lanka Institute of Information Technology , 2018.

[5] Philipp A. Rauschnabel, Reto Felix , Chris Hinsch. Augmented reality marketing: How mobile AR-apps can improve brands through inspiration, 2019.

[6] https://dart.dev/overview

[7] Vedat Can Ak. Implementation Of An Application Using Augmented Reality Environment.Master’s thesis,Yaşar University,2018.

[8] Sanni Siltanen.Theory and applications of marker-based augmented reality,Espoo,2012.

[9] Selcen Ozturkcan.Service innovation: Using augmented reality in the IKEA Place app.Journal of Information Technology Teaching Cases,2020.

[10] Gazi Erkan Bostancı. User Tracking Methods for Augmented Reality Applications in Cultural Heritage. School of Computer Science and Electronic Engineering University of Essex, 2013.

				   
