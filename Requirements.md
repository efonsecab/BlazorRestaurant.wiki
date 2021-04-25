# Requirements

## External Libraries
* System must use [PTI.Microservices.Library](https://github.com/efonsecab/PTI.Microservices.Library) to speed up development 
of Azure related functionality, e.g. Azure Storage, Azure Speech, Azure Translator.

## Best Practices and Complexity
* System must use Best Practices and Recommended Patterns, but without falling into over-architecture, and over-complexity, 
therefore we are purposely avoiding using CQRS and Mediator Patterns.

## Automated Testing
* Right from the start, the system must have Integration Tests using MSTest.
* We are purposely avoiding mocking in pro of using TestServer in order to execute the logic as close as possible to the Real Scenarios.

## Roles
System will have two roles: 1. Admin, 2. User. These roles will be managed using the database in order to avoid modified the Azure AD B2C app manifest for application roles.

## Initial Data
System will be preconfigured with 
* Roles
* * Admin
* * User

## Login
* System must allow users to Log In with: Twitter, Facebook, and Local Accounts using Azure AD B2C

## Sections
* System must have two sections: 1. Admins 2. Users

## Admin Pages
* System must allow admins to Configure the Restaurant Profile: including Restaurant Full Address.
* System must allow admins to Add Images, these will be stored using Azure Blob Storage.
* System must allow admins to Add Food Products
* System must allow admins to Add, Edit, and Delete Roles
* System must allow admins to see a the List of Users in the System.
* System must allow admins to Add Users to Roles as Well as Remove them from Roles
* System must allow admins to Add Promos
* System must allow admins to Add Delivery Sources, these are the places orders can be delivered from.
* System must allow admins to Set a Delivery Source for the desired orders. System will recommend Delivery Sources based on Order Destination Address.

## Promos
* System must display Promos in Home page, to everyone.

## Orders
* System must allow logged in Users to order food.

## Optimized Delivery Routes
* System must be cable of recommending optimized Delivery Routes for the orders. PTI.Microservices.Library must be used for this.

## Other
* System must support Localization. Initial Languages supported will be: 1. Spanish (Main) 2. English


