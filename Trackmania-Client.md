This guide will help you create a client for Trackmania.

---

1. Navigate to https://api.trackmania.com/manager.

<br>

2. Click "Create an OAuth2 Application".
<img width="950" height="450" alt="image(19)" src="https://github.com/user-attachments/assets/23429525-6c20-4739-8215-4be633f68cce" />

<br><br>

3. Enter a name for your application. The redirect uris should include the url where your application will run + `/api/auth/callback/nadeo`. For example: `https://www.gocontrolpanel.com/api/auth/callback/nadeo`. The rest of the fields can be filled with "-". After you filled in the fields click "Create".
<img width="950" height="450" alt="afbeelding" src="https://github.com/user-attachments/assets/e841c3e6-4e08-432e-97d5-42036f03d928" />



<br><br>

4. An identifier and secret will be shown at the top of the page.
<img width="950" height="450" alt="image(21)" src="https://github.com/user-attachments/assets/ad2b4959-7b2e-413d-a623-8c17c42c9598" />

<br><br>

5. You can use the identifier and secret in the MiniControl server controller setup.