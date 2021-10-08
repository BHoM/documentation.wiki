# Introduction

Datasets are a way to store and distribute BHoMObjects for use by others. This could for example be a list of standard [structural materials](https://github.com/BHoM/BHoM_Datasets/tree/main/DataSets/Materials) or [section properties](https://github.com/BHoM/BHoM_Datasets/tree/main/DataSets/SectionProperties) as well as [global warming potential](https://github.com/BHoM/LifeCycleAssessment_Toolkit/tree/main/DataSets) for various materials.

The data should be serialised in a [Dataset](https://github.com/BHoM/BHoM/blob/main/Data_oM/Library/Dataset.cs) object, and the relevant .csproj file in the repo in which the Dataset is stored should have a post build event implemented that ensures that the Dataset is copied to the C:\ProgramData\BHoM\Datasets folder, for it to be picked up by the `Library_Engine`.

## Compliance

Compliance regulations for Datasets are outlined in https://github.com/BHoM/documentation/wiki/IsValidDataset

# Source

For users of the data to be able to verify where it is coming from, it is important to populate the [Source](https://github.com/BHoM/BHoM/blob/main/Data_oM/Library/Source.cs) object for the dataset. As many of the properties of the source as available should generally be populated, with an emphasis on the following:

### Title
The title of the publication/paper/website/... from which the data has been taken.

### SourceLink
A http link to the source. Important to allow users of the data to easily identify where the data is coming from.

### Confidence
Level of confidence both in the source as well as how well the serialised data in the BHoM dataset has been ensured to match the source. It should be noted that, independent of the confidence level on the Dataset, all Datasets distributed with the BHoM are subject to the [General Disclaimer](https://github.com/BHoM/BHoM_Engine/blob/main/Library_Engine/Query/GeneralDisclaimer.cs).

The confidence is split into 5 distinct categories, and the creator/distributor/maintainer of the dataset should always aim for the highest level of confidence as is achievable.


#### Undefined
Default value - assume no fidelity and no source.

Should generally be avoided when adding a new Dataset for distribution with the BHoM - one of the levels below should be explicitly defined.

#### None
The Dataset may not have a reliable source and/or fidelity to the source has not been tested.

To be used for prototype Datasets where no reliable data is available, and not for general distribution within the BHoM. 
#### Low
The Dataset comes from an unreliable source but the data matches the source based on initial checks.

For cases where no reliable source for the data type is available. Can be allowed to be distributed with the BHoM in circumstances where no reliable source can be found and the data still can be deemed useful.
#### Medium
The Dataset comes from a reliable source and matches the source based on initial checks.

For most cases the minimum required level of confidence for distribution of a Dataset with the BHoM. To reach this level of confidence, the Source object should be properly filled in, and a substantial spot checking of the data should have been made. If at all possible, maintainers of a Medium confidence level Dataset should strive to fulfil the requirements of High confidence.
#### High
The Dataset comes from a reliable source and matches the source based on extensive review and testing.

Highest level of confidence for BHoM datasets, and should generally be the aspiration for all Datasets included with the BHoM.

To achieve this, a clear testing procedure should generally be in place, which outlines how _all_ of the data points in the Dataset have been checked against the source data and/or verified by other means to be correct.