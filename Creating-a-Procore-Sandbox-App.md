This page details the process of creating a sandbox app in Procore. Procore has documentation on how to do this so this page adds additional details that are not _explicitly_ stated in the documentation to help alleviate any confusion that might occur when you -- the reader -- try to set up your own sandbox app. 

## Developer Account
Start by registering a developer account through Procore: [Procore Developers](https://developers.procore.com/).

Follow the steps outlined by Procore which can be found here: [Registering a New Developer Account](https://developers.procore.com/documentation/new-account)

## Create a New App
Using the Procore API requires that you create an app which can then be used to access Procore information. The steps for doing this are here: [Creating a New App](https://developers.procore.com/documentation/building-apps-create-new).

### Accessing and Setting up the Sandbox App
Once you have done these steps, you can log into a Sandbox company by navigating to [sandbox.procore.com](sandbox.procore.com) which will redirect you to login with the credentials you just created in a previous step. The Sandbox is setup similarly to any other Procore company and has some projects, documents, etc. that you can find. 

To use your app with this Sandbox company, you need to first setup a few things in your app.
1. Start by logging in with your new credentials here: [Procore Developers](https://developers.procore.com/)
2. Find the app you created (you might have multiple), click on it, and view the app overview. This page has a few key components that I describe below:
