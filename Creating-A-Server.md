# Creating a Server

This guide will help you create your own server on GoControlPanel.

---

1. Get a Hetzner API token.  
To setup a Hetzner account, project and get an API token you can follow the [Hetzner Tutorial](Hetzner-Tutorial).
You are going to need the token in step 5.

<br>

2. Log in on https://www.gocontrolpanel.com. If you host your own GoControlPanel then log in on that.

<br>

3. Navigate to the Hetzner page.
<img width="939" height="468" alt="afbeelding" src="https://github.com/user-attachments/assets/a11a0b0f-f535-4561-be18-a2c740810eee" />

<br><br>

4. Create a new project.
<img width="939" height="468" alt="afbeelding" src="https://github.com/user-attachments/assets/578d494a-9c8a-41f5-9be4-41d322d221f9" />

<br><br>

5. Give your project a name and click "Add Token". Paste your token in the input field and click "Add Project".
<img width="421" height="449" alt="afbeelding" src="https://github.com/user-attachments/assets/7102055a-7598-475a-a2e2-4703369ac709" />

<br><br>

6. Reload the page and open your project by clicking on the 3 dots and then "View Project".
<img width="939" height="468" alt="afbeelding" src="https://github.com/user-attachments/assets/04463227-e463-494a-a7b7-a3e708db5dd3" />

<br><br>

7. Now you need to create a dedicated server account. Navigate to https://www.trackmania.com/player/dedicated-servers, login if you need to.

<br>

8. Enter any name in the server login input field and click "Send Query".
<img width="940" height="471" alt="afbeelding" src="https://github.com/user-attachments/assets/3ac00e33-6b41-4cf8-a3df-5479d7719abe" />

<br><br>

9. A password will be shown to you, make sure to copy it as it will not be shown again after you close the page.
<img width="940" height="471" alt="afbeelding" src="https://github.com/user-attachments/assets/73a6b32e-707b-4754-96a3-79380cf824c9" />

<br><br>

10. Navigate back to your Hetzner Project details page on GoControlPanel.

<br>

11. Click "Add Server".
<img width="939" height="468" alt="afbeelding" src="https://github.com/user-attachments/assets/c34ae731-dcbb-4c56-a62f-1c9c6a9e8f87" />

<br><br>

12. Give your server a name and enter the server info in the login and password input fields. The login is the name you entered in the login field on step 8. The password is the password you received on step 9.  
You can select any server type you want, depending on your needs and how many players you expect on your server. For a regular small server of around 10-20 people I recommend the cx22 or the cpx11.  
Enter a room password if you want a default password for the room. Can always edit this later.  
If you want to add a server controller like PyPlanet or EvoSC then check the server controller checkbox. Else click next and continue at step 16.  
<img width="592" height="500" alt="afbeelding" src="https://github.com/user-attachments/assets/befec43b-2c64-4627-ad6a-b85c01a268b2" />

<br><br>

13. Select any server controller of your choice. To add an admin, add the login of the user you want to add. You can find the login on the users trackmania.io page.
<img width="940" height="471" alt="afbeelding" src="https://github.com/user-attachments/assets/9efe92bf-c850-4f3b-b948-7aa84f8bd07e" />

For MiniControl you have to add your contact info and an identifier and secret aswell.  
For contact info, fill in any way nadeo can contact you, for example your discord or email address.  
For the identifier and secret follow the [Trackmania Client](Trackmania-Client) tutorial. Enter the identifier and secret created in the tutorial in their input fields.

<br>

14. After selecting a server controller you will have to select or create a database. It is possible to use the same database for multiple servers as long as they have the same server controller. For now we will create a new database so click the new database checkbox.

<br>

15. You can either create the database on the same server or on  a separate one. If you want to connect multiple servers to the same database you have to create a separate server. Otherwise check the local database checkbox. For both cases the database name is optional.  
<img width="373" height="418" alt="afbeelding" src="https://github.com/user-attachments/assets/37f5ea39-77b0-4b1d-a367-09370cc86bd3" />

<br><br>

16. Now you can see a summary of your server setup. Check if everything is correct and click "Finish Setup".
<img width="424" height="339" alt="afbeelding" src="https://github.com/user-attachments/assets/0221b555-e88d-45f8-8a60-f1cdb6133974" />

<br><br>

17. Now navigate to the servers page.
<img width="939" height="468" alt="afbeelding" src="https://github.com/user-attachments/assets/0fc0916a-9444-4b6d-90fa-34230e82515b" />

<br><br>

18. Click "Add Server".
<img width="939" height="468" alt="afbeelding" src="https://github.com/user-attachments/assets/c7c7a9bb-2cff-420d-b035-923446ae12f8" />

<br><br>

19. Every field should already be filled in. Otherwise check the Adding Server section. Click "Add Server".

<br>

20. Now navigate to the Groups page.
<img width="939" height="468" alt="afbeelding" src="https://github.com/user-attachments/assets/cfb9ded1-3f19-4158-90e3-fcbaa450fe5a" />

<br><br>

21. Click "Add Group".
<img width="939" height="468" alt="afbeelding" src="https://github.com/user-attachments/assets/cebe5337-4463-4123-a906-9d62a864cec9" />

<br><br>

22. Enter a group name and select the server you just created. A public group is visible to anyone logged in on the platform. Click "Add Group".
<img width="385" height="520" alt="afbeelding" src="https://github.com/user-attachments/assets/05e3ed08-184c-4729-9ae7-112f8d93f06c" />

<br><br>

23. Now your server should show up in your sidebar. It might take 2 or 3 minutes for the server to boot. During this time the server will show up as disabled in the sidebar. If it takes longer than 3 minutes for the server to have started check the [Troubleshooting](Troubleshooting) section.
<img width="939" height="468" alt="afbeelding" src="https://github.com/user-attachments/assets/36c0c53b-a607-41b1-80ad-c0355ac3db3a" />

<br><br>

24. Congratulations! You have succesfully created your own server. To add your server to a club check out the [Add Server to a Club](Add-Server-To-A-Club) tutorial.
