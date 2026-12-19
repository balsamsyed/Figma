# Ex09 Event Registration Web Application
## Date:19-12-2026

## AIM:
To design, develop and deploy a web application for event registration.

## DESIGN STEPS:

### Step 1:
Create a new frame.

### Step 2:
Select any one preset size of your choice.

### Step 3:
Select the shapes you need.

### Step 4:
Import images as needed.

### Step 5:
Create pages based on your need and link them.

### Step 6:

Validate the HTML and CSS code.

### Step 6:

Publish the website in the given URL.

## DESIGN TOOL:
Figma

## CODE:
```

<!DOCTYPE html>
<html>
<head>
    <title>Sports Day Event</title>

    <style>
        body {
            font-family: Arial, sans-serif;
            background-color: #f5f5f5;
            margin: 10px;
        }

        .main {
            display: flex;
            gap: 17px;
        }

        .page {
            width: 25%;
        }

        .heading {
            color: #b5b5b5;
            font-size: 17px;
            margin-bottom: 10px;
        }

        .home {
            background-color: lightpink;
            height: 490px;
            text-align: center;
            padding: 10px;
        }

        .events {
            background-color: #91afe8;
            height: 490px;
            padding: 10px;
        }

        .registration {
            background-color: #f8e589;
            height: 490px;
            padding: 10px;
        }

        .contact {
            background-color: #d5a16c;
            height: 490px;
            padding: 10px;
            text-align: center;
        }

        h3 {
            margin-top: 25px;
            font-size: 18px;
            text-shadow: 2px 2px 3px gray;
        }

        .logo {
            width: 90px;
            height: 90px;
            border-radius: 50%;
            background-color: #188caa;
            color: white;
            margin: 20px auto;
            display: flex;
            align-items: center;
            justify-content: center;
            font-weight: bold;
            border: 6px solid #e6ae35;
        }

        .home h3 {
            margin-top: 25px;
        }

        .btn {
            display: block;
            width: 120px;
            padding: 7px;
            margin: 12px auto;
            font-size: 20px;
            cursor: pointer;
        }

        .login {
            background-color: #d74b32;
            color: black;
            margin-top: 55px;
        }

        .register {
            background-color: #62dc29;
            color: black;
        }

        .events h3 {
            margin-top: 30px;
            text-align: center;
        }

        .events p {
            color: blue;
            font-size: 19px;
            font-weight: bold;
            line-height: 1.35;
        }

        .registration h3 {
            text-align: center;
            margin-bottom: 40px;
        }

        .registration input,
        .registration select {
            display: block;
            width: 75%;
            padding: 7px;
            margin: 14px auto;
            border: none;
            font-weight: bold;
        }

        .submit {
            background-color: turquoise;
            width: 70%;
            padding: 9px;
            margin: 25px auto;
            display: block;
            font-size: 16px;
            cursor: pointer;
        }

        .contact h2 {
            margin-top: 25px;
        }

        .contact h3 {
            color: #ce4a42;
            line-height: 1.4;
            margin-top: 35px;
        }

        .contact h2 {
            margin-top: 130px;
            text-shadow: 2px 2px 3px gray;
        }

        .contact p {
            color: #42d62e;
            font-weight: bold;
            font-size: 17px;
            word-wrap: break-word;
        }

    </style>
</head>

<body>

<div class="main">

    <!-- HOME PAGE -->
    <div class="page">
        <div class="heading">Home Page</div>

        <div class="home">

            <h3>SAVEETHA ENGINEERING COLLEGE</h3>

            <div class="logo">
                SEC
            </div>

            <h3>SPORTS DAY EVENT</h3>

            <button class="btn login"
                onclick="document.getElementById('registration').scrollIntoView()">
                LOGIN
            </button>

            <button class="btn register"
                onclick="document.getElementById('registration').scrollIntoView()">
                REGISTER
            </button>

        </div>
    </div>


    <!-- EVENTS PAGE -->
    <div class="page">
        <div class="heading">Events Page</div>

        <div class="events">

            <h3>Sports Day Events</h3>

            <p>
                #CRICKET<br>
                #BADMINTON<br>
                #VOLLEY BALL<br>
                #100 MTS<br>
                #200MTS<br>
                #400MTS<br>
                #4-100 RELAY
            </p>

        </div>
    </div>


    <!-- REGISTRATION PAGE -->
    <div class="page">
        <div class="heading">Registration Page</div>

        <div class="registration" id="registration">

            <h3>Event Registration Form</h3>

            <form onsubmit="alert('Registration Successful!'); return false;">

                <input type="text"
                    placeholder="Full Name" required>

                <input type="text"
                    placeholder="Register Number" required>

                <input type="tel"
                    placeholder="Mobile Number" required>

                <input type="email"
                    placeholder="Email-Id" required>

                <select required>
                    <option value="">Events to Register</option>
                    <option>Cricket</option>
                    <option>Badminton</option>
                    <option>Volley Ball</option>
                    <option>100 MTS</option>
                    <option>200 MTS</option>
                    <option>400 MTS</option>
                    <option>4-100 Relay</option>
                </select>

                <button class="submit" type="submit">
                    REGISTER
                </button>

            </form>

        </div>
    </div>


    <!-- CONTACT PAGE -->
    <div class="page">
        <div class="heading">Contact Page</div>

        <div class="contact">

            <h2>Thank You</h2>

            <h3>
                We are all eagerly<br>
                waiting<br>
                for your<br>
                participation<br>
                in the sports events
            </h3>

            <h2>Contact us</h2>

            <p>
                Email-Id<br>
                dhivakar.student@saveetha.ac.in
            </p>

            <p>
                Phone no.<br>
                9545434579
            </p>

        </div>
    </div>

</div>

</body>
</html>
```


## OUTPUT:

<img width="1881" height="832" alt="Screenshot 2026-12-19 184544" src="https://github.com/user-attachments/assets/b2880cfc-9ae7-4012-8475-a484c8a62f9d" />



## RESULT:
The program to design, develop and deploy a web application for event registration is completed successfully.
