# Library Management System

## ICP 7
Group NO:- 8
Name:- Preethi Mondem
Email:- pmt4h@umsystem.edu
----------------------------------------------------------------------------------------------------------------------------------------------------
## My Partner
Name:- Vamsi Gottugundala
Email:- vgymc@umsystem.edu
Repository:-
----------------------------------------------------------------------------------------------------------------------------------------------------
## My report, video and source code link
Video link:-https://umsystem.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=d7c61e40-1195-4251-96bc-adbe00328ac1
Source Code:-
Wiki Page:-https://github.com/PreethiMondem/Web-Programming/wiki/ICP-7
-----------------------------------------------------------------------------------------------------------------------------------------------------

In this ICP we have created simple MEAN Stack Application ("Library Management System").This Application contains simple functions like delete book, update book, view all books, view all details of a particular book.

### Mongo DB

![](https://github.com/PreethiMondem/Web-Programming/blob/main/documentation_ICP7/MongoDB-initial.PNG)

### book.js

Here we have wrote methods to delete and update the selected book.
![](https://github.com/PreethiMondem/Web-Programming/blob/main/documentation_ICP7/book.JS-1.PNG)

### book-edit.html

Here we have taken a form, we have retrieved the current values of selected book by using book-id and those values are set as default values in the input field and user can update the details that he want to update.

![](https://github.com/PreethiMondem/Web-Programming/blob/main/documentation_ICP7/bookEditHTML-1.PNG)

![](https://github.com/PreethiMondem/Web-Programming/blob/main/documentation_ICP7/bookEditHTML-2.PNG)

![](https://github.com/PreethiMondem/Web-Programming/blob/main/documentation_ICP7/bookEditHTML-3.PNG)

### book-edit.ts

Here we have used getBook(id) method to get details of the selected book. Once the details are updated and the form is submited api.updateBook() method gets executed to update the details in Database.

![](https://github.com/PreethiMondem/Web-Programming/blob/main/documentation_ICP7/bookEdit-TS-1.PNG)

![](https://github.com/PreethiMondem/Web-Programming/blob/main/documentation_ICP7/bookEdit-TS-2.PNG)

![](https://github.com/PreethiMondem/Web-Programming/blob/main/documentation_ICP7/bookEdit-TS-3.PNG)

### book-edit.css

![](https://github.com/PreethiMondem/Web-Programming/blob/main/documentation_ICP7/bookEditCSS.PNG)

### book-details.html

Here we have wrote code to display the book details of a particular book

![](https://github.com/PreethiMondem/Web-Programming/blob/main/documentation_ICP7/bookDetail.html-1.PNG)

![](https://github.com/PreethiMondem/Web-Programming/blob/main/documentation_ICP7/bookDetail.html-2.PNG)

## OUTPUT

List of books 
![](https://github.com/PreethiMondem/Web-Programming/blob/main/documentation_ICP7/output1.PNG)

I have clicked on the "Maze Runner" Book. So all the details are displayed as it is navigated to "book-details" .

![](https://github.com/PreethiMondem/Web-Programming/blob/main/documentation_ICP7/output-details-2.PNG)

Now we have modified the details that we want to change.
![](https://github.com/PreethiMondem/Web-Programming/blob/main/documentation_ICP7/output-update-1.PNG)

The modified details are permanently saved.
![](https://github.com/PreethiMondem/Web-Programming/blob/main/documentation_ICP7/output-update-2.PNG)

Now we want to delete "Java Advance" Book.

![](https://github.com/PreethiMondem/Web-Programming/blob/main/documentation_ICP7/output-delete-1.PNG)

Book is deleted permanently. And is not displayed here.
![](https://github.com/PreethiMondem/Web-Programming/blob/main/documentation_ICP7/output-delete-2.PNG)

Changes are reflected in the database

![](https://github.com/PreethiMondem/Web-Programming/blob/main/documentation_ICP7/db1.PNG)

![](https://github.com/PreethiMondem/Web-Programming/blob/main/documentation_ICP7/db2.PNG)




