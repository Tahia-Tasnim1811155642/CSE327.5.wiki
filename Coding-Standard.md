<h1>Coding Standards: (PHP)</h1>
<h2><b>Introduction</b></h2>
<p>Coding standards are a set of guidelines for a particular programming language that specify the style and practices that should be followed for each piece of code. Our teammates must be able to understand the code I write. A coding standard serves as a guideline for the entire team to follow in order to understand the code.</p>

<h2>Naming Conventions:</h2> 

<h3>Variable Name:</h3>

<p>The name of the variable should be written in lower case. The names of all variables in the current scope should be completely unique. Variable names should include entire words or intelligible abbreviations to convey the content they will contain. For multiple word variable the should in “lower_case_with_underscores”.</p>
<b>Example:</b> <br>
$first_name <br>
$last_name <br>
$number_of_weeks<br>
$name_of_car <br>
for Boolean type variable   is_student = True <br>
<h3>Constants Name:</h3>
<p>All constants should be written in capital letters, with underscores separating words.</p> 
<b>Example:</b> define( 'DOING_PHP', true );

<h3>Class Name:</h3>
<p>Capitalized words separated by underscores should be used in class names. Any acronyms should be written in all capital letters.</p>
<b>Example:</b> <br>
class Product_Category{ } <br>
Class Pro_Cat{}

<h3>Methods Name:</h3>
<p>Method should have underscores to separate words, and all letter will be a Block letter.</p>
<b>Example:</b> <br> 
<pre>
Class UserAdmin {
     Public function GET_DATA($name,$data)
     { 
        //some code here 
     }
} 
</pre>
<h3>File Name:</h3>
<p>Lowercase letters should be used to name files in a descriptive manner.Words should be separated by hyphens.</p>
<b>Example:</b> product-category.php <br>
<h3>Indentation:</h3>
<p>Always indent to represent logical structure. Use genuine tabs rather than spaces to provide the best flexibility among clients.</p>
<b>Example:</b><pre>
If($arg==true) 
{
    //do something here
}
Else($arg===null)
{
    //do something else here 
}</pre>
<h3>Spacing:</h3>
<p>Place a space between operators, assigments ("=") and their operands.</p>
<b>Example:</b>
$product_name = “Hoody”
<h3>Control Structures:</h3> 
<ul>
   <li>The structure keyboards such as if, for, for each, while, switch should be followed by a space as should parameter/argument lists and values.</li>
   <li>Braces should be places on a new line, and break should have the same tab as its case.</li>
</ul>
<b>Example:</b><br>
<pre>
If($arg==true)
{
//do something here
}
Elseif($arg===null)
{
//do something else here
}
Else
{
//catch all do something
Here
}
For($i=0;$i<$max;$i++)
{
//loop here
}

Switch($var)
{
Case ‘value1’:
//do something here break;

Default:
//do something here
Break; 
</pre>
