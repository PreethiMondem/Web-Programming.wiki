# .... Angular Task ....

###  Video link:- https://umsystem.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=0a96ff5d-e53b-436c-ae99-ad9a012ad172
###  Git-hub Link :- https://github.com/UMKC-APL-WebMobileProgramming/ICP5-PreethiMondem/tree/main/ICP5
In this ICP I have created Basic Count Down Timer and To Do List.

Below is the directory of the project.

![](https://github.com/PreethiMondem/Web-Programming/blob/main/documentation_ICP5/tree.PNG)

When I run the project index.html will get executed first.

![](https://github.com/PreethiMondem/Web-Programming/blob/main/documentation_ICP5/index.PNG)

In index.html the body tag contains <app-root> tag. So now it will navigate to app.component.ts file.

![](https://github.com/PreethiMondem/Web-Programming/blob/main/documentation_ICP5/appTs.PNG) 

Here we see the selector value is "app-root". Now it will navigate to app.component.html. And I have wrote the logic for "To Do List" task in this ".ts" file, It has 3 functions one is to add task into the list, 2nd function is to delete the particular task from the list and the third function is to strike off of the particular list to represent the completion of the task. 

![](https://github.com/PreethiMondem/Web-Programming/blob/main/documentation_ICP5/appHtml-1.PNG)

![](https://github.com/PreethiMondem/Web-Programming/blob/main/documentation_ICP5/appHtml-2.PNG)

In this app.component.html file I have wrote <app-count-down> tag. This helps us to navigate to another component called "Count-down", which I have created inside "app" folder. This component has the logic for Count Down Timer. 

So from app.component.html it will navigate to count-down.component.ts before ToDoList html code is executed.

![](https://github.com/PreethiMondem/Web-Programming/blob/main/documentation_ICP5/countDownTs_1.PNG) 

![](https://github.com/PreethiMondem/Web-Programming/blob/main/documentation_ICP5/countDownTs_2.PNG)

In this component we can see the selector value is "app-count-down". So from here it will navigate to count-down.component.html. In count-down.component.ts file I have wrote the logic to find Number of hrs, mins, days from now to the future targeted event. And will display the timer.

Below is the count-down.component.html file

![](https://github.com/PreethiMondem/Web-Programming/blob/main/documentation_ICP5/countDownHtml.PNG)

* Now It will navigate back to app.component.html. 
After the <app-count-down> tag I have wrote html code for the "To Do List" task. So this code will be executed next.

![](https://github.com/PreethiMondem/Web-Programming/blob/main/documentation_ICP5/appHtml-2.PNG)

## ......... Ouput ............

### ... Timer ... 

Initially it has a default D-day.
![](https://github.com/PreethiMondem/Web-Programming/blob/main/documentation_ICP5/CountDown_Output_1.PNG)

We can change the D-day
![](https://github.com/PreethiMondem/Web-Programming/blob/main/documentation_ICP5/CountDown_Output_2.png)

![](https://github.com/PreethiMondem/Web-Programming/blob/main/documentation_ICP5/CountDown_Output_3.PNG)

We can not select D-day less than the present time
![](https://github.com/PreethiMondem/Web-Programming/blob/main/documentation_ICP5/CountDown_Output_4.PNG)



### ... To-Do List ...

Initially the page looks like this
![](https://github.com/PreethiMondem/Web-Programming/blob/main/documentation_ICP5/List_Output_1.PNG)

we can add task by typing it in the input field and should click the button.
![](https://github.com/PreethiMondem/Web-Programming/blob/main/documentation_ICP5/List_Output_2.PNG)
![](https://github.com/PreethiMondem/Web-Programming/blob/main/documentation_ICP5/List_Output_3.PNG)

We can strike off the completed task by clicking the "Done" button
![](https://github.com/PreethiMondem/Web-Programming/blob/main/documentation_ICP5/List_Output_4.PNG)

We can delete any completed or uncompleted task by clicking the "Delete" button
![](https://github.com/PreethiMondem/Web-Programming/blob/main/documentation_ICP5/List_Output_5.PNG) 






