Welcome to the OpenSourceMano wiki!


## 4.5. Microsoft Azure
### 4.5.1. Preparation for using Azure in OSM

1. Obtain Azure credentials and tenant from Microsoft Azure
In order to use a VIM target based on Azure, the following information needs to be gathered:

* Azure `subscription Id`:
Go to Portal.azure.com > Subscriptions > Azure-Abonnement 1
f0066f70-b071-4a24-9647-adb91c376c46

* Azure `application Id`, to be used as `client Id`:
Go to Portal.azure.com > App Registrations > OSM
03bbf7f7-83e3-4a35-8f83-b11e69e7121d

* The `authentication key` to be used as `client secret`:
Go to Portal.azure.com > App Registrations > OSM > Certificates & secrets > Client Secret
55d0d3b3-3b8e-49c6-a08c-bd8f1f28e213

* The `tenant Id`, to be created or obtained in the Microsoft portal:
Go to Portal.azure.com > Azure Active Directory > Properties
044552ab-a16d-4e47-aad6-f2ba02073222