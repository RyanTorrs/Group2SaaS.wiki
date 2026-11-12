## How the app works:
* The `index.html` file gives the user a form to put images into. 
* The browser then sends the provided image to the Node.js server as a request to `/analyze`.
* The image is uploaded into memory as a buffer. It has to be 8MB or less. 
* The `server.js` sends that buffer to the Google Cloud Vision service using `ImageAnnotatorClient`. It sends the bytes directly to the Vision client. 
* The server then reads the response from vision (from `labelAnnotations`) and returns it to the html file which is displayed in the browser. 

## Files:
* The `index.html` in the public folder has a form that you can upload an image into and displays the results. The functionality didn't work on localhost testing but worked once uploaded to GAE.
* The `server.js` file in the root folder has all of the Express routes, has the code to handle the uploads, and handles the Vision requests and responses. 
* The `app.yaml` file specifies which Node.js version is being used. (Nodejs 24). 
* The `package.json` file has the dependencies and has the command that it needs to start the application. 

## Deployment: 
* The deployment was as simple as the other GAE projects, except this had a couple more steps at the beginning. 
1. We had to first make the Google App Engine project on the Google Cloud Console. We set up payment and set the region to `us-central`. 
2. We had to exit the GAE dashboard to go back to the regular Google Cloud Console dashboard. 
3. We accessed the APIs & Services tab, went to "Library" and then enabled the Google Cloud Vision API and the Google Cloud Build API. 
4. From there we used the Google Cloud CLI from within Webstorm to login to `gcloud` and set our project information. 
5. We set the Google Cloud project to the id: `group2saas`
6. Then we input the command: `gcloud app deploy`



