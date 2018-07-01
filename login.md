<!DOCTYPE html>
<html>
<head>

<title>Login</title>
<style>

input[type=submit] {
    width: 100%;
    background-color: #4CAF50;
    color: white;
    padding: 14px 20px;
    margin: 8px 0;
    border: none;
    border-radius: 4px;
    cursor: pointer;
}

input[type=submit]:hover {
    background-color: #45a049;
}
ul{
list-style-type:none;
margin:2px;
padding:0px 0px;
overflow:hidden;
background-color:tealbrown;
}
li
{
float:left;
}
li a{
display:inline-block;
color:orange;
text-align:center;
padding:14px 16px;
text-decoration:none;
}
li a:hover{
background-color:tealbrown;
}
</style>
</head>
<body bgcolor="teal">
<h1 class="image">
<i><font size=+4 color="red">Priyanka Restarent </font></i></h1>

<div align="right">
<form name="Form1" action="login.jsp" method="post">
<table>
<tr>
<th colspan="2">
<font color="white" style="Times New Roman" size=+3>
<img src="login.jpg" width=50 height=30><i>
 Login</i></font></th>
</tr>

<tr><td><font size=+2 color="white">User Name</font></td>
<td><input type="text" name="user"  ></td></tr>
<tr><td><font size=+2 color="white">password</font></td>
<td><input type="password" name="pwd"></td>
</tr>
<tr>
<td><input type="submit" class="button" value="login"></td>
<td><a href="Reset.html">Forgot password?</a></td>
</tr>
</table>
</form>
</div>
</body>
</html>