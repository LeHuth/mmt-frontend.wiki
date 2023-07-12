<img width="2271" alt="Untitled" src="https://github.com/LeHuth/mmt-frontend/assets/73338557/fa1f83cd-c8ed-41da-be2e-1e5c6823d402">
![something](https://github.com/LeHuth/mmt-frontend/assets/73338557/eb6ca2b5-bc31-4fcd-8e32-fc96fe053e21)
![tech_stack_mmt](https://github.com/LeHuth/mmt-frontend/assets/73338557/eb6ca2b5-bc31-4fcd-8e32-fc96fe053e21)

# Our Web App Architecture

## Overview

This document describes each component of our web app's architecture and their respective roles.

### Frontend

1. **Nuxt3**: Our application is built on Nuxt3, a Vue.js framework that we've leveraged to create a universal web application. It handles our requests, renders our pages, and manages our routes.

2. **Tailwind CSS**: We're using Tailwind CSS to rapidly build our custom user interfaces. This utility-first CSS framework lets us create responsive designs directly in our markup.

3. **DaisyUI**: DaisyUI, a plugin for Tailwind CSS, is employed in our app to provide pre-built components and simplify UI styling.

4. **MapTiler**: Our mapping platform, MapTiler, powers our map interfaces and location-based data functionality.

### Backend

1. **Node.js**: Our web app's backend services run on Node.js. It's our chosen JavaScript runtime for building fast and scalable network applications.

2. **Express.js**: We've built our web server on Express.js, a minimal and flexible Node.js web application framework that provides a robust set of features for our app.

3. **Mailtrap**: For safe email testing in staging and development, we're using Mailtrap. It's a fake SMTP server where we can view and inspect outgoing emails without them reaching the intended recipients.

4. **Nodemailer**: Our server uses the Node.js module, Nodemailer, to send transactional emails, such as password resets and email confirmations.

5. **Google Cloud Storage**: We're storing images uploaded by users in Google Cloud Storage, a scalable, durable, and highly available object storage service. We then store links to these images in our database.

6. **Nominatim API**: The Nominatim API, a search engine for the OpenStreetMap database, is what we use to convert address data into geographic coordinates for our mapping and location-based services.

### Infrastructure and DevOps

1. **Digital Ocean App Platform**: We host our application on the Digital Ocean App Platform, which allows for easy deployment, scaling, and management without manual server or infrastructure management.

2. **GitHub / GitHub Projects**: Our application's source code resides in GitHub, which provides us with version control and source code management. We also use GitHub Projects for project management, tracking issues, and organizing tasks.

