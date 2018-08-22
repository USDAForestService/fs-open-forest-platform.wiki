# **Product Vision**
**FOR** U.S. Citizens, USDA Partners, and Private Industry

**WHO** applies for a USFS permit

**THE** Open Forest Product

**IS A** two-way interaction-focused online application

**THAT** provides end-to-end online permitting

**UNLIKE** the current inconsistent and restrictive manual process

**OUR SOLUTION** focuses on customer service and experience

***

| Release Name  | Status |
| ------------- | ------------- |
| [Middle Layer API](https://github.com/18F/fs-permit-platform/wiki/USDA-Open-Forest-Product-Roadmap#release-middle-layer-api)  | Complete  |
| [Special Uses Intake Module](https://github.com/18F/fs-permit-platform/wiki/USDA-Open-Forest-Product-Roadmap#release-special-uses-intake-module)  | Complete  |
| [Christmas Tree Module](https://github.com/18F/fs-permit-platform/wiki/USDA-Open-Forest-Product-Roadmap#release-christmas-tree-module)  | Complete  |
| [MBS NF Special Uses in Beta](https://github.com/18F/fs-permit-platform/wiki/USDA-Open-Forest-Product-Roadmap#release-mbs-nf-special-uses-in-beta)  | [**In Progress**](https://github.com/18F/fs-permit-platform#reports?report=release&release=5b5a569dad2362721e25eda8)  |
| [Christmas Trees in Pilot](https://github.com/18F/fs-permit-platform/wiki/USDA-Open-Forest-Product-Roadmap#release-christmas-trees-in-pilot)  | [**In Progress**](https://github.com/18F/fs-permit-platform#reports?report=release&release=5b5a5745ad2362721e25edce)  |
| [MBS NF Special Uses in Production](https://github.com/18F/fs-permit-platform/wiki/USDA-Open-Forest-Product-Roadmap#release-mbs-nf-special-uses-in-production)  | Committed  |
| [Scale Up to Include Additional Field Units](https://github.com/18F/fs-permit-platform/wiki/USDA-Open-Forest-Product-Roadmap#release-scale-up-to-include-additional-field-units)  | Forecast  |
| [Allow More Permit Types](https://github.com/18F/fs-permit-platform/wiki/USDA-Open-Forest-Product-Roadmap#release-allow-more-permit-types)  | Forecast  |
| [On-board Additional Forests](https://github.com/18F/fs-permit-platform/wiki/USDA-Open-Forest-Product-Roadmap#release-on-board-additional-forests)  | Forecast  |
| [Allow More & Extend Business Workflows](https://github.com/18F/fs-permit-platform/wiki/USDA-Open-Forest-Product-Roadmap#release-allow-more--extend-business-workflows) | Forecast  |
| [SUDS Redesign Integration](https://github.com/18F/fs-permit-platform/wiki/USDA-Open-Forest-Product-Roadmap#release-suds-redesign-integration) | Forecast  |

## [**Approved Open Forest Architecture**](https://github.com/18F/fs-online-permitting/wiki/Ongoing-site-architecture)
***

# **Release: Middle Layer API**
***
## **Goals**
* Build API that allows data to be passed to SUDS
## **Metrics**
* Integrate Open Forest Data to Legacy SUDS (in dev)
## **Features**
* Technical connection to SUDS
## **Key Activities**
* Discovery research
* Project Wiki
* Stakeholder Mgmt
## Status: **Complete**
## **Key Dependencies**
* Legacy SUDS
* Cloud.gov

# **Release: Special Uses Intake Module**
***
## **Goals**
* Build workflows for Special Use application and modernization
## **Metrics**
* Validated workflows
## **Features**
* Complete and submit application
* Approve/Reject/Hold 
* Modify Application
## **Key Activities**
* Discovery research
* User Testing
* Stakeholder Management
## Status: **Complete**
## **Key Dependencies**
* Legacy SUDS
* Cloud.gov
* eAuth, Login.gov
* Middlelayer API
* GSA gSuite email

# **Release: Christmas Tree Module**
*** 
## **Goals**
* Build workflows for paying for and printing Christmas Tree permits
## **Metrics**
* Validated workflows
## **Features**
* Complete and submit form
* Make Payment
* Print Permit
## **Key Activities**
* Discovery research
* Demo release
* Usability Testing
## Status: **Complete**
## **Key Dependencies**
* Pay.gov
* Cloud.gov
* eAuth, Login.gov
* Middlelayer API
* GSA gSuite email

# **Release: MBS NF Special Uses in Beta**
***
## **Goals**
* Pilot forest can use the Open Forest Systems
* Non-commercial & temporary outfitter guide permit types are in the ePermits system
* All critical workflows are represented in the ePermits system
## **Metrics**
* Usability
* Bugs Identified & Resolved
* User satisfaction
* Metrics may change using real vs fake data
## **Features**
* Non-commercial Permit
* Temporary Outfitter Guide Permit
## **Key Activities**
* 
## Status: [**In Progress**](https://github.com/18F/fs-permit-platform/pulls#reports?report=release&release=5b5a569dad2362721e25eda8)
## **Key Dependencies**
* Roles
* eAuth & Login.gov

# **Release: Christmas Trees in Pilot**
***
## **Goals**
* Pilot forests can use the Open Forest Systems
* Christmas permits are in the ePermits system
* All critical workflows are represented in the ePermits system
## **Metrics**
* Number of permits issued via Open Forest vs current medium. Equivalent to # of trips saved
* Permit administration time saved
* Customer time saved
## **Features**
* Point of Sales System Shopping Cart
* Christmas Tree Permit Payment
* Christmas Tree Permit Printing
* Business Intelligence (Reporting)
## **Key Activities**
* 
## Status: [**In Progress**](https://github.com/18F/fs-permit-platform/pulls#reports?report=release&release=5b5a5745ad2362721e25edce)
## **Key Dependencies**
* Pay.gov

# **Release: MBS NF Special Uses in Production**
***
## **Goals**
* Pilot forest can use the Open Forest Systems
* Non-commercial & temporary outfitter guide permit types are in the ePermits system
* All critical workflows are represented in the ePermits system
## **Metrics**
* Number of permits issued via Open Forest vs current medium
* New Relic Metrics
* Permit administration time saved
* Customer time saved
## **Features**
* Non-commercial Permit
* Temporary Outfitter Guide Permit
## **Key Activities**
*  
## Status: **Committed**
## **Key Dependencies**
* Roles
* eAuth & Login.gov

# **Release: Scale Up to Include Additional Field Units**
***
## **Goals**
* Additional forests can use the Open Forest System
* Provide the public with more flexible and online options for obtaining permits to use their public lands
* Provide faster, more usable service to the public
* Eliminate doubt and uncertainty during the permitting process
* Standardize aspects of the permitting program across forests, resulting in an experience that is perceived as more fair
* Reduce the workload for employees involved in the permitting process, so they can spend their time better serving the public, the land, and the agency
* Drive related business process improvement
## **Metrics**
* Number of forests using the app
* Number of permits issued via Open Forest vs current medium
* Permit administration time saved
* Customer time saved
## **Features**
* Non-commercial Permit
* Temporary Outfitter Guide Permit
* Christmas Tree Permit
* User Management Tools/Workflows
* Improved Site Navigation
* Reporting
## **Key Activities**
* 
## Status: **Forecast**
## **Key Dependencies**
* Design Researcher
* Dev Team
* PaaS Solution (move off of Cloud.gov)

# **Release: Allow More Permit Types**
***
## **Goals**
* All forests can use the Open Forest System
* Additional permit types are in the ePermits system
* Provide the public with more flexible and online options for obtaining permits to use their public lands
* Provide faster, more usable service to the public
* Eliminate doubt and uncertainty during the permitting process
* Standardize aspects of the permitting program across forests, resulting in an experience that is perceived as more fair
* Reduce the workload for employees involved in the permitting process, so they can spend their time better serving the public, the land, and the agency
* Drive related business process improvement
## **Metrics**
* Dependent on permit types chosen
## **Features**
* Apply for additional USFS permit offerings (TBD) 
## **Key Activities**
* 
## Status: **Forecast**
## **Key Dependencies**
* 

# **Release: On-board Additional Forests**
***
## **Goals**
* All forests can use the Open Forest System
* Additional permit types are in the ePermits system
* Provide the public with more flexible and online options for obtaining permits to use their public lands
* Provide faster, more usable service to the public
* Eliminate doubt and uncertainty during the permitting process
* Standardize aspects of the permitting program across forests, resulting in an experience that is perceived as more fair
* Reduce the workload for employees involved in the permitting process, so they can spend their time better serving the public, the land, and the agency
* Drive related business process improvement
## **Metrics**
* Dependent on permit types chosen
* Dependent on discovery research
## **Features**
* Apply for additional USFS permit offerings 
## **Key Activities**
* 
## Status: **Forecast**
## **Key Dependencies**
* Design Researcher

# **Release: Allow More & Extend Business Workflows**
***
## **Goals**
* All forests can use the Open Forest System
* Additional permit types are in the ePermits system
* Provide the public with more flexible and online options for obtaining permits to use their public lands
* Provide faster, more usable service to the public
* Eliminate doubt and uncertainty during the permitting process
* Standardize aspects of the permitting program across forests, resulting in an experience that is perceived as more fair
* Reduce the workload for employees involved in the permitting process, so they can spend their time better serving the public, the land, and the agency
* Drive related business process improvement
## **Metrics**
* Number of permits issued via Open Forest vs current medium
* Permit administration time saved
* Customer time saved
## **Features**
* Apply for additional USFS permit offerings
## **Key Activities**
* 
## Status: **Forecast**
## **Key Dependencies**
*  

# **Release: SUDS Redesign Integration**
***
## **Goals**
* Boundaryless information flow b/w Open Forest and next generation SUDS
## **Metrics**
* TBD
## **Features**
* Open Forest Data Integration with NexGen SUDS
## **Key Activities**
* 
## Status: **Forecast**
## **Key Dependencies**
*   