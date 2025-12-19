_This is the notes for the proposed database schema. Included are details about tables, explanations, call outs for more info, etc._

## TODO List


*  Discuss : tblDevices 
   * do we need to add enclosure types?
   * isActive needed? Evaluate tblDeviceStatuses values first.
   * do we need to keep the history of a device if it moves between orgs?

* Discuss : tblTechnicians : add more details about the tech? email? OR tie to a user record?
* Discuss : tblDataCaptures : need to discuss how to flag a capture as problamatic, and do we need to log details elsewhere?

* Discuss : derived data storage



## Decisions / Action Items

* Discuss : table naming: tblCustomers vs tblOrganizations
  * Decision : tblOrganizations

* Discuss : location relationships
  * Decision : stick with upstream / downstream location for now (nullable)
  * Decision : tbd later: figure out a more fancy solution

* Discuss : tblLocations - add depth?
  * Decision : not at this time

* Discuss : tblProvisionedSensors 
  * Action: pull out calibration into new table

* Discuss : all timestamps shall be in UTC, timezone recording TBD. Various ways to do this. Should chat about them.
  * Action : figure out proposed spec

* Discuss : tblDevices : adding columns that can be turned on if the system finds an issue
  * Examples:
    * needsMaintenance, 
    * needsCalibration
    * isMalfunctioning, 
    * isInaccurate, 
  * Action : add these columns as needed during the development of any system analysis tools

*  Discuss : tblOrganizations
   * isActive and isDeleted. Do we need both?
   * a true delete is cleaner. But a delete flag allows you to avoid expensive delete actions in the db. really only comes into play if you have large tables and you need to delete out of them.
   * Action: drop isDeleted for now.

*  Discuss : Device logs requirements
   * Action: created tblDeviceLogs

## Table Notes. 
For more detailed DB information and relationships, consult the Miro board. Currently v3

**tblOrganizations**
- This table ties users together into groups.
- Devices "belong" to an org, not a user. This allows for places like businesses and community groups where people may come and go.
- For individual people who own a device, the system would still create an organization entry, but set the type to Individual. Could be changed later.
- Alternative names instead of org are possible, but highly suggest using one that means a group to avoid confusion.

**tblOrganizationTypes**
- A lookup table. Possible values: Community Group, Business, City Dept, Individual, etc.
- Establishes the organization type for UI, communication, etc.
- Values
> - Individual
> - Family
> - Association
> - Business
> - Government Organization
> - 

**tblUsers**
- This table holds the users.
- A user can exist without belonging to an organization. 

**tblUsersToOrganizations**
- This table ties user to organizations
- A user can belong to more then one organization

**tblUserRoles**
- A lookup table. Possible values: Admin, User, etc.
- Establishes the user's role within an organization.
- Values
> - Administrator 
> - User


**tblApiKeys**
- table that holds the active API keys assigned to an organization


***

**tblDevices**
- The primary device table, contains device information



**tblDeviceStatuses**
- lookup table. Used to indicate the current status of the device
- Values: 
> - In Use,
> - Provisioning
> - Provisioned
> - In Testing 
> - Pending Shipping
> - In Transit
> - Broken 
> - Lost 
> - RMA
> - In Maintenance
> - Retired



**tblDeviceHardwareVersions**
- lookup table. Used to indicate the version of the main hardware installed (not the sensor array)
- examples:

version number: 1.0
name: og device
description: rpi + orig sled + 3"

v: 1.1
n: og device and new sled
d: rpi + 3d sled  + 3"

2.0
n: 
d: esp + 3d sled  + 2"

2.0.1
n: 
d: esp + 3d sled  + 2"

2.1
esp (new board) + 3d sled  + 2"

**tblDeviceLogs**
- table for device logs

**tblMaintenance**
- Table for maintenance records.
- tied to device and user


**tblSensors**
- This table holds list of all sensor models that we can provision
- old sensor models can be flagged as retired so they can remain in the DB for data use, but can no longer be selected for provisioning, etc.
- Values
-> Andrew linked in discord


**tblSensorTypes**
- lookup table. Holds the type assigned to a sensor model
- Used to classify and group sensor models for UI helpfullness, 
- ex : In provisioning a standard sensor array, the UI could pre-filter the selectable sensor models by Type. So if we have two Temperature sensors available, then the list box will be filtered to just those two.
- Values
> - Camera
> - Temperature
> - pH
> - Dissolved Oxygen (DO)
> - Conductivity
> - Humidity 
> - Oxygen Reduction Potential (ORP)
> - Turbidity

**tblProvisionedSensors**
- this table contains records for every provisioned sensor. 
- when a sensor is provisioned by a tech, a record is added here.
- calibration data is included here. JSON seems good and can contain multiple calibration records within.
- set up to allow sensors to be provisioned without immediately adding them to a device.

**tblProvisionedSensorArrays**
- this table contains records for every provisioned sensor array. 
- when a sensor array is provisioned by a tech, a record is added here.
- calibration data is included here. JSON seems good and can contain multiple calibration records within.
- set up to allow sensors arrays to be provisioned without immediately adding them to a device.

**tblProvisionedSensorsToProvisionedSensorArrays**
- this table ties the Provisioned Sensors to the Provisioned Sensor Array

**tblProvisionedSensorArraysToDevices**
- this table ties the Provisioned Sensor Arrays to devices.
- a record is written here when a sensor array is installed in a device.
- table is set up to allow devices to have more then one sensor array in the case of an array replacement.

**tblTechnicians**
- table contains records for technicians who are provisioning sensors and arrays

***

**tblLocations**
- table that contains locations that can be deployed to
- db todo : PostGIS for lat & long

**tblDeployments**
- table that contains information about a device deployment
- tied to a location and device
- records the deployment of a device to a location over a span of time


**tblDataCaptures**
- the data capture table
- tied to a deployment record
- columns for image capture
- columns for the internal sensors and the sensor array sensors





