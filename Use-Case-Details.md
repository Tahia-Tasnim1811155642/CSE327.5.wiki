<h1>Use Case Details</h1>
<h1>Title: Registration and login </h1>
<h3>Actor: Customer, Provider, System</h3>
<h3>Scenario:</h3>
<ol>
     <li>Users need to register first with a personal email and password.</li>
     <li>Users get email and password confirmation.</li>
     <li>After registration, users need to log in with that personal email and password.</li>
     <li>Users can view the login page.</li>
</ol>

<h3>Precondition:</h3>
<ol>
    <li>Users have devices that support internet service.</li>
    <li>Users have an internet connection.</li>
    <li>Users are familiar with web browsing and can interact with websites.</li>
</ol>

<h3>Postcondition:</h3>
<ol>
    <li>Successful: Users can register and log in</li>
    <li>Unsuccessful: Users are unable to access the website after registering or logging in due to a server issue or high traffic.</li>
    <li>Unsuccessful: Because of putting the wrong password, users might not get access to the web page.</li>
    <li>Exception: Reload the page or stay on the same page in case of an error.</li>
</ol>

<h3>Exception:</h3>
<ol>
    <li>Too many server requests are not controllable for the server.</li>
    <li>Too many users at the same time can cause server traffic.</li>
    <li>Handling too many users requests at the same time can slow down the server.</li>
    <li>Incorrect email.</li>
    <li>Incorrect password.</li>
    <li>No database connection.</li>
</ol>

<h1>Title: Search Shop</h1>
<h3>Actor: Customer, Admin</h3>
<h3>Scenario:</h3>

<ol>
    <li>In the web page user will be able to see an option for searching shop in their area.</li>
    <li>The shop list contains all information of shops including shop codes</li>
    <li>Users can give orders using that shop code.</li>
</ol>

<h3>Precondition:</h3>
<ol>
    <li>Users can read and write English.</li>
    <li>Users have devices that support internet service.</li>
    <li>Users have internet connection.</li>
    <li>Users are familiar with web browsing and can interact with website.</li>
</ol>

<h3>Postcondition:</h3>
<ol>
    <li>Successful: Users can find shops available in their area and all information of that shop in the shop list</li>
    <li>Unsuccessful: User can’t access to the shop list not can find shops available in that area</li>
    <li>Exception: Reload the page or stay on the same page in case of an error.</li>
</ol>

<h3>Exception:</h3>
<ol>
    <li>Too many server request is not controllable for the server.</li>
    <li>Too much user at a same time can cause server traffic.</li>
    <li>User Input error.</li>
    <li>No database connection.</li>
</ol>

<h1>Title: View Product</h1>
<h3>Actor: Customer, Provider, System</h3>
<h3>Scenario:</h3>
<ol>
    <li>Users need to register first with a personal email and password.</li>
    <li>Users get email and password confirmation.</li>
    <li>After registration, users need to log in with that personal email and password.</li>
    <li>After logging in customer can view the product page to purchase a product, the provider can view which product he/she add to sell, admin can view    from the dashboard which product the provider sells.</li>
</ol>

<h3>Precondition:</h3>
<ol>
    <li>Users have devices that support internet service.</li>
    <li>Users have an internet connection.</li>
    <li>Users are familiar with web browsing and can interact with websites.</li>
</ol>

<h3>Postcondition:</h3>
<ol>
    <li>Successful: Users can view the required page.</li>
    <li>Unsuccessful: Because of putting the wrong password, users might not get access to the web page.</li>
    <li>Exception: Reload the page or stay on the same page in case of an error.</li>
</ol>

<h3>Exception:</h3>
<ol>
    <li>Too many server requests are not controllable for the server.</li>
    <li>Too many users at the same time can cause server traffic.</li>
    <li>Handling too many users requests at the same time can slow down the server.</li>
    <li>Incorrect email.</li>
    <li>Incorrect password.</li>
    <li>No database connection.</li>
</ol>

<h1>Title: Search Product</h1>
<h3>Actor: Customer</h3>
<h3>Scenario:</h3>
<ol>
     <li>Customer has to navigate to the product page to conduct the search.</li>
     <li>Customer can search by the product name.</li>
</ol>

<h3>Precondition:</h3>
<ol>
     <li>Customer must be logged in to the web application</li>
     <li>Customer must be on the specific page where he can conduct the search.</li>
     <li>Customer must press the required button for the results to load.</li>
</ol>

<h3>Post condition:</h3>
<ol>
    <li>Successful: Customer gets the desired search results.</li>
    <li>Unsuccessful: Customer does not get any results and sees an error message.</li>
    <li>Exception: Stay on the same page and display all products.</li>
</ol>
<h3>Exception:</h3>
<ol>
    <li>No database connection.</li>
    <li>Search button functionality is faulty.</li>
    <li>Users input error.</li>
</ol>

<h1>Title: Add to Cart</h1>
<h3>Actor: Customer</h3>
<h3>Scenario:</h3>
<ol>
    <li>Customer has to navigate to the product page to add product to the cart.
    <li>Customer can add product to the cart by filling up the quantity input field and pressing the add to cart button.
    <li>Check if the product stock is equal or more than the required quantity or not.</li>
</ol>
<h3>Precondition:</h3>
<ol>
    <li>Customer must be logged in to the web application.</li>
    <li>Customer must be on the page.</li>
    <li>Customer must press the add to cart button after filling the quantity input field.</li>
</ol>
<h3>Postcondition:</h3>
<ol>
    <li>Successful: The page will reload and the product will be added to the cart.</li>
    <li>Unsuccessful: The page will reload and an error message will be shown (i.e. Product not available in required quantity).</li>
    <li>Exception: Stay on the same page and display all products.</li>
</ol>
<h3>Exception:</h3>
<ol>
    <li>No database connection.
    <li>Add to cart button is faulty.
    <li>Too many users at the same time can cause server traffic.
    <li>Users input error.
</ol>

<h1>Title: Remove from Cart</h1>
<h3>Actor: Customer</h3>
<h3>Scenario:</h3>
<ol>
    <li>Customer has to navigate to the cart page to remove product from the cart.</li>
    <li>Customer can remove product from the cart by pressing delete button.</li>
</ol>
<h3>Precondition:</h3>
<ol>
    <li>Customer must be logged in to the web application.</li>
    <li>Customer must be on the page.</li>
    <li>Customer must press delete button to delete product.</li>
</ol>
<h3>Post condition:</h3>
<ol>
    <li>Successful: The page will reload and the product will be deleted from the cart.</li>
    <li>Unsuccessful: The page will reload and an error message will be shown (i.e. Product not deleted).</li>
    <li>Exception: Stay on the same page and display all product.</li>
</ol>
<h3>Exception:</h3>
<ol>
    <li>No database connection.</li>
    <li>Delete button is faulty or not working.</li>
    <li>Too many users at the same time can cause server traffic.</li>
    <li>Users input error.</li>
</ol>

<h1>Title: Update Quantity</h1>
<h3>Actor: Customer</h3>
<h3>Scenario:</h3>
<ol>
    <li>Customer has to navigate to the cart page to update quantity from the cart.</li>
    <li>Customer can update quantity from the cart by pressing Update quantity button.</li>
</ol>
<h3>Precondition:</h3>
<ol>
     <li>Customer must be logged in to the web application.</li>
     <li>Customer must be on the page.</li>
     <li>Customer must press update button to update quantity product.</li>
</ol>
<h3>Postcondition:</h3>
<ol>
    <li>Successful: The page will reload and the product quantity will be updated.</li>
    <li>Unsuccessful: The page will reload and an error message will be shown (i.e. Product not updated).</li>
    <li>Exception: Stay on the same page and display all product.</li>
</ol>
<h3>Exception:</h3>
<ol>
    <li>No database connection.</li>
    <li>Quantity update button is faulty or not working.</li>
    <li>Too much user at a same time can cause server traffic.</li>
    <li>Users input error.</li>
</ol>

<h1>Title: Wishlist Manage</h1>
<h3>Actor: Customer</h3>
<h3>Scenario:</h3>
<ol>
     <li>Customer has to navigate to the product page to add product to the wishlist</li>
     <li>Customer can add product to the wishlist from the product by pressing add to wishlist button.</li>
</ol>
<h3>Precondition:</h3>
<ol>
    <li>Customer must be logged in to the web application.</li>
    <li>Customer must be on the page.</li>
    <li>Customer must press add to wishlist button to add product to the wishlist.</li>
</ol>
<h3>Post condition:</h3>
<ol>
     <li>Successful: The page will reload and the product will be added to the wishlist.</li>
     <li>Unsuccessful: The page will reload and an error message will be shown (i.e. Product not added to the wishlist).</li>
     <li>Exception: Stay on the same page and display all product.</li>
</ol>
<h3>Exception:</h3>
<ol>
     <li>No database connection.</li>
     <li>Add to wishlist button not working.</li>
     <li>Too much user at a same time can cause server traffic.</li>
     <li>Users input error.</li>
</ol>

<h1>Title: Place Order</h1>
<h3>Actor: Customer</h3>
<h3>Scenario:</h3>
<ol>
     <li>Customer has to navigate to the checkout page to place an order.</li>
     <li>Customer need to full fill address and personal details to place an order.</li>
</ol>
<h3>Precondition:</h3>
<ol>
     <li>Customer must be logged in to the web application.</li>
     <li>Customer must be on the page.</li>
     <li>Customer must press checkout button to place an order.</li>
</ol>
<h3>Post condition:</h3>
<ol>
     <li>Successful: The page will reload and it will take to address and personal details fill up form page to place an order.</li>
     <li>Unsuccessful: The page will reload and an error message will be shown (i.e. Product not add to the cart).</li>
     <li>Exception: Stay on the same page.</li>
</ol>
<h3>Exception:</h3>
<ol>
     <li>No database connection.</li>
     <li>Checkout button not working.</li>
     <li>Too much user at a same time can cause server traffic.</li>
     <li>Users input error.</li>
</ol>

<h1>Title: Check receive orders</h1>
<h3>Actor: Admin, Customer, Provider</h3>
<h3>Scenario:</h3>
<ol>
     <li>Users can check receive orders.</li>
</ol>

<h3>Precondition:</h3>
<ol>
     <li>Users must be logged in to the web application.</li>
     <li>Users must be on the page.</li>
     <li>Users have internet connection.</li> 
     <li>Users are familiar with web browsing and can interact with website.</li>
</ol>
<h3>Postcondition:</h3>
<ol>
     <li>Successful: Users can check receive orders</li>
     <li>Unsuccessful: Due to server problem the users can’t check running orders</li>
     <li>Exception: Stay on the same page.</li>
</ol>

<h3>Exception:</h3>
<ol>
     <li>Too many server request is not controllable for the server.</li>
     <li>Too much user at a same time can cause server traffic.</li>
     <li>User Input error.</li>
     <li>No database connection.</li>
</ol>

<h1>Title: Check Orders Status</h1>
<h3>Actor: Admin, Customer, Provider</h3>
<h3>Scenario:</h3>
<ol>
    <li>Customer & provider can see his/her order status list.</li>
    <li>For admin, they can get access to see all the done order list of this server.</li>
    <li>Admin, provider can see all the order related information.</li>
</ol>

<h3>Precondition:</h3> 
<ol>
    <li>Users have devices that support internet service.</li>
    <li>Users have internet connection.</li>
    <li>Users are familiar with web browsing and can interact with website.</li>
    <li>User has register on the system.</li>
    <li>Customer must be logged in to the web application.</li>
    <li>Customer must be on the page.</li>
</ol>
<h3>Post condition:</h3>
<ol>
    <li>Successful: User can get information successfully.</li>
    <li>Unsuccessful: Due to the server, the problem user can’t request. User can see an error message and the system are asking for a try again.</li>
    <li>Exception: Stay in the same page if possible.</li>
</ol>

<h3>Exception:</h3>
<ol> 
     <li>Too many users at the same time can cause server traffic.</li>
     <li>Users input error.</li>
     <li>No database connection.</li>
</ol>

<h1>Title: Check personal Information</h1> 
<h3>Actor: User (Admin, Customer, Provider)</h3>
<h3>Scenario:</h3>
<ol>
     <li>User can get his/her personal information.</li>
     <li>Admin can also get own and other personal information.</li>
     <li>User have to log into the system.</li>
     <li>Users need to navigate the profile info page.</li> 
</ol>

<h3>Precondition:</h3>
<ol>
     <li>Users have devices that support internet service.</li>
     <li>Users have internet connection.</li>
     <li>Users are familiar with web browsing and can interact with website.</li>
     <li>Users must be logged in to the web application.</li>
     <li>Users must be on the page.</li>
</ol>

<h3>Post condition:</h3>
<ol>
     <li>Successful: User can get personal information.</li>
     <li>Unsuccessful: Due to server problem user can see an error message and the system will ask to a try again.</li>
     <li>Exception: Stay in the same page if possible.</li>
</ol>

<h3>Exception:</h3>
<ol>
     <li>Too much user at a same time can cause server traffic.</li>
     <li>User Input error.</li>
     <li>No database connection.</li>
</ol>

<h1>Title: Update Personal Information</h1>
<h3>Actor: User (Admin, Customer, Provider)</h3>
<h3>Scenario:</h3>
<ol>
     <li>User can update his/her personal information.</li>
     <li>Admin can also update own and other personal information.</li>
     <li>User have to log into the system.</li>
     <li>Users need to navigate the profile info page.</li> 
</ol>

<h3>Precondition:</h3>
<ol>
     <li>Users have devices that support internet service.</li>
     <li>Users have internet connection.</li>
     <li>Users are familiar with web browsing and can interact with the website.</li>
     <li>Users must be logged in to the web application.</li>
     <li>Users must be on the page.</li>
</ol>
<h3>Postcondition:</h3>
<ol>
     <li>Successful: User can update personal information.</li>
     <li>Unsuccessful: Due to a server problem user can see an error message and the system will ask to a try again.</li>
     <li>Exception: Stay in the same page if possible.</li>
</ol>

<h3>Exception:</h3>
<ol>
     <li>Too much user at a same time can cause server traffic.</li>
     <li>User Input error.</li>
     <li>No database connection.</li>
</ol>

<h1>Title: Registration Confirmation</h1>
<h3>Actor: Admin</h3>
<h3>Scenario:</h3>
<ol> 
     <li>User have to get access to all registration request list.</li>
     <li>Then after verification user have to give access to new registered person through their id.</li>
     <li>User has to be logged into the system.</li>
</ol>

<h3>Precondition:</h3>
<ol>
    <li>Users have devices that support internet service.</li>
    <li>Users have internet connection.</li>
    <li>Users are familiar with web browsing and can interact with website.</li>
    <li>Users must be logged in to the web application.</li>
    <li>Users must be on the page.</li>
</ol>
<h3>Post condition:</h3>
<ol>
    <li>Successful: User can give access to new user successfully.</li>
    <li>Unsuccessful: Due to server. User can see an error message and system will ask for try again.</li>
    <li>Exception: Stay in the same page if possible.</li>
</ol>

<h3>Exception:</h3>
<ol>
     <li>Too much user at a same time can cause server traffic.</li>
     <li>User Input error.</li>
     <li>No database connection.</li>
</ol>

<h1>Title: Payment</h1> 
<h3>Actor: Admin, Customer, Provider</h3> 
<h3>Scenario:</h3>
<ol>
    <li>Provider and admin can view all order request according to customers need.</li>
    <li>User can accept order request.</li>
    <li>Then they can contact with their clients for completing payment.</li>
</ol>

<h3>Precondition:</h3>
<ol>
     <li>Provider and seller have to register to the system</li>
     <li>Admin has to log into their account to receive the request.</li>
     <li>Admin has to accept the request, able to contact to the provider.</li>
</ol>
<h3>Post condition:</h3>
<ol>
     <li>Successful: Provider can get the order request and provide it successfully.</li>
     <li>Unsuccessful: Admin can’t get the request for a server problem. Users can see an error message and ask to try again.</li>
     <li>Exception: Stay in the same page if possible.</li>
</ol>

<h3>Exception:</h3>
<ol>
    <li>Too many server request is not controllable for the server.</li>
    <li>Too much user at a same time can cause server traffic.</li>
    <li>No database connection.</li>
</ol>













