<h1>Software Requirements Specification <br> for <br> Online Grocery Shop </h1>

<p>Prepared by: <br> 
Md.Mushfiqur Rahman-1620003042 <br>
Tahia Tasnim - 1811155642 <br>
Sadia Khan - 1812379642 <br>
Moshiure-Rahman - 1812802042 <br>
<p>
Software Engineering - CSE327 <br>
Group- 04, Section-05<br>
Faculty: Md. Musfique Anwar <br>
North South University<br>
 
Date: 16/11/2021
</p>
<pre>
<h1>CONTENT</h1>
<p>
<b>Table of Contents</b>..............................................................................................................................2<br>
1.      <b>Introduction</b>........... ...............................................................................................................3<br>
1.1	Purpose................................................................................................................................3<br>
1.2     Intended Audience......................................................................................................................3<br>
1.3     Intended Use...........................................................................................................................3<br>
1.4     Product Scope..........................................................................................................................4<br>
1.5     Risk Definition........................................................................................................................4<br>
1.6     References.............................................................................................................................4<br>
2 .    <b>Overall Description</b>.....................................................................................................................5<br>
2.1	User Classes and Characteristics.......................................................................................................5<br>
2.2	User needs.............................................................................................................................5<br>
2.3     User Stories...........................................................................................................................6<br>
2.4	Operating Environment..................................................................................................................7<br>
2.5     Constraints............................................................................................................................7<br>
2.6	Assumptions............................................................................................................................8<br>
3       <b>Requirements</b>...........................................................................................................................8<br>
3.1	Functional Requirement.................................................................................................................8<br>
3.1.1	User Registration......................................................................................................................8<br>
3.1.2	Shop Registration and Shop page description............................................................................................9<br>
3.1.3	Product CRUD operation.................................................................................................................9<br>
3.1.4	Grocery Shop Searching Nearby..........................................................................................................9<br>
3.1.5	Product Search.........................................................................................................................9<br>
3.1.6	Add Product to the Shopping Cart and Wish List.........................................................................................9<br>
3.1.7	Customers verification before Product Delivery........................................................................................10<br>
3.1.8	Admin Module..........................................................................................................................10<br>
3.2     <b>Non functional Requirements</b>...........................................................................................................10<br>
3.2.1	Security Requirements.................................................................................................................10<br>
3.2.2	Performance Requirements..............................................................................................................11<br>
3.2.3	Ethical Requirements..................................................................................................................11<br>
3.2.4	Error Handling........................................................................................................................11<br>
</pre>
</p>

<h1>Chapter 1 </h1>
<h1>Introduction</b>
<p>How many calculations have to be reversed because of a lack of time? What you do not throw away one time becomes extremely valuable the next. The only way to meet everyday needs is to modify the way they change over time. Many of these calculations have been altered as a result of the coronavirus outbreak. As a result, demand for products at the top of the sales list in the internet market has plummeted, and stay in the middle row grocery products demand is at an all-time high. An online grocer is nothing more than a traditional supermarket or a grocery store that allows you to order online. Grocers' agendas are again dominated by online food retail, as more consumers turn to the Internet to purchase fresh foods and packaged goods. The providers use clever, customer-friendly techniques to "deliver the products".</p>

<h2>1.1 Purpose</h2>
<p>Going to the grocery store can be a hassle, especially if you are short on time and can only go when everyone else is. The grocery shop aspect can eat up a lot of your day, leaving you with less time to do other things. The purpose of this web application is to connect suppliers and customers on a large platform so that providers can quickly grow their sales and customers can buy their desired goods from the comfort of their own homes, saving time and making life easier. Many market analysts believe that online grocery shopping is a good concept that will continue to gain traction. Each small business gets more recognition on a web-based marketplace than when operating alone, which means more opportunities to increase sales. Customers also desire a variety of options before purchasing a product and prefer to order from home. As a result, providers will be able to reach a more significant number of customers, and customers will be able to access many grocery stores from anywhere using this platform.</p>

<h2>1.2 Intended Audience</h2>
<ul>
    <li>Developers</li>
    <li>Project Testers</li>
    <li>Marketing Department</li>
</ul>
<h2>1.3 Intended Use</h2>
<ul>
    <li><b>Developers:</b></li>
    <p>Developers can use this SRS to quickly understand what the project is about, which aspects they should concentrate on, which aspects they should        enhance, and whether there is any room for new features or functions in any upgrade.</p>
    <li>Project Testers</li>
    <p>This SRS can be used by testers to test software according to specifications. This will make testing more organized because testers will be able to quickly figure out where to look and what error or bug they should be looking for, thanks to SRS.</p>
    <li>Marketing Department</li>
    <p>This SRS can be used by the marketing department to understand what they want to advertise and what characteristics of the project will benefit clients or users.</p>
</ul>

<h2>1.4 Product Scope</h2>
<p>Online grocery shopping is an excellent solution to get the goods needed without going to the store. The products of several grocery stores will be available. Customers can log in, choose products and quantities, and then proceed to the order confirmation page. Following confirmation of the order, the grocery provider will receive an order notification and begin traveling to the customer's location with the grocery container. The method of payment will be online payment or cash on delivery. <br><br>
  Benefits of this web application:
              
1.	Customers will save time and have a more productive shopping experience.
2.	Customers can compare prices and save money by comparing prices. 
3.	Searching for what customers want and adding it to customers' online carts is simple with online ordering.
4.	Customers can keep an eye on what is in customer's shopping cart.  
5.	Another benefit of online grocery shopping is the option to make repeat purchases based on previous purchases.
</p>

<h2>1.5	Risk Definition</h2>
<p>
  
1.	The communication between the customers and the providers may be disrupted if the network connection is unreliable.
2.	The server cannot handle an excessive number of requests.
3.	A large number of customers using the server at the same time can cause it to crash.
4.	On-time delivery and supplier fails to deliver.
5.	System security and customers info security

</p>

<h2>1.6	Reference</h2>
        
<p>IEEE. IEEE Std 830-1998 IEEE Recommended Practice for Software Requirements Specifications. IEEE Computer Society, 1998.</p>


<h1>Chapter 2<h1>
<h1>Overall Description</h1>
<h2>2.1 User Classes and Characteristics<h2>

<p>
In the web application system, there will be three sorts of users:

 1. Administrators,
 2. Shop owners and
 3. Customers.

First and foremost, the administrator will have complete control and knowledge of the system. They can also add and remove products. The shop owner has access to the information about the shop and can edit it. The shop owner will be able to see the shop's current order requests and be able to accept or cancel them and view all order information. Customers can examine and update their personal information in addition to ordering grocery items online. They can see which orders are pending as well as those that have been received.


</p>


<h2>2.2 User Needs<h2>
<p>
In this corona epidemic, we are constructing this web application to let people conduct online grocery shopping without going out shopping, which will be fast and economical. First and foremost, customers should require the information before consuming anything from the system. Our Web application will include complete information on the product, including pricing, availability, and the actual store location. Searching for a Shop: Customers can search for a shop closer to them by entering their location. This will bring up all of the shop's details, including product availability. Customers can then place orders using their nearer shop personal id and product list. The customer has access to his personal information. Orders received by that customer up to this point will be displayed. Until now, orders in progress have been displayed. Once the order has been completed, the order will be immediately shifted to the received order. Customers can update his or her information. Customers can log out at any time.</p>

<h2>2.3 User Stories</h2>
<p>

<h3>1. As an user I might be a customer or a shop owner.</h3> 
<br>I'd like to register on the website. In order for me to be able to purchase and sell items.</br>
<br><B>Confirmation/Acceptance:</B> </br>
<br>• To sign up, I need an email address, a first and last name, a phone number, and a password.</br> 
<br>• After receiving administrative verification, my sign up procedure will be complete.</br> 
<h3>2. As an user I am a customer.</h3> 
<br>I'd want to look for shops that are closer to me. As a result, I'll be able to purchase my products as soon 
as feasible.</br> 
<br><B>Confirmation/Acceptance:</B></br> 
<br>• I am able to identify the store accessible in my region after joining up as a customer with my email 
address and using the search shop option.</br> 
<br>• I can see all of that shop's details here.</br> 
<h3>3. As an user I am a customer.</h3> 
<br>I want to give order and reviews. So that I may place essential orders and provide feedback on service.</br> 
<br><B>Confirmation/Acceptance:</B></br> 
<br>• I can see my nearby shop after joining up as a customer with a unique email.</br> 
<br>• I may order things using the store id and then leave a review once I have them.</br> 
<h3>4. As an user I am a small Grocery Shop Owner.</h3> 
<br>I'd want to view and update the personal information for my shop. So that I can keep my customers 
updated at all times.</br> 
<br><B>Confirmation/Acceptance:</B></br> 
<br>• After signing up as shop owner with an unique email, I can see my shop personal information and 
easily update it daily.</br> 
<br>• I can edit everything, including location, password, and grocery goods with prices, if I have the 
right password confirmation.</br> 
<h3>5. As an user I am a Grocery Shop Owner.</h3>
<br>I want to see my shop’s current order request. So that, I can accept & cancel the request.</br> 
<br><B>Confirmation/Acceptance:</B></br> 
<br>• I can view all of my current order requests after joining up as a shop owner with my email.</br> 
<br>• The customer will be notified if I confirm or cancel the request.</br> 
  
<h3>6. As an user I am a Grocery Shop Owner.</h3> 
<br>I'd want to see a record of all of my completed orders as well as customer bio data and reviews. 
So that I am always up to date on the state of my order and the status of my customer.</br> 
<br><B>Confirmation/Acceptance:</B></br> 
<br>• Before delivery after joining up as a provider with a unique email.</br> 
<br>• I can check my entire current order done list as well as customer relevant data.</br> 
<h3>7. As an user I am a Grocery Shop Owner.</h3> 
<br>I'd want to see the current order requests in my shop. As a result, I'll be able to accept or cancel the 
request.</br> 
<br><B>Confirmation/Acceptance:</B></br> 
<br>• I can view all of my current order requests after joining up as a shop owner with my email.</br> 
<br>• The customer will be notified if I confirm or cancel the request.</br> 
<h3>8. As an user I am an admin.</h3> 
<br>I'd want to connect between provider and the customer. As a result, they should continue to use our 
website.</br> 
<br><B>Confirmation/Acceptance:</B></br> 
<br>• Admins are assigned by the business owner and have access to the entire website via a user a 
user email and password.</br> 
<br>• Admin has access to everyone's profile information.</br>

</p>   

<h2>2.4 Operating Environment</h2>
<p>

 Operating environment for the online grocery shopping is listed below:
 1. Database: MySQL.
 2. Operating system: Windows/ Linux/ MAC.
 3. Back-end: PHP
 4. Front-end: HTML, CSS, Bootstrap, and JavaScript 

</p>

<h2>2.5 Constraints</h2>

<p>

1.   We have two months to complete the assignment.
2.   The PHP programming language will be used to create the web application.
3.   The developed system must run on Windows, which is the client's operating system.

</p>

<h2>2.6 Assumptions</h2>
<p>
As online grocery shopping will be a web-based platform, a good internet connection will be required   to use it. It will be presumed that the users have adequate internet access. Also, because smartphone access will be required, the user is presumed to be comfortable with smartphone usage. Users will be required to register using an email address; thus, it is assumed that they will do so. Because the user interface will be in Basic English, it is assumed that the user has a basic understanding of the language.

</p>

<h1>3. Requirements</h1>
<h1>3.1 Functional Requirements</h1>
<h2>3.1.1 User Registration</h2>
<p>
1. User as a Customer: Customers will have two options on the homepage: registration and login. Any customer who wishes to purchase a grocery product must first complete the registration process. Customers must give their first name, last name, email address, mobile number, user name, password, and confirm the password to complete the registration process. 
       
Confirmation: To authenticate the email, confirmation is necessary. If a customer provides a username or email address previously used by another customer, the customer must change it. If a customer successfully registered with valid information, the display message will be - Registration completed successfully. 

The following error message will be displayed if valid information is not provided- 
 
 1. A user already takes the username.
   2. The first name field is required.
   3. Please enter a valid email.
   4. The email field is required.
   5. The password field is required.
   6. The user name is required. 
 
If a customer attempts to log in after completing the registration process, the confirmation will include a valid password and username. The error message will be if valid information is not provided.
 
1. Invalid username, try again.
2. Invalid password, try again.  

2. User as a grocery shop owner: The alternatives are also available on the homepage for shop owners to register grocery shop. Shop owners must register in the same way as customers do.
 
3. User as an admin: To connect providers and customers, the administrator must also register. This web application allows the administrator to keep track of supplier and customer’s activity. 
</p>

<h2>3.1.2   Shop Registration and Shop page description</h2>
<p>
In the same way that customers need to register, shop owners must do so and need some valid information about grocery shops. The shop owner must enter the name of his shop, its address, phone number, and the categories of products available for purchase. Once the shop owner has completed the registration process, the shop owner needs to wait for access permission from an administrator. If the administrator authorizes access, the shop page will open with the information contained in the database. The shop owner can enter the product information, images, prices, and stock levels on the shop page. The shop owner can add several products to the database, and all of the information is saved. The shop owner can change or delete this information at any time. The owner will have to provide stock updates regularly. When a product's stock runs out, the system will display in the window that the product has been stocked out to the consumer. The customer will be able to see shop details and products on the shop page. When the shop owner logs in, his dashboard panel will display edit information, add product, modify a product, and remove product options.
</p>
    
<h2>3.1.3 Product CRUD operation</h2>
<p>       
In this web application, the system is going to use a MySQL database. The four basic programming operations of RDBMS are create, read, update and delete. Manipulate, read, insert, delete, and update data in tables using CRUD operations. Crud operation will assist the shop owner in changing products, updating product pricing, updating a product, and deleting a product.

</p>

<h2>3.1.4 Grocery Shop Searching Nearby</h2>
 <p>        
One of the advantages of online grocery shopping is locating essential daily groceries in a nearby superstore that will take less time to deliver for the service provider. Customers can find a shop closer to them by searching their location, and then they can access all of the shop's details.</p>




<h2>3.1.5 Product Search</h2>
  
<p>
There will be a search function on the homepage that allows the customer to find his preferred product and shop. The search function will take the user's input and filter out products for the customers to view. A product that is similar to the one customers are looking for will also be displayed. If a product is not available, a message such as "Product not found" will appear on the page.
</p>

<h2>3.1.6 Add product to the Shopping Cart and Wish List</h2>
 <p>
Customers will find the desired product on the homepage. Customers can add the desired product to their shopping cart and purchase it after finding it. Customers who want to buy a product but cannot do so due to financial constraints can add the product to their wish list and purchase it later.</p>

<h2>3.1.7 Customers Verification before Product Delivery</h2>
<p>
The owner of the shop will look for the customer's profile. Following the finding of the customer's profile, the store owner will send a verification email or phone call to the customer's phone number or email address. The transaction can be executed once the customer has been validated.</p>

<h2>3.1.8 Admin Module</h2>
<p>   
Admin has access to all customer and shop transactions, profiles, reviews, and information. All of the functionality in this web-based application can be controlled by the administrator. Admin has the authority to eliminate any shops that are inconvenient or violate privacy and policy.</p>

<h1>3.2 Non Functional Requirement</h1>

<h2>3.2.1 Security Requirements</h2>
<p>       
  
Security requirements of this web application system:
   
1. Protect users' personal information by encrypting.
2. The system will make use of a secure database.
3. Access control is a crucial part of data security since it determines who has access to and uses         system data and resources - displaying the appropriate content to the appropriate audience.
</p>
 


<h2>3.2.2 Performance Requirements</h2>
<p>    
How fast does the system react to user actions, and how long does a user have to wait for a particular process?

The answer to this question determined how fast the system is. The system must not work automatically. Accumulate a large number of users. Any interaction response must appear on the screen within 3 seconds.</p>

<h2>3.2.3 Ethical Requirements</h2>
<p>
Ethical requirements of the system:
            
1.	Providing equal and fair opportunities for all shop owners to promote and sell their wares.
2.	Providing customers with the points they deserve.
3.	Customer purchase history is kept private.
</p>

<h2>3.2.4 Error Handling</h2>
<p>
The operating system must handle predicted and unexpected failures to prevent data loss and prolonged downtime. If a user enters incorrect data, the system will handle the exception instead of closing down.</p>  
    







