# 09/20/2018

# Team Members:

1. Sri Venkat Sumanth Sanakkayala

   Class Id: 44

   Team: 10-1
2. Nikhil Shravan Krishna Sanka

   Class Id: 45

   Team: 10-1

## Objective:
Designing an Android app for showing the location of the user including his latitude and longitude and also take pictures and display them back.

## Approach:
In this we are using android studio software for designing the pages and inserting the maps. With the help of Google Maps API we will create a API key for ourselves from which we can extract the information about the user location.
1. Create a new project in Android studio.
2. Develop the code for home page, camera page, Maps page.
3. While developing make sure that the app requests the user for the required permissions.
4. Generate the API key for google maps platform.
5. Using the key retrieve the information about user location.
6. Display the latitude and longitude info of the user along the marker.

## Working Screen Shots:
* This is the layout of the home page:
![](https://github.com/sumanthssv1996/cs5551_10-1_ICP/blob/master/ICP5/ICP5homepage.jpeg)

* When we click on the camera button the following page is shown:
![](https://github.com/sumanthssv1996/cs5551_10-1_ICP/blob/master/ICP5/ICP5camapp.jpeg)

* After Clicking on take photo we are taking a photo. The photo which we are taking is displayed in the following manner.
![](https://github.com/sumanthssv1996/cs5551_10-1_ICP/blob/master/ICP5/ICP5camappoutput.jpeg)

* We can return back to the home page by clicking back
* Now we are opening the maps page. The following page is loaded.
![](https://github.com/sumanthssv1996/cs5551_10-1_ICP/blob/master/ICP5/ICP5mappage.jpeg)

* The location of user is shown on the maps along with a marker.When we cclick on the marker we are getting the latitude and longitude info.

![](https://github.com/sumanthssv1996/cs5551_10-1_ICP/blob/master/ICP5/ICP5mapLongLat.jpeg)


## Coding:

We are developing code for 3 different pages.
* Mainpage
It has 2 options 
1. Camera 
2. Current Location.
![](https://github.com/sumanthssv1996/cs5551_10-1_ICP/blob/master/ICP5/ICP5homepagecode.png)

* CameraApp
This page consists the code for  asking user permissions, taking photos, displaying the photos.
![](https://github.com/sumanthssv1996/cs5551_10-1_ICP/blob/master/ICP5/ICP5Camappcode.png)

* MapLocation:
In this we are writing code for asking user permissions, getting the location Info, Adding the marker the user location.
1. permission for getting location
![](https://github.com/sumanthssv1996/cs5551_10-1_ICP/blob/master/ICP5/ICP5MAPpermission.png)

2. Getting location and marker to it.
![](https://github.com/sumanthssv1996/cs5551_10-1_ICP/blob/master/ICP5/ICP5MAPLOC.png)

3. Making sure map is ready with required permissions.
![](https://github.com/sumanthssv1996/cs5551_10-1_ICP/blob/master/ICP5/ICP5MAPready.png)

4. Check if all the permissions have been granted.
![](https://github.com/sumanthssv1996/cs5551_10-1_ICP/blob/master/ICP5/ICP5MAPreqPer.png)

## Conclusion:
We are learning to create an android application which can take photos and also display users location information such as latitude and longitude using Google Maps API.

[Link to Code](https://github.com/sumanthssv1996/cs5551_10-1_ICP/tree/master/ICP5/mapcamera)

[Youtube video](https://youtu.be/BIq_PJ_BGjI)

[My partners wiki page](https://github.com/Nikhilkrishnas/cs5551_10-1_ICP/wiki/ICP-5/)