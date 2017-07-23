> Having a new owner manage the application will require the following steps to be completed as well as a cloned copy of the application.

### 1. Updating Firebase
To update the current members login to the [Firebase Console](https://console.firebase.google.com/) with the admin google account. From there, export the current json firebase and save it as a back up. Create a new json file and copy the current version over and update it with the new users and positions.

### 2. Installation for Authentication with Rosefire

Follow the steps located at the [Rosefire Angular2 and Typescript Support](https://ada.csse.rose-hulman.edu/rosefire/javascript-sdk#angular2-and-typescript-support)

### 3. Generating Credential File in Firebase
1. Open the [Firebase Console](https://console.firebase.google.com/) and select the triangle project
2. Select the gear next to **Overview** and click **Users and permissions**, then select **Service accounts**
3. Create a new service account and a popup screen will appear. Name the service account name `rosefire-*current school year*`, **check furnish a new private key**, and set the key type to json
4. Click create and save the downloaded file to your computer
5. Upload the credential file to the admin google drive

### 4. Adding Credential File with Rosefire

> As of 7/21/2017

1. Go to the [Rosefire Authentication](https://rosefire.csse.rose-hulman.edu/) setup page
2. Sign in with your Rose-Hulman account
3. Accept the default options
4. **Check Yes for using Firebase**
5. Upload the current `triangle-rose-tech-***.json` file from the previous step and click Generate
6. Copy the provided token
7. Replace the old `rosefireRegistryToken` in the `environment.prod.ts` file
8. Replace the old `rosefireRegistryToken` in the `environment.ts` file

