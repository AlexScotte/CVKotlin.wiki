Data is stored in a Firebase RealTime Database and is presented and available in JSON format.

At startup, the application checks if there is already a local database corresponding to the application,
- If it does not exist, the application will recover the remote data thanks to the Firebase library. After recovering this data, it will create a local database using Realm to be able to use the application offline.
- If a local database already exists, the application will compare the versions, if the remote version is newer than the local version, then the local database is deleted then recreated with the updated data.

The application can be used offline if it contains local data. At startup the application tests if the device is connected to the internet:
- If it is connected, the application will execute the instructions above.
- If it is not connected and there is no local data, a message tells the user to restart the application after having connected to the internet
- If it is not connected but there is local data, a message warns the user that the data present may not be up to date.