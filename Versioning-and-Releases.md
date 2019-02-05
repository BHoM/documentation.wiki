### Versioning and Releases

The versioning strategy relates directly to creation of compiled releases, and with the BHoM and its toolkits versioned together as a whole as one package.

Versions are classified as `major.minor.α/β.increment`

#### Alpha release
The current state of the master is compiled as an alpha release daily and on demand as required. 
Any alpha release will have major and minor version number according to the current development cycle, followed by alpha and increment for release number, i.e. `x.x.α.releaseNumber`. This means that the first three parts of the version will be static during one development cycle, with only the last digit being incremented for each daily build.

#### Beta release
At the end of each development cycle, targeted periodically every couple of months/quarterly, a new beta will be released. When a beta is released it will be versioned with major and minor version according to the latest development cycle followed by beta and 0, i.e. `x.x.β.0`. If any critical hotfix is made to this version, the last digit will be incremented, i.e. `x.x.β.1` etc.

When a beta has been released it triggers the end of a development cycle and thereby the beginning of the next. This means that the minor version will be bumped for any upcoming daily release. I.e. as soon as for example `2.2.β.0` has been released, the next alpha release will be versioned `2.3.α.0`.

Example table of releases under a development cycle below:

| 2.1     |     | 2.2     |     | 2.3     |
|---------|-----|---------|-----|---------|
| 2.1.α.0 |     |         |     |         |
| 2.1.α.1 |     |         |     |         |
| 2.1.α.2 |     |         |     |         |
| 2.1.α.3 |     |         |     |         |
|   ...   |     |         |     |         |
| **2.1.β.0** | <-> | 2.2.α.0 |     |         |
| _2.1.β.1_ |     | 2.2.α.1 |     |         |
| _2.1.β.2_ |     | 2.2.α.2 |     |         |
| _2.1.β.3_ |     |   ...   |     |         |
|         |     | **2.2.β.0** | <-> | 2.3.α.0 |
|         |     | _2.2.β.1_ |     | 2.3.α.1 |
|         |     | _2.2.β.2_ |     | 2.3.α.2 |
|         |     | ...     |     | ...     |
|         |     |         |     | **2.3.β.0** |
|         |     |         |     | _2.3.β.1_ |
|         |     |         |     | _2.3.β.2_ |
|         |     |         |     | ...     |

**Bold denotes deployed release**

_Italic denotes hotfix_



#### ~~Beta release~~
~~A new beta release will be targeted periodically every couple of months/quarterly - where the minor version number will have been  incremented from the last beta, for example say from `2.1` to `2.2`. This version will then be called `2.2.β.0`. Further increments can be created as required for critical hotfixes on the beta.~~


#### ~~Alpha release~~
~~The current state of the master is compiled as an alpha release daily and on demand as required. 
As soon as a beta release has been made the master will be incremented to next minor version as an `x.x.α.0`. i.e. after `2.2.β.0` has been released, the next installer from the master will be called `2.3.α.0` with the last digit incremented for each daily build.~~