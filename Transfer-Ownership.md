> Having a new owner manage the application will require the following steps to be completed.

### 1. Updating Firebase
To update the current members login to the [firebase console](https://console.firebase.google.com/) with the admin google account. From there, export the current json firebase and save it as a back up. Create a new json file and copy the current version over and update it with the new users and positions.

### 2. Create New Authentication with Rosefire
Go to the [Rosefire](https://rosefire.csse.rose-hulman.edu/) setup and follow the steps below (as of 7/21/2017):

1. Click Get Started!
2. Sign in with your Rose-Hulman account
3. Accept the default options
4. Check Yes for using Firebase
   * Open the [firebase console](https://console.firebase.google.com/) and select the triangle project
   * Select the gear next to Overview and click Users and permissions
   * Create a new service account, name it rosefire, make sure to **check furnish a new private key**, and set the file to json
   * Click create and save the downloaded file to your computer
   * Delete the old rosefire.txt at `triangle-rose-tech/TriangleWebsite/src/app/` and replace it with the new one

