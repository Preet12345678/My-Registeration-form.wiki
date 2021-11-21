<html>
<head>
<title>
  Registeration Form
</title>
<!-- Apply styles to html elements -->
<style>
::placeholder { /* Chrome, Firefox, Opera, Safari 10.1+ */
  color: WHITE;
  opacity: 1; /* Firefox */
}

:-ms-input-placeholder { /* Internet Explorer 10-11 */
  color: WHITE;
}

::-ms-input-placeholder { /* Microsoft Edge */
  color: WHITE;
}

div {
  background-color: orange;
}

div.second {
  opacity: 0.6;
}
#no{color:white;background-color:green}


input {
  padding:10px;
  font-size:15px;
  width:70%;
  caret-color: red;
  display: block;
  margin-bottom: .5em;
}
  
  table {
	font-family : Arial, Helvetica, sans-serif;
	font-size : 100%;
  font-weight: bold;
  background-color: WHITE
}
 h1 {
   color: #ea503f;
   font-family: Arial;
   text-align: center
 }
 
 *{
margin:0; padding:0; boxsizing:border-box;
}
header{
width: 100%; height: 100vh;
background-color: white;
background-repeat: no-repeat;
background-size: cover;
}
 
*{
margin:0; padding:0; boxsizing:border-box;
}
header{
width: 100%; height: 100vh;
background-color: white;
background-repeat: no-repeat;
background-size: cover;
}
nav{
width: 100%; height: 15vh;
background: black;
display: flex; justify-content: space-between;
align-items: center;
}

</style>


<link rel="stylesheet" href="Style.css">


</head>
<body style="background-color:BLACK;">
<header>
<nav>
  <center><h1> Company Registration Form</center></h1>
<div class = "mainmenu">
<a href="https://www.codeyoung.com/">Home</a>
<a href="https://www.sandbox.codeyoung.com/#/workbench">About Us</a>
<a href="https://mail.google.com/mail/u/0/#inbox">Contact Us</a>
</div>
</nav>
<main>
<section>

<center>
<table>
  <form action="REGISTERATION FEEDBACK.html">
  

 <tr><td>First Name:</td><td><input type="text" id="no" placeholder="First Name" required></td></tr>
     <tr><td>Last Name:</td><td><input type="text" id="no"  placeholder="Last Name" requied></td></tr>
     <tr><td>Date of Birth:</td><td><input type="date" id="no" name="DOB"></td></tr>
     
     
     
      <tr><td>Select your ethnicity:</td>
  <td><select name="Country" id="no">
  <option value="USA">USA</option>
  <option value="United Kingom">United Kingom</option>
  <option value="Australia">Australia</option>
  <option value="India">India</option>
</select>
</td></tr>


<tr> <td> Email Address: </td> <td> <input type=”text” email id="no" placeholder="Email Address"> </td> </tr>
<tr> <td> Password: </td> <td> <input type=”Password” name=”umm” id="no" placeholder="Password"> </td> </tr>



<tr><td>Gender</td><td>
  <input type="radio" name="gender" value="Male"> Male<br>
<input type="radio" name="gender" value="Female"> Female<br> </td></tr>






  <tr><td>  Select a File </td><td><input type="file" id="myfile" name="myfile"></td></tr> <br>

<tr><td> Submit: </td><td>  <input type="submit" id="no" value="Create Account"> </td></tr><br>

</table>
</form>










</section>
</main>
</header>
</body>
</html>