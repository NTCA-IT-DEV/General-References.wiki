## Version 4.2.2255 - Feb. 1, 2017

* [INTRODUCTION](#introduction)
* [DETAILS](#details)
* [FEATURES](#features)
* [KNOWN ISSUES](#known-issues)
* [ISSUES RESOLVED IN THIS RELEASE](#issues-resolve-in-this-release)



### INTRODUCTION
AppCentral web application serves as the central platform for internal applications developed within the ASP.NET Framework with optional extension links to other framework.  The application provides seamless access using Windows Authentication and only accessible through the NTCA network domain.


### DETAILS
>* Release Date: **February 1, 2017**
>* Version: **4.2.2255 (20170201.1)**
>* Site : http://NCPRODEXT (Internal Application) 



### FEATURES

1. **Windows Authentication & Approach**
> * Seamless access using Integrated Windows Authentication 
> * Uses Lightweight Directory Access Protocol (LDAP) to validate users access within the NTCA Domain
> * Visiting users are archived for additional validation use within the core framework applications
> * 3-Tier validation approach. (1) Client to server, (2) Server to database, (3) Database to client


2. **Separation of Concerns (SoC) Design**
> * Overall design approach are within Separation of Concern principles
> * Provides distinct access functionality for each application
> * Achieves full encapsulation within the define interface
> * Implements full modular mechanism 

3. **Accessible Framework Applications**
> * rPAY (R&S Request and Payments)
> * rFund (R&S Funding)

4. **Accessible Extension**
> * Internal Portal (eSolutions Hub Admin)
> * Benefits Adoptions






### KNOWN ISSUES

No known issues reported at this time. (Initial Release)


### ISSUES RESOLVED IN THIS RELEASE

No issues resolved in this release. (Initial Release)