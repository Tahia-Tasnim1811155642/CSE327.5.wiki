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
<b>Table of Contents</b>..........................................................................................2<br>
1.      <b>Introduction</b>........... ...........................................................................3<br>
1.1	Purpose............................................................................................3<br>
1.2     Intended Audience..................................................................................3<br>
1.3     Intended Use.......................................................................................3<br>
1.4     Product Scope......................................................................................4<br>
1.5     Risk Definition....................................................................................4<br>
1.6     References.........................................................................................4<br>
2 .    <b>Overall Description</b>.................................................................................5<br>
2.1	User Classes and Characteristics...................................................................5<br>
2.2	User needs.........................................................................................5<br>
2.3     User Stories.......................................................................................6<br>
2.4	Operating Environment..............................................................................7<br>
2.5     Constraints........................................................................................7<br>
2.6	Assumptions........................................................................................8<br>
3       <b>Requirements</b>.......................................................................................8<br>
3.1	Functional Requirement.............................................................................8<br>
3.1.1	User Registration..................................................................................8<br>
3.1.2	Product Search.....................................................................................7<br>
3.1.3	Add product to the shopping cart and view cart.....................................................7<br>
3.1.4	Update Shopping Cart...............................................................................7<br>
3.1.5	Add product to the Wishlist and View Wishlist......................................................8<br>
3.1.6	Delete Wishlist Product............................................................................8<br>
3.1.7	Place Order/Checkout...............................................................................8<br>
3.1.8	Add and Update Product.............................................................................9<br>
3.1.9   Delete Product.....................................................................................9<br>
3.2.0   View Order details.................................................................................9<br>
3.2.1   Update Order Status................................................................................10<br>
3.2     <b>Non functional Requirements</b>........................................................................10<br>
3.2.1	Security Requirements..............................................................................10<br>
3.2.2	Performance Requirements...........................................................................10<br>
3.2.3	Ethical Requirements...............................................................................10<br>
3.2.4	Error Handling.....................................................................................11<br>
</pre>
</p>

<h1>Chapter 1 </h1>
<h1>Introduction</b>
<p align="justify">How many calculations have to be reversed because of a lack of time? What you do not throw away one time becomes extremely valuable the next. The only way to meet everyday needs is to modify the way they change over time. Many of these calculations have been altered as a result of the coronavirus outbreak. As a result, demand for products at the top of the sales list in the internet market has plummeted, and stay in the middle row grocery products demand is at an all-time high. An online grocer is nothing more than a traditional supermarket or a grocery store that allows you to order online. Grocers' agendas are again dominated by online food retail, as more consumers turn to the Internet to purchase fresh foods and packaged goods. The providers use clever, customer-friendly techniques to "deliver the products".</p>

<h2>1.1 Purpose</h2>
<p align="justify" margin-right="30px">Going to the grocery store can be a hassle, especially if you are short on time and can only go when everyone else is. The grocery shop aspect can eat up a lot of your day, leaving you with less time to do other things. The purpose of this web application is to connect customers on a large online platform so that customers can buy their desired goods from the comfort of their own homes, saving time and making life easier. Many market analysts believe that online grocery shopping is a good concept that will continue to gain traction. Each small business gets more recognition on a web-based marketplace than when operating alone, which means more opportunities to increase sales. Customers also desire a variety of options before purchasing a product and prefer to order from home. As a result, providers will be able to reach a more significant number of customers, and customers will be able to purchase products easily by using this platform.</p>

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
<p align="justify">Online grocery shopping is an excellent solution to get the goods needed without going to the store. The products of the grocery stores will be available. Customers can log in, choose products and quantities, and then proceed to the order confirmation page. Following confirmation of the order, the grocery provider will receive an order notification and begin traveling to the customer's location with the grocery. The method of payment will be online payment or cash on delivery.</p><br>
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


<h1>Chapter 2</h1>
<h2>Overall Description</h2>
<h2>2.1 User Classes and Characteristics</h2>
<p align="justify">In the web application system, there will be two sorts of users:

 1. Shop owner/Admin
 2. Customers.

</P>
<p align="justify">First and foremost, the shop owner/admin will have complete control and knowledge of the system. Shop owner/admin can add, delete and update products. The shop owner has access to the information about the shop and can edit it. The shop owner will be able to see the shop's current order requests and be able to accept or cancel them and view all order information. Customers can examine and update their personal information in addition to ordering grocery items online. Customers can see his/her orders status whether orders are pending or have been received. Customers can make a product wish list for later purchases or if the product is out of stock.

</p>


<h2>2.2 User Needs<h2>
<p align="justify">In this corona epidemic, we are constructing this web application to let people conduct online grocery shopping without going out shopping, which will be fast and economical. First and foremost, customers should require the information before consuming anything from the system. Our Web application will include complete information on the product, including pricing, availability, and the store location and information. The customer has access to his personal information. Orders received by that customer up to this point will be displayed, orders in progress have been displayed. Once the order has been completed, the order will be immediately shifted to the received order. Customers can update his or her information. Customers can log out at any time.</p>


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
<p align="justify">As online grocery shopping will be a web-based platform, a good internet connection will be required to use it. It will be presumed that the users have adequate internet access. Also, because smartphone access will be required, the user is presumed to be comfortable with smartphone usage. Users will be required to register using an email address; thus, it is assumed that they will do so. Because the user interface will be in Basic English, it is assumed that the user has a basic understanding of the language.</p>

<h1>3. Requirements</h1>
<h1>3.1 Functional Requirements</h1>
<h3>3.1.1 User Registration/Login</h3>
<p><b>1. User as a Customer:</b> Customers will have two options on the homepage: registration and login. Any customer who wishes to purchase a grocery product must first complete the registration process.</p>

<h3>Confirmation:</h3>
   <ul>
       <li>To register, customers need an email address, customers name, password and confirmation password.</li>
       <li>After providing the information of registration, customers will get a confirmation message.</li>
       <li>Customers will be able to log in and log out of the system.</li>
       <li>User as Shop owner/Admin: To connect with customers, Admin also needs to register. </li>
   </ul>

<p><b>2.User as Shop owner/Admin:</b>To connect with customers, Admin also need to register.</p>
 
<h3>Confirmation:</h3>
   <ul>
        <li>To register, Admin needs an email address, user name, password, and confirmation password. </li>
        <li>After providing the information of registration, Admin will get a confirmation message.</li>
        <li>Admin will be able to log in and log out of the system. </li>
   </ul>

   

<h3>3.1.2 Product Search</h3>

<p>There will be a search function on the homepage that allows the customer to find his preferred product.</p>

<h3>Confirmation:</h3>
   <ul>
       <li>After signing up as a customer, or a visitor without signing up, users will find a search option.</li>
       <li>Customer needs to type the valid product name and press the search button to search product.</li>
       <li>Customers will be able to see search products.</li>
       <li>If the product is not found, no product found confirmation message will show.</li>
   </ul>

<h3>3.1.3 Add product to the Shopping Cart and View Cart</h3>
 
<p>Customers will find the desired product on the homepage. Customers can add the desired product to their shopping cart and purchase it after finding it.</p>
<h3>Confirmation:</h3>
 
 <ul>
    <li>After signing up as a customer, or a visitor without signing up, customers/visitors will find a search option to find products or users will find  products from the shop.</li>
    <li>After selecting the products, users need to press Add to cart button.</li>
    <li>If the product is added to the shopping cart, a confirmation success message will display.</li>
    <li>Customers will be able to view the shopping cart.</li>
 </ul>

<h3>3.1.4 Update Shopping Cart</h3>

<p>Before checkout, a customer can update his/her shopping cart. A customer can increase or decrease product quantity, delete product from the shopping cart. So that, customers can find better flexibility and get their desired product.</p>

<h3>Confirmation:</h3>
<ul>
     <li> After adding a product to the shopping cart, customers need to press the increment or decrement button to increase or decrease product quantity.</li>
     <li>Quantity increase or decrease (success), the change of quantity will display.</li>
     <li>After adding a product to the shopping cart, customers need to press the delete button to delete a product from the shopping cart. </li>
     <li>Deleted (success), product deleted confirmation message will display.</li>
</ul>

<h3>3.1.5 Add product to the Wishlist and View Wishlist</h3>
<p>Customers who want to buy a product but cannot do so due to out-of-stock or financial constraints can add the product to their wish list and purchase it later.</p>

<h3>Confirmation:</h3>
<ul>
    <li>After signing up as a customer, or a visitor without signing up, customers/visitors will find a search option to find products or users will find products from the shop.</li>
    <li>After selecting the products, users need to press Add to wishlist button.</li>
    <li>If the product is added to the wishlist, a confirmation success message will display.</li>
    <li>Customers will be able to view the wishlist.</li>
</ul>


<h3>3.1.6 Delete Wishlist Product</h3>

<p>A customer can delete his/her wishlist product, according to their desired product.</p>

<h3>Confirmation:</h3>
<ul>
 <li>After adding a product to the wishlist, customers need to press the delete button to delete a product from the wishlist.</li> 

 <li>Deleted (success) - product deleted from wishlist confirmation message will display.</li>

<li>Customers will be able to see new view new wishlist.</li>
</ul>


<h3>3.1.7 Place Order/Checkout</h3>

<p>A customer can place an order after confirmation of adding to the product to the shopping cart.</p>

<h3>Confirmation:</h3>

<ul>
<li>To place an order/Checkout, a customer needs to register and login confirmation.</li>

<li>To place an order/Checkout, a customer need to provide billing details to place an order.</li>

<li>After placing an order, confirmation message will display.</li>
</ul>

<h3>3.1.8 Add and Update Product</h3>

<p>This feature is available only for the admin. Only the admin can add products and update details of the product in the database.</p>

<h3>Confirmation:</h3>
<ul>
<li>An Admin need to registration and login to the admin dashboard.</li>

<li>To add a product, an admin needs to click add product button and fill out product details.</li>

<li>Product Add (Success) – “Product is added successfully”. Product Add (Fail) – “Product is not added”.</li>

<li>To update a product, an admin needs to click the update product button and update product details.</li>

<li>Product Update (Success) – “Product is updated successfully”. Product Update (Fail) – “Product is not updated”.</li>
</ul>


<h3>3.1.9 Delete Product</h3>

<h3>Confirmation:</h3>
<p>This feature is available only for the admin. Only the admin can delete products from the database.</p>
<ul>
<li>An Admin needs to register and log in to the admin dashboard.</li>

<li>To delete a product, an admin needs to click the delete button.</li>

<li>Deleted (Success) – “Product is deleted successfully”.</li> 
</ul>

<h3>3.2.0 View Order details</h3>

<p>This feature is available only for the admin. Only the admin can view order details from the database.</p>

<h3>Confirmation:</h3>
<ul>
 <li>An Admin needs to register and log in to the admin dashboard.</li>
 <li>To view order details, an admin needs to click the view orders button to initiate view order tables.</li>
 <li>Admin will be able to see view order details.</li>
</ul>











 





<h1>3.2 Non Functional Requirement</h1>

<h2>3.2.1 Security Requirements</h2>
<p>       
  
Security requirements of this web application system:
   
1. Protect users' personal information by encrypting.
2. The system will make use of a secure database.
3. Access control is a crucial part of data security since it determines who has access to and uses         system data and resources - displaying the appropriate content to the appropriate audience.
</p>
 
<h2>3.2.2 Performance Requirements</h2>
<p align="justify">How fast does the system react to user actions, and how long does a user have to wait for a particular process?The answer to this question determined how fast the system is. The system must not work automatically. Accumulate a large number of users. Any interaction response must appear on the screen within 3 seconds.</p>

<h2>3.2.3 Ethical Requirements</h2>
<p>
Ethical requirements of the system:
            
1.	Providing equal and fair prices for all customers.
2.	Providing customers with the points they deserve.
3.	Customer purchase history is kept private.
</p>

<h2>3.2.4 Error Handling</h2>
<p>
The operating system must handle predicted and unexpected failures to prevent data loss and prolonged downtime. If a user enters incorrect data, the system will handle the exception instead of closing down.</p>  
    







