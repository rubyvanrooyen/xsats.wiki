# Xsats Target and Observation Management

<img align="right" src="https://github.com/rubyvanrooyen/xsats/blob/main/wiki_images/TOMSechosystem.png" height = 350px>
The TOM Toolkit provides the basic software framework for housing and management of transient target information. 
Each TOM installation provides a common interface and contains a basic SQLite database to house the relevant per target/observation information.    
This structure is cross-compatible with all TOM systems and if made available, can be used to request observations from all observatories in the TOM network.

Once installed, a TOM is created for each observer or research group to manage the observation of targets of interest relevant/specific to the their proposal.    
```
<You need a link to the installation instructions for a TOM>
```

By providing cross-compatibility through shared information design observation management is simplified by auto-populating target information when available, requiring minimal additional input from the user, and plug-in requests for observations with defined operational fields.
Depending on the observatory module, additional info can be stored and more field auto-filled depending on observation request criteria, or even linked directly to the telescope API.

The main ingredient in a TOM is a target.
All relevant target information must be inserted into the TOM database.
Various methods for getting target information into the TOMs DB exist:
* Alerts    
Either existing implementations, or a target being broadcasted by a slave or lead telescope, ATELs or other TOO alerts such as flaring and ecliptic events.
* Manual entry
* Catalogues   
Can be used to directly search and insert a target, or in case of manual or alert targets, to expand the target information (if available)


---


<img align="left" src="https://github.com/rubyvanrooyen/xsats/blob/main/wiki_images/TOMworkflow.png" height = 750px>

## Deploying a TOM system
The basics steps to set up a TOM system by migrating an existing application based on emails (`Xsats`)

**Aim**:
* Harvest target alerts, or upload catalogs of targets of interest to the project science goals.
* Search and cross-match additional information on targets from catalogs and archives.
* Store information from the project’s own analysis of the targets, related data and observations.
* Provide informative displays of the targets, data and observing program.
* Provide flexible search capabilities on parameters that are relevant to science.
* Provide tools to plan appropriate observations.
* Enable observations to be requested from telescope facilities.
* Receive information about the status of observation requests.
* Harvest data obtained as a result of their observing requests.
* Facilitate the sharing of information and data.

**Steps**:
* Build custom alert to find overlap target
* Add a TOM alert broker
* Create an appropriate target and associated VO information
* Add SALT as telescope for target observation planning
* Add SALT observation request/submission procedure using API
* Data management

---


## Implementation

The TOM interfaces with alert broadcast and telescope systems via plug-ins provided by the observatories.   
```
<and you need to add instructions on how to add your code to the TOM as an alert>
```


