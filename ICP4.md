# 09-13-2018

# Team:
1. Sanakkayala Sri Venkat Sumanth
   Class Id:44
   Team:10-1
2. Sanka Nikhil Shravan Krishna 
   Class Id:45
   Team:10-1

## Objective:
Creating an android application with login page and translating text from English language to selected language.

## Approach:
1. Create a new project in android studio.
2. Design the login page and the page for translating the text.
3. Run the Project
4. Using the API we are sending our text and converting into the targeted text.
5. Display the converted text on the application.
6. Using the logout button we must be directed back into the login page.

## Input:

## Login Page:
We are providing a login page to verify the user credentials. 

![](https://github.com/sumanthssv1996/cs5551_10-1_ICP/blob/master/Photos/ICP4applogin.png)

## Translator Page:
We are being redirected to the translator page after the successful login.

![](https://github.com/sumanthssv1996/cs5551_10-1_ICP/blob/master/Photos/ICP4appoutput1.png)

We must type the text which must be translated and select the desired page.

![](https://github.com/sumanthssv1996/cs5551_10-1_ICP/blob/master/Photos/ICP4appoutput2.png)

## Output:
We are getting the translated text in our selected language.

![](https://github.com/sumanthssv1996/cs5551_10-1_ICP/blob/master/Photos/ICP4appoutput3.png)

## Code Explanation:

We are changing the login details. They are the username and Password in the Login activity page.

![](https://github.com/sumanthssv1996/cs5551_10-1_ICP/blob/master/Photos/ICP4login.png)

We are designing the dropdown box using a spinner class.

![](https://github.com/sumanthssv1996/cs5551_10-1_ICP/blob/master/Photos/ICP4Dropbox.png)

Using this we are going to select a language by creating a list of languages in which we are choosing the desired language. The language we are selecting is being stored in a string which we are going to use in the API url. The text we need to get translated is to be stored in an other string and then attached to the API url to get the output.

![](https://github.com/sumanthssv1996/cs5551_10-1_ICP/blob/master/Photos/ICP4Lg.png)

![](https://github.com/sumanthssv1996/cs5551_10-1_ICP/blob/master/Photos/ICP4API.png)

We are also giving a log out button which can take us back to the login page.

![](https://github.com/sumanthssv1996/cs5551_10-1_ICP/blob/master/Photos/ICP4Logout.png)

## Conclusion:
In this ICP we are learning to create a new android application with a login page which directs us to a page where we can translate our text in english language to our selected language.We are also providing a logout button which redirects us back to login page.

## Difference between Linear, Relative,Framed and Constraint layouts:
These layouts are used in designing the views in an android app.
* **Linear layouts** means you can align views one by one in a vertical or horizontal manner.
* **Relative layout** means the views are based on its relation with its parents or other views.
* **Constraint layout** is same as the relative layouts but has an additional feature and easy to use.
* **Framed layout** is used for creating a frames where we can load the child one after other or anywhere inside the frame.

## Difference between Implicit and explicit intent:
* **Implicit Intent**: When we dont know which application can handle our request then the OS decides which application can handle the request.
* **Explicit Intent** : When we know which application can handle our request, we mention it in the intent.

Android apps have a **main activity** not a main method, By this we are specifying which component should be launched first.

[Youtube video](https://youtu.be/AYSqH-ujRSM)

[Link to code](https://github.com/sumanthssv1996/cs5551_10-1_ICP/tree/master/Code)

[My partners wiki page](https://github.com/Nikhilkrishnas/cs5551_10-1_ICP/wiki/ICP-4/)