# **Welcome to my DataRepProject2023 user guide!**

The theme I went with for this project is a hobby finding application. This application is designed to help users explore various hobbies, add their own and manage hobby data with ease. You can look for information and tutorials on different hobbies or contribute your own favourite pastime to the display page. Additionally you can of course edit, delete and search for hobbies.

***

## **Exploring the application**

### Home Page
Upon starting the application, you will be shown the home page. This features a rotating carousel (imported from bootstrap) displaying basic information on the site. Below that is customer reviews and a list of things you can do on the site, note the customer reviews are false and for display purposes. Featured as well is a navbar for navigating between the pages.

![DataRep1](https://github.com/ShanewalshGit/DataRepProject2023/assets/83427120/364f04a2-2adf-4d3a-bb72-f49e5eddf492)


### Finding Hobbies
Navigating to the Find Hobby page, you'll find a grid display of various hobbies. This includes a full search bar functionality that allows you to write in a hobbies name and search for it. 

![DataRep3](https://github.com/ShanewalshGit/DataRepProject2023/assets/83427120/d9dafd32-c285-4e22-a416-40a8fe893677)

This is dynamic in nature and manages incomplete searches. For example, you're still be able to find the gaming hobby (If it's present) when typing "Gam" or "ming", It doesn't need to be a perfectly matched string of the hobby name. 

![DataRep4](https://github.com/ShanewalshGit/DataRepProject2023/assets/83427120/2f466c60-4e72-48e8-bc3c-392993a6dbdb)

![DataRep5](https://github.com/ShanewalshGit/DataRepProject2023/assets/83427120/7394a4e2-1506-48e9-96fa-65d77cdf1e5c)


There's also a drop down to filter search by an individual difficulty. 

![DataRep6](https://github.com/ShanewalshGit/DataRepProject2023/assets/83427120/19aa1fe3-ebf7-444a-b939-5f781ae3cf27)


Each hobby has data space for an about, a image, an embedded video and a difficulty level. The find Hobby page uses bootstrap cards for a clean and neat display. The Youtube Video's are embedded into the bootstrap card using iframes which have been adjusted to tightly fit within the card space. Video's include full settings and adjustment functionality from Youtube like fullscreen, play/pause and volume.  

![DataRep7](https://github.com/ShanewalshGit/DataRepProject2023/assets/83427120/e0612677-06ef-4684-a913-c058fb7f5301)


- I've left data within the application for display purposes with brief abouts, images etc. The video's are example tutorials that a user could include for their added hobbies. I have not verified these video's for sensitive content but they seem sufficient to me.

- Also included within the cards for each hobby are edit and delete buttons for updating or fixing 


### Adding Hobbies
If you wish to add a hobby to the database, head to the add Hobby page. Fill in the form presented with all the necessary data or leave blank if you wish. The form data includes a hobby name, description, picture URL, difficulty and video URL. When ready, click "Add Hobby" button to submit the form. The hobby you filled in will be added to the database and displayed in the Find Hobby page, which you will also be redirected to after submission to see your new addition.

![DataRep2](https://github.com/ShanewalshGit/DataRepProject2023/assets/83427120/942f6796-3b0b-4ae5-8558-d91e916d306a)



### Edit / Delete Hobby
If you want to update information regarding a hobby or fix an error made when you added a hobby. You can use the edit button. This will redirect you to the Edit Hobby page where you can make the modifications you wish with a form. Clicking the submission button will redirect you back to see your edited changes.

![DataRep8](https://github.com/ShanewalshGit/DataRepProject2023/assets/83427120/37442813-f353-4c84-8d8a-93ea19389c89)


To remove a hobby from the database, use the delete button under each entry. This will permanently remove the hobby and it's data from the database. The page will update automatically to show your changes.




