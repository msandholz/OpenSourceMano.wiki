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

2. Create Microsoft Azure Resource Group
All Azure resources for a VIM target will be created in the same `resource group`. This `resource group` should be created before adding the VIM target and will be provided as a configuration parameter. In case it has not been previously created, this resource group will be created implicitly. 
´resource group = OpenSourceMANO´

3. Create Microsoft Azure Virtual Network
The virtual networks created for the Azure VIM will all be created as subnets from a base virtual network. This base virtual network should be created before adding the VIM target and will also be provided as a configuration parameter.

In case it has not been previously created this `resource group` will be created implicitly.

It is also recommended to create a management network for the VIM network services.

4. Image selection
Azure does not allow the creation of custom images, so you need to make sure that your VNF packages include a reference to an appropriate alternative image in Microsoft Azure’s image repository.

**NOTE:** In case you are creating a VNF Package from scratch, please note you should use the full Azure image name: ´publisher:offer:sku:version´ (e.g. Canonical:UbuntuServer:18.04-LTS:18.04.201809110).

5. Flavor selection and machine tier
Microsoft Azure has a number of pre-created flavors available that cannot be changed. Hence, OSM will determine the flavor to be used based of the VDU requirements in the package, in terms of number of CPUs, RAM and disk.

In the Azure portal there are also different virtual machine tiers available, intended for different purposes: e.g cheaper machine serie ´Basic´ with no guaranteed throughput or more expensive machines with guaranteed throughput. For that reason, OSM allows to specificy such machine tiers in the VIM target definition by using the ´flavors_pattern´ parameter. For example, a `Basic` cheaper tier can be selected when defining the VIM target of a development environment, and specify a more advanced tier for the VIM target of the production environment.

4.5.2. Adding Microsoft Azure as VIM target in OSM
To sum up, in order to defice a VIM target with Azure, the following command and options should be used:
```
osm vim-create --name azure --account_type azure --auth_url http://www.azure.com --tenant "tenantid"
    --user "XXX" --password "azurepwd" --description "Azure site"
    --config "{region_name: westeurope, resource_group: 'osmRG', subscription_id: 'azuresubs',
     vnet_name: 'osm_vnet', flavors_pattern: 'flavors_regex'}"
```

Azure credentials and tenant configuration:
* `user`: Azure application Id
* `password`: Azure authentication Key
* `subscription_id`: Azure subscription Id
* `tenant`: Azure tenant Id

Additional required configuration:
* `region_name`: Region to be used for the deployment
* `resource_group`: Resource group to be used as base for all resources created for this VIM
* `vnet_name`: Virtual name used as a base for this VIM subnets

Additional optional configuration:
`flavors_pattern`: Regular expression to be used during flavor selection. This allows to select the desired virtual machine tier.


osm vim-create --name azure --account_type azure --auth_url http://www.azure.com --tenant 044552ab-a16d-4e47-aad6-f2ba02073222 --user "f5514901-81da-47bd-9bfb-62a32345d14e" --password "yl~V0.19-23jooMjlG~CpVJN6mJ9uV-hPL" --description "Azure VIM" --config "{region_name: westeurope, resource_group: 'OpenSourceMANO', subscription_id: 'f0066f70-b071-4a24-9647-adb91c376c46', vnet_name: 'OpenSourceMANO-vnet', flavors_pattern: 'flavors_regex'}"