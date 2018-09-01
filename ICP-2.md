# Date: 08-30-2018

# ICP-2

## Team Members:

1. Sanakkayala Sri Venakt Sumanth
      * batch: **10-1**
      * class_id: **44**
2. Nikhil Shravan Krishna Sanka
      * batch: **10-1**
      * class_id: **45**

## Objective:

### Creating an application that shows the weather information using bootstrap. 

## Approach:

1. Create a project in Webstrom
2. Create a HTML File which we are using to design the page.
3. Link Bootstrap in the HTML code
4. Write the code for retrieving the weather information using API provided by Wunderground.
5. Design the page to provide input details
6. Upon submitting the input we have provided, the details of weather information is provided.

## Basic layout of the page:

![](https://github.com/sumanthssv1996/cs5551_10-1_ICP/blob/master/Photos/INPUT1.png?raw=true)

## INPUT:

We are going to provide two inputs:
* City
* State(Two letter State Code)
![](https://github.com/sumanthssv1996/cs5551_10-1_ICP/blob/master/Photos/Input2.png)

## OUTPUT
We are getting the weather information for the next five hours.
![](https://github.com/sumanthssv1996/cs5551_10-1_ICP/blob/master/Photos/Output2.png)

## Code Explanation

### Bootstrap Linking:
We will use the following lines of code to link the HTML program to Bootstrap.Bootstrap is used for web designing. It consists of HTML and CSS based templates for web design.
![](https://github.com/sumanthssv1996/cs5551_10-1_ICP/blob/master/Photos/Bootstrap.png)

### API Code:
The API which is provided from Wunderground is in the JSON format.The input we have proved is stored in the form of two variables namely "city, state". They are used for retrieving the data from the API. Al the data is stored in an array.
![](https://github.com/sumanthssv1996/cs5551_10-1_ICP/blob/master/Photos/Code%20for%20API.png)

### Jumbotron and Container:
Jumbotron is a bootstrap template which is used for highlighting the text and give it an importance. Container is another bootstrap template which is used to group text![](https://github.com/sumanthssv1996/cs5551_10-1_ICP/blob/master/Photos/Jumbo%20and%20Container.png)
The data stored in the array created earlier is used for displaying the weather conditions for the next five hours by using a loop.

## Conclusion:
By this ICP we are going to learn:
* using Bootstrap for webpage designing.
* using Angular JS to extract information from API
* using the ng commands to execute loops
 
My partners Wiki page:https://github.com/Nikhilkrishnas/cs5551_10-1_ICP/wiki/ICP-2