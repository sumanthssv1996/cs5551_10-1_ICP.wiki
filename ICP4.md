# 09-13-2018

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

Using this we are going to select a language by creating a list of languages in which we are choosing the desired language. The language we are selecting is being stored in a string which we are going to use in the API url. The lang