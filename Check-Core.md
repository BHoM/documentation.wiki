# Check-Core

**Trigger Status**: This check is automatically triggered when you raise a PR and push commits to that PR.

This check is currently only performed on the following repositories:
 - BHoM
 - BHoM_Engine
 - BHoM_Adapter
 - BHoM_UI

Check-Core will ensure that any changes to made to one of the core repositories does not cause any breaking changes within any downstream repository that is considered core to BHoM. This helps ensure any problems arising from changes to top-level repositories are caught early to be resolved appropriately.

| Repo | Core Dependants |
| ---- | ----------------- |
| BHoM | BHoM_Engine, BHoM_Adapter, BHoM_UI |
| BHoM_Engine | BHoM_Adapter, BHoM_UI |
| BHoM_Adapter | BHoM_UI |
| BHoM_UI | Rhinoceros_Toolkit, Grasshopper_Toolkit, Dynamo_Toolkit, Excel_Toolkit |