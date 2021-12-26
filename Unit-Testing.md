<h1>Unit Testing Tool - PHPUnit</h1>
<p align="justify">Every developer understands how inconvenient bugs can be, especially during the production stage when hours of effort are required. Despite the development team's best efforts to eliminate problems during the development process, bugs continue to leak into the code. So, what can be done to remedy these flaws while also removing the tedious work of manual testing? One option is to use Unit Testing, Unit testing is used to test individual units of an application during the coding stage of a software development project. Its purpose is to ensure that each unit of software code operates as expected. In object-oriented languages, a unit is a class or class method, while in procedural and functional software languages, it is a process or function. Unit tests must run rapidly, thus they are performed in isolation from other processes or systems. PHPUnit is a framework independent library for unit testing PHP. Unit testing is a method by which small units of code are tested against expected results.</p>

<h1>Installing PHPUnit on Ubuntu</h1>

<ol>
<li>First, open the Windows cmd and change it to the Ubuntu cmd by typing "bash". To begin, check to see if your device already has Ubuntu installed  on Windows; if not, go to this <a href="https://www.youtube.com/watch?v=X-DHaQLrBi8">Link</a> </li>
<li>After you've installed PHP on Ubuntu cmd by switching from Windows cmd to Ubuntu cmd, you can now install the PHPUnit tool with just two commands on Ubuntu cmd. <br>"$ sudo apt-get update -y" <br>"$ sudo apt-get install -y PHPUnit" <br> 
For more click this <a href="https://zoomadmin.com/HowToInstall/UbuntuPackage/phpunit">Link</a> 
</li>
<li>Run the command "$ phpunit —version" to get the phpunit version from the installation confirmation.</li>
<li>Go to the test file directory and run the test file with the following command: "$ phpunit —verbose test.php," where test is the file name. The function testing result will then tell you whether the function is working properly or not.</li>
</ol>

<h1>Install PHPUnit with Composer</h1>
<p>Install PHP on your computer.Download the <a href="https://getcomposer.org/Composer-Setup.exe">latest version of Composer.</a></p>
<p>Easiest way to install phpunit via composer is to run from project root.</p>
<p>$ composer require phpunit/phpunit</p>
<p>Check PHPUnit version ---[  ./vendor/bin/phpunit --version ]</p>
<h1>Unit Testing Sample</h1>

![](https://github.com/Tahia-Tasnim1811155642/CSE327.5/blob/Moshiure-Rahman-1812802042/Registration_Test.png)


