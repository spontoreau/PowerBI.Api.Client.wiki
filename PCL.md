PCL version is actually base on **ADAL V3.O alpha** and is actually consider as **unstable**.
**# DO NOT USE IT IN PRODUCTION ENVIRONMENT !**

The pre-release of Active Directory Azure Library on nuget only target Classic API for Xamarin application. On this repository, it's work on iOS with a Xamarin Unified API custom library.

This version isn't base on ConfigurationSection like the classic one, so a call to the Initialize method is need to prepare the PowerBIClient class to create Api instance.

The PCL will change when Azure team release the final version of ADAL V3.0.

