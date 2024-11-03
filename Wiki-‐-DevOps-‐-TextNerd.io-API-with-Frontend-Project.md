### Welcome to the api-textnerd wiki!

Introduction: <br>
TextNerd.io stands out as a high-performance text conversion application, integrating modern technologies with best DevOps practices. Developed with Express.js for a dynamic API backend, it's deployed via Visual Studio Code to GitHub, and further to Heroku for reliable hosting. The app is rigorously secured, scanning for vulnerabilities with GitHub's CodeQL and secret scanning tools.

The frontend, crafted with Vue.js, is hosted on Azure's Static Web App service, ensuring global availability. Central to its design is security - all connections are HTTPS-secured, including API keys for restricted access. The API, offered through RapidAPI on a freemium model, allows subscribers and frontend users seamless, secure interactions.

In essence, TextNerd.io is a professionally designed, secure, and user-centric web application, ideal for those seeking a reliable and scalable text conversion solution.
![textnerd drawio](https://github.com/user-attachments/assets/eb2fca39-293d-40aa-ad0a-c9edf0cf1112)

![textnerd io drawio](https://github.com/mb-infrasyst/api-textnerd/assets/45152194/e5743211-f710-4df7-9a71-53a53b3045c7)

Step 1: Express.js Code Update and Push to GitHub<br>
Title: Initiating Express.js Backend Update<br>
Description: I start by updating the Express.js code for the API backend, ensuring all new features and fixes are included. Once the code is ready, I push these changes to the GitHub repository, where API keys and sensitive data are securely managed with GitHub Secrets.<br>
![image](https://github.com/mb-infrasyst/api-textnerd/assets/45152194/48f2709c-3fe1-4334-a9bf-146a7511921b)

Step 2: Express.js Continuous Integration with GitHub Actions<br>
Title: Automating Express.js Deployment<br>
Description: After pushing the code, GitHub Actions for the Express.js repository are triggered. These actions automate the testing and build processes, ensuring the code is ready for deployment to the production environment.<br>
![image](https://github.com/mb-infrasyst/api-textnerd/assets/45152194/7c72ed2d-00e4-4393-8d49-859c675ba4fd)

Step 3: Deploying Express.js API to Heroku<br>
Title: Backend Deployment on Heroku<br>
Description: Upon successful build and test completion, the Express.js API is deployed to a Heroku instance. Here, I configure the runtime environment, set up scaling options, and secure API keys with Heroku Config Vars for optimal performance and security.<br>
![image](https://github.com/mb-infrasyst/api-textnerd/assets/45152194/70098cd6-f191-43dc-a834-d94b2bd0a008)

Step 4: Publishing API on RapidAPI<br>
Title: API Availability via RapidAPI<br>
Description: With the backend API now live on Heroku, I publish the API on RapidAPI. This step involves setting up the API for public access with secure key authentication, managing subscriptions, and enabling users to connect to the API under a freemium model.<br>
![image](https://github.com/mb-infrasyst/api-textnerd/assets/45152194/38900a51-cfaa-4700-acc1-1bfacdddd2f2)

Step 5: Vue.js Code Update and Push to GitHub<br>
Title: Frontend Code Update<br>
Description: Moving to the frontend, I update the Vue.js code, ensuring the user interface is polished and responsive. After finalizing the changes, I push the updated code to its GitHub repository, using GitHub Secrets to safeguard API keys and sensitive data.<br>
![image](https://github.com/mb-infrasyst/api-textnerd/assets/45152194/113e546b-32ea-4948-b380-22e2e60a2a15)

Step 6: Vue.js Continuous Integration with GitHub Actions<br>
Title: Frontend Build and Deployment Automation<br>
Description: The push to the GitHub repository triggers the GitHub Actions for the Vue.js code, which automate the build, test, and deployment processes. These ensure that any updates meet quality standards before being deployed to the production environment.<br>
![image](https://github.com/mb-infrasyst/api-textnerd/assets/45152194/26110abb-4a59-4564-9d82-ecdfb292534a)

Step 7: Deploying Vue.js to Azure Static Web App<br>
Title: Frontend Hosting and Deployment<br>
Description: The Vue.js frontend is then automatically deployed to the Azure Static Web App service. This service provides a secure, scalable, and globally-distributed hosting solution for the frontend, ensuring it remains accessible and resilient.<br>
![image](https://github.com/mb-infrasyst/api-textnerd/assets/45152194/1198cc12-91a9-4481-98ab-e6136d9b7652)

Step 8: Accessing TextNerd.io via Secure Web Page<br>
Title: Secure and Reliable Text Conversion Service<br>
Description: Finally, users can access the TextNerd.io web application securely through the HTTPS-enabled site https://www.textnerd.io/. Here, they benefit from the robust backend and frontend infrastructure, enjoying a seamless text conversion experience.<br>
![image](https://github.com/mb-infrasyst/api-textnerd/assets/45152194/9f56cd3a-e370-4f4d-8c23-0cf2661b25b1)

Conclusion:<br>
In conclusion, the deployment of TextNerd.io illustrates a meticulous and secure workflow that bridges the latest in DevOps practices with cloud-based hosting solutions. Each step, from code updates to live deployment, has been carefully executed to ensure the integrity, security, and performance of the service. TextNerd.io stands as a testament to the synergy between modern web application development and DevOps excellence.

