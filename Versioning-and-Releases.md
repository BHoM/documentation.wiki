### Versioning and Releases

The versioning strategy relates directly to creation of compiled releases, and with the BHoM and its toolkits versioned together as a whole as one package.

Versions are classified as `major.minor.α/β.increment`


#### Beta release
A new beta release will be targeted periodically every couple of months/quarterly - where the minor version number will have been  incremented from the last beta, for example say from `2.1` to `2.2`. This version will then be called `2.2.β.0`. Further increments can be created as required for critical hotfixes on the beta.


#### Alpha release
The current state of the master is compiled as an alpha release daily and on demand as required. 
As soon as a beta release has been made the master will be incremented to next minor version as an `x.x.α.0`. i.e. after `2.2.β.0` has been released, the next installer from the master will be called `2.3.α.0` with the last digit incremented for each daily build.