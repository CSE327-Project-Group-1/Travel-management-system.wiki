# **Tourist Guide Website**
## **Software Requirement Specification**

## **1. Introduction**
### **1.1 Purpose:**
This website deals with the problems that a person faces when planning to go out on a tour. For example – hotel reservation, Hotel facilities and Guide Selection, etc. For our project, we propose the development of a web-based tourist guide website, which provides the user with fast and reliable communication between the agency and customers. It lets the user manage destinations and custom routes, book tickets online for both vehicles and hotels, and makes it easier and beneficial for customers and service providers altogether. 

### **1.2 Intended Audience:**
1. Everyone who loves traveling
2. Travel agencies
3. Restaurants
4. Hotel managers.

### **1.3 Intended Use:**
1. Travelers can use it to choose their packages which will include destinations, hotels, restaurants, etc.
2. Travel agencies will organize the packages which will include guides, hotels, prices, etc.
3. Restaurant authorities can add their restaurant details which will include food pictures, price, etc.
4. Hotel managers can contact the travel agencies to add their hotels to the packages.
			 
### **1.4 Product Scope:**
The goal of our project is to make traveling a lot easier and less time-consuming and as hassle-free as possible. It becomes easier for travelers if they can book transport, hotels from only one website for their trip. Here, they get the facility of booking not only bus tickets but also air tickets! As we know, many tourists visit Bangladesh each year but they do not know much about our country. By using our website, they can explore many attractive places and can visit them instantly by choosing any of our ready-made packages.  In our project we will build a dynamic website where a user can choose his destination package, he can also book tickets along with hotels. We have assigned a guide with each tour package. In our project, we will also include the food options so that a user does not face any food issues in his selected tour package. The information we provided on our website, is easily understandable. Anyone can use our website without any trouble.

### **1.5 Risk Definitions:**
Website hacking and unprotected web services are the main risks of this project. There are many hackers who can breach the network of a website. SQL injection is also dangerous because hackers may get access to a database and steal the information of the user and the administrator of the website.


## **2. Overall Description**
### **2.1 User Classes and Characteristics:**
For our project, we are considering four user classes. They are-
1. Traveler
2. Hotel manager
3. Travel agencies and 
4. Restaurant manager

Travelers and hotel managers are our primary users. Travel agencies and restaurant managers are the secondary classes. Here we’ll explain the characteristics of each user class.

**Primary Users:**
1. Traveler: Travelers are our main focus in this project. We’ve designed this project, especially thinking of the advantages of the travelers. We’ve listed out the possible necessities they’ll face while they travel. We tried to include all those facilities in different features. Through our website, they’ll get a complete package of services by signing up on it. They can choose a hotel manager and book rooms for them. They can also get help from travel agencies who can help with information and provide travel vehicle services. The travelers can also get food services through different restaurants that use our website. They can choose from their menu and make online purchases delivered to their requested destination.

2. Hotel Manager: Hotel managers are another primary user. A significant section of their customer will use our services. Also, due to being a user of our website, they’ll get more online booking offers. The travelers will choose hotel managers through us and the hotel managers will approve their booking confirmation. They’ll also update the vacant room numbering for the users to see. Basically, they’ll be in charge of handling all the facilities the hotel would provide the travelers.

**Secondary Users:**
1. Travel agencies: For the ease of the travelers, we’ve included travel agencies in our service system. Travelers sometimes require more information regarding the places they plan to visit. Travel agencies can help them with this. They can answer all their queries online through our website. They can help travelers with providing travel routes and vehicles. If needed they can also provide travel guides if the traveler requests.

2. Restaurant Manager: Restaurant managers will be in charge of providing the travelers with their food items. Travelers will choose from their menu dashboard and will make the purchase. The menu dashboard will provide details about their food and services. If they add any new food to their menu they can add, upload or update the menu. 


### **2.2 User Needs:**
We have 4 types of user classes using our service. They all have different purposes and needs. The primary and most important class is the travelers. The whole concept of this website was to make the traveling experience more thrilling and enjoyable for the users. It’ll make traveling a lot easier considering travelers has to categorize a lot of necessities. They’ve to calculate the hotel booking cost, vacancy, weather, travel cost, food expense, and many other things.
It’s quite hectic to gather all the information scattered all over. But from our website, the traveler can make a close range to an accurate guess of the whole cost they’ll need for a journey. All the facilities they’ll need will be gathered in one place. Our other users like hotel managers, restaurant managers, and travel agencies will get more customers by using our website. There will be less chance of scamming for all users. In short, this will be a platform that’ll cover the necessities of travelers by providing all the facilities needed for traveling. Similarly, the travel agencies, hotel managers, and restaurants will get more customers for their business.

### 2.3 Operating Environment:
1. HTML
2. CSS
3. PHP
4. Laravel

### **2.4 Constraints:**
1. We are trying to create a website. So we have to learn laravel language to use as a framework.
2. We have basic knowledge about HTML, CSS, PHP, JS. So, now we will try to gather more knowledge about these languages.
3. We will try to show some progress every week.

### **2.5 Assumptions:**
1. All users will have a stable internet connection, usable device, and browser.
2. All users will have valid information.
3. Travel agencies as users will have to have knowledge of the cities and tourist spots.
4. Restaurant managers and hotel managers as users will have to keep updating their services.


## **3. Requirements**
### **3.1 Functional Requirements:**

#### **Use story 1:**
Mr. X suddenly got a 3-day vacation. He wants to go on a trip with his family. Now, he has to do:
1. First of all, he has to create an account using his name, email, address, phone number, password, etc. If any info isn’t fulfilling our requirements, he will be redirected to the signup page again. If he successfully creates an account, he will be redirected to the tourist dashboard where he will see options like search, profile, booking history, etc.
2. If he already has an account, he can log in simply using email and password. If he fails to log in, he will be redirected to the login page again. If he successfully login, he will see the tourist dashboard.
3. Search for his preferable places on the travel management site. From the results he gets, he can choose any package he likes and then book that and complete the payment. 
4. He can simply see the available packages and then choose any of them based on his budget and other preferences.

#### **Use story 2:**
Mr. X is new in this country. He wants to know about the attractive tourist spots in Bangladesh and wants to visit one of them. But he is looking for a discount because he has a low budget.  
1. To have a discount, first of all, he has to create an account using his name, email, address, phone number, password, etc. If he already has an account, he can’t have the discount offer.
2. He can find the description of many attractive places in Bangladesh on the travel management site and book one according to his budget.
3. He can book any of the packages without thinking too much about the budget because he will get a 15% discount on his first booking.

#### **Use story 3:**
Mr. X is a tourist who already has an account. Now he wants to eat something but due to being new in that area, he doesn’t know about restaurants. Now, he can:
1. Click the restaurant option viewing in the dashboard.
2. There he can find, restaurants situated in that city, from there he can choose any restaurant of his choice.
3. There he can find many foods and order them.

#### **Use story 4:**
Mr. X is an agency owner who also owns the travel management site. He needs a regular update from the site. 
1. First of all, he has to create an account using his name, email, address, phone number, password, etc. If any info isn’t fulfilling our requirements, he will be redirected to the signup page again. If he successfully creates an account, he will be redirected to the tourist dashboard where he will see options like search, profile, booking history, etc.
2. If he already has an account, he can log in simply using his email and password. If he fails to login, he will be redirected to the login page again. If he successfully login, he will see the tourist dashboard.
3. He can get transaction details from the transactions table to calculate profits. 
4. He can get booking details from the database to pass those to the hotel and transport authority.

#### **Use story 5:**
Mr. X is a tourist guide. He guides the travelers to explore the tourist places.  He uses our website to find his assigned task through tour packages. 
1. At first, he has to sign up where he will provide his personal information for example - his name, address, phone number and email.
2. After signing up. he can now sign in to his account by providing his email and password. In his account he will see his profile. where he can upload his picture and give his personal information. He can update his personal information if it is needed
3. In the account there is one dashboard where he will find his tour packages, he will see which traveler has hired him by tour packages

#### **Use story 6:**
Mr. X is a restaurant owner near city M. city M is a popular tourist spot nowadays. Lots of people come to visit this city every year, especially during the winter season. But due to having many competitors and the new online food services he seems to fall behind on attracting customers. But he can use our website to fill this gap. What he can do is-
1. He can register to our website where he’ll have to create an account by providing necessary basic information about himself and his restaurant. He’ll need to sign up by providing his email id, password, phone number, restaurant location, personal address, etc.
2. Once he gets registered to our website as a user, he’ll be able to present his menu to our website dashboard. He can add newer items, their price, and ingredients in the dashboard detail section. If needed they can add more and update the dashboard. If customers make an order through our website they’ll be notified through their account. 
This way Mr. X will get customers through our source as well.

#### **Use story 7:**
Ms. X has come to visit a tourist spot Y. She wants to enjoy her dinner at the hotel she’s staying at. But she’s not fond of the hotel food. She prefers food from restaurant M. But leaving so late at night to get dinner could be troublesome for her. What she can do is- 
1. She can enter our website through her profile and choose restaurant M.
2. She goes to restaurant M's menu and orders her dinner and pays the bill online. She chooses the home delivery option.
3. The food gets delivered to her hotel reception. So, she can collect it from there or ask hotel staff to get it for her.

#### **Use story 8:**
Mr. X is a tourist who already has an account and would like to make the payment after booking a package Y. What he can do is-
1. He will be able to pay in two ways. After booking a package, Mr. X will go directly to the payment page 
2. Here he will find two options. one offline payment and the other online payment. 
3. If Mr. X wants to pay online, he will find two options. One is payment through bkash and another one is paying from bank account. He can use his 
        preferable options.

### **3.2 Non-Functional Requirements:**
1. **Performance:** We are building a dynamic website. we will make sure it has a great response time, perform faster than other websites.
2. **Safety:** On our website, we will provide strong security so third parties could not make any differences there.
3. **Security:** The users of our service will have strong password requirements that they must fulfill. As all the given information will be  
             confidential to us there won’t be any breaching of the rules and regulations. This way the profiles will be secure to the users. We’ll 
             follow strict protocols to fend off any cyberattack that may come to our website.
4. **Quality:** As the admin of our website, we’ll try to maintain the qualities of our services to the best. We’ll ensure that the users are able to 
            use all the features to their advantage. We’ll also try to regularly update and add more features in the future. We’ll pay attention to the 
            customer reviews as well. So that we can determine which sectors we must improve for our users.
