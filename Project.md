## Technology stack

* nvm 
0.39.7
* node 
v21.6.2
* npm 
10.2.4
* code 
1.88.1
* Linux Mint 
21.3"
* nextjs 
* mongoDB


![pilatecnologica](https://github.com/photocifodev/Photos-DEV/assets/165818130/946c3885-ff00-47cc-b36a-7ec2a3bc24b0)


## **MockUP**

https://github.com/users/photocifodev/projects/1?pane=issue&itemId=58554287


## User stories
(https://github.com/users/photocifodev/projects/1?pane=issue&itemId=58554162)

1. The user should be able to view their photos located on different media: local (assets, hard disk, pendrive) or cloud (S3, drive, Google).

2. The user should be able to manage data for each photo (hashtags, dates, localization, metadata).

3. The user should be able to filter photos by the photos data.

4. The access to the app and to the photos should be controlled.



## Uses cases
(https://github.com/users/photocifodev/projects/1?pane=issue&itemId=58554230)

**1. The user should be able to view their photos located on different media: local (assets, hard disk/pendrive) or cloud (S3, drive, Google).**

Use cases:

1.1. - View Photos saved in the DB ; Without URL ---> goto Galery with photos that are in the DB

1.2. - URL empty ---> advising to the user ; keep on the Home page

1.3. - URL Not OK ---> advising to the user ; keep on the Home page

1.4. - URL-asset OK  ----> goto Galery with new photos added on the DB

1.4. - URL-S3 OK ----> goto Galery with new photos added on the DB

***


**2.  The user should be able to manage data for each photo (hashtags, dates, localization, metadata).**

Use cases:

2.1. - Edit data

2.2. - Save Data

***
**3. The user should be able to filter photos by the photos data.**
Use cases:

3.1. - Select not any Hashtag ----> load all photos from DB

3.2. - Select one Hashtag ----> load photos with this hashtag

3.3. - Select more than one Hashtag ----> load photos that contain at least one of the hashtags

***
**4. The access to the app and to the photos should be controlled.**

Use cases:
with hardcode user


## **Use cases UML**
https://github.com/users/photocifodev/projects/1?pane=issue&itemId=58554273


## **Project Structure/Domains**
https://github.com/users/photocifodev/projects/1?pane=issue&itemId=60429860


## Data Diagram
https://github.com/users/photocifodev/projects/1?pane=issue&itemId=58941092

## Folder structure

![estructuracarpetasNext](https://github.com/photocifodev/Photos-DEV/assets/74788643/ef1a1868-ad68-4639-b4a1-743a1aa78e61)

    1. Components: Here we store our components or reusable interfaces.
    2. Utils: Connection with MongoDB.
    3. Models: Here we define what data is stored in the database.

###  BackEnd Routes
![routebackend](https://github.com/photocifodev/Photos-DEV/assets/74788643/64672a13-e7d4-409f-bd8d-c8a3045d48f1)

    1. En App>Api>Route.js We save the backend routes.
    


## Fluxogram

