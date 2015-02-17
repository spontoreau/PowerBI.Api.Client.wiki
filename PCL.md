PCL version is actually base on ADAL V3.O alpha and is actually unstable.

The pre-release of Active Directory Azure Library on nuget only target Classic API for Xamarin application. That's why it can't work with Xamarin.Forms and Unified API for the moment...

This version isn't base on .config file, so a call to initialize method is need to prepare the PowerBIClient class to create api instance.

More informations on PCL version when Azure team will release the final version of ADAL V3.0.