### Versioning and Releases

The versioning strategy relates directly to creation of compiled releases, i.e. installers, and with the BHoM and its toolkits versioned together as a single package. 

Versions are classified as `major.minor.α/β.increment`

#### Alpha release
The current state of the master is compiled as an alpha release daily or on demand as required. 
Any alpha release will have major and minor version number according to the current development cycle, followed by alpha and an incremented release number, i.e. `major.minor.α.increment`. This means that the first three parts of the version will be static during one development cycle, with only the last digit being incremented for each daily build.

#### Beta release
A new beta release will be targeted periodically every couple of months/quarterly defining the end of a development cycle. When a beta is released it will be versioned with major and minor version according to the current cycle followed by `β.0`, i.e. `major.minor.β.0`. If a critical bug is found on this beta deemed necessary to fix before the next release, this can be pushed as a hotfix. If this happens, the last digit will be incremented, i.e. `major.minor.β.1` etc.

To start the next development cycle the minor version is incremented. This will generally happen just after each beta release.
For example `2.2.β.0` ≡ `2.3.α.0` would be released, with the next alpha release versioned as `2.3.α.1` as part of this current new cycle.

Example table of potential releases that could be made over development cycles:




| 2.1     |     | 2.2     |     | 2.3     |
|---------|-----|---------|-----|---------|
| 2.1.α.0 |     |         |     |         |
| 2.1.α.1 |     |         |     |         |
| 2.1.α.2 |     |         |     |         |
| 2.1.α.3 |     |         |     |         |
|   ...   |     |         |     |         |
| **2.1.β.0** | ≡  | 2.2.α.0 |     |         |
| _2.1.β.1_ |     | 2.2.α.1 |     |         |
|         |     | 2.2.α.2 |     |         |
|         |     |   ...   |     |         |
|         |     | **2.2.β.0** | ≡ | 2.3.α.0 |
|         |     | _No hotfix_ |     | 2.3.α.1 |
|         |     |   |     | 2.3.α.2 |
|         |     |         |     | ...     |
|         |     |         |     | **2.3.β.0** |
|         |     |         |     | _2.3.β.1_ |
|         |     |         |     | _2.3.β.2_ |
|         |     |         |     | ...     |


**Bold denotes deployed release**  
_Italic denotes hotfix_