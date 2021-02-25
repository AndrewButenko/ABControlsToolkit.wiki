# Composite Address Control
Few controls were not ported to the UCI interface during the transition from Classic UI and "Composite Address Control" was one of those few. This control gives the same experience user used to have in Classic Client and introduce few enhancements that were not available in the previous version:
* Showing/hidding of address fields without the code or business rules
* Control is available not only for OOB entities like account/contact/lead but for custom entities as well
* Lookup attributes are supported for "City", "State" and "Country" fields (all other fields support only text attributes)
* Formatting of the "Full Address" form the address fields can be customized using JavaScript
* Order of the "Address" fields in the composite pop-up can be customized using JavaScript

# Usage Instructions
1. To use this control you have to download and install the latest version of AB Controls Toolkit on your CDS instance that is available in [Releases](/AndrewButenko/ABControlsToolkit/releases).
2. Open the form where you want to use the control (as of now, 02/25/2021, Maker Experience doesn't support 3-rd Party Custom Controls so it's required to use Old Customization experience).
3. It's not possible to use "Address 1: Composite" field for OOB Entities so use/create custom field that will be used to store the "Formatted Address".
4. Place the field to the form, select it and click "Change Properties".
5. Chose "Controls" tab, click "Add Control", select the "Composite Address" control from the list of available controls and click "Add":
[[Images/CompositeAddress/CA_Add.png]]
6. Choose types of "Application Clients" that will use this control, bind fields to required control properties - Street 1, City, Zip/Postal Code and to optional if you have need - Street 2, Street 3, County, State/Province, Country. Address Fields that were not bound will not be shown in the popup window:
[[Images/CompositeAddress/CA_Configure.png]]
7. It is required for the proper work of the control all of the fields bound to be present on the form (it doesn't matter if field is visible or not).
8. When all changes are done and published open the record form and click on the "Address" field. If everything was configured the right way you should see following popup:
[[Images/CompositeAddress/CA_Popup.png]]