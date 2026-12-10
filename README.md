# Lagman-Kristoffe-Mikee
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>My Personal Gallery</title>
    <link rel="stylesheet" href="style.css" />
  </head>
  <nav class="navbar">
    <ul class="nav-links">
      <li><a href="signup.html" class="signupbox">Sign Up</a></li>
      <li><a href="login.html" class="loginbox">Log In</a></li>
    </ul>
  </nav> 
  <body> 
   
        
      </ul>
      <div class="container">
        <h1>
            Welcome to my Personal Gallery
        </h1>
      </div>

      <div class="main">
        <h1>Log in</h1>
        <p>Please fill in this form to log in.</p>
        <hr />

        <label for="email"><b>Email</b></label>
        <input type="text" placeholder="Enter Email" name="email" required />

        <label for="psw"><b>Password</b></label>
        <input
          type="password"
          placeholder="Enter Password"
          name="psw"
          required
        />

       
        <label>
          <input
            type="checkbox"
            checked="checked"
            name="remember"
            style="margin-bottom: 15px"
          />
          Remember me
        </label>

        <button type="button" class="signup-btn">Sign Up</button>

        <p>
          By loging in, you agree to our
          <a href="#" style="color: dodgerblue">Terms & Privacy</a>.
        </p>
   
        <div class="clearfix">
          <button type="submit" class="signup-btn">Log In</button>
        </div>
        <p>
            Don't have an account yet?
          </p>
    </div>
      </div>
    </form>
  </body>
</html>
* {
  margin: 0%;
  padding: 0%;
  box-sizing: border-box;
}

.navbar {
  background: #2c3e50;
  padding: 15px 0;
  box-shadow: 0 2px 8px #00000033;
}

.nav-links {
  display: flex;
  justify-content: center;
  list-style: none;
  gap: 30px;
}

.nav-links a {
  color: white;
  text-decoration: none;
  padding: 10px 20px;
  border-radius: 30px;
  transition: 0.3s;
}

.nav-links a:hover {
  background: #3498db;
}

.nav-links a.active {
  background: #3498db;
  font-weight: bold;
}

ul li a {
  text-decoration: none;
  color: #fff;
  text-align: center;
}

.container {
  width: 80%;
  max-width: 900px;
  margin: 100px auto;
  background: white;
  padding: 40px;
  border-radius: 12px;
  box-shadow: 0 5px 15px #0000001a;
  text-align: center;
}

.main {
  text-align: center;
  color: #000000;
  font-family: Arial;
}

input[type="text"],
input[type="password"] {
  width: 30%;
  padding: 15px;
  margin: 5px 0 22px 0;
  display: block;
  border: none;
  background: #91d3ff;
  border-radius: 15px;
  text-align: center;
}

input[type="text"]:focus,
input[type="password"]:focus {
  background-color: #b1dcf8;
  outline: none;
  text-align: center;
}


hr {
  border: 1px solid #f1f1f1;
  margin-bottom: 25px;
}

/* Set a style for all buttons */
button {
  background-color: #1078ff;
  color: white;
  padding: 14px 20px;
  margin: 8px 0;
  border: none;
  cursor: pointer;
  opacity: 0.9;
}

button:hover {
  opacity: 1;
}

/* Extra styles for the cancel button */
.cancelbtn {
  padding: 14px 20px;
  background-color: #f44336;
}

/* Float cancel and signup buttons and add an equal width */
.cancelbtn,
.signupbtn {
  float: left;
  width: 50%;
}

/* Add padding to container elements */
.container {
  padding: 16px;
}

.clearfix {
  display: flex;
  justify-content: center;
  list-style: none;
  gap: 30px;
}

.clearfix a {
  color: white;
  text-decoration: none;
  padding: 10px 20px;
  border-radius: 30px;
  transition: 0.3s;
}

.clearfix a:hover {
  background: #3498db;
}
