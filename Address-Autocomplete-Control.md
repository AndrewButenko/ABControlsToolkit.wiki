The main task of this control is making address entering routine easier and dicrease the number of misstypes.

# Basic Usage Instructions
1. To use this control you have to download and install the latest version of AB Controls Toolkit on your CDS instance that is available in [Releases](/AndrewButenko/ABControlsToolkit/releases).
2. Open the form where you want to use the control (as of now, 02/25/2021, Maker Experience doesn't support 3-rd Party Custom Controls so it's required to use Old Customization experience).
3. Add the field that will be used as a placeholder for the autocomplete control to the form and click "Change Properties".
4. Chose "Controls" tab, click "Add Control", select the "Address Autocomplete Control" control from the list of available controls and click "Add":
[[Images/AddressAutocomplete/AA_Add.png]]
5. Choose types of "Application Clients" that will use this control, bind fields to required control properties - Street, City, County (optional), Zip/Postal Code, State/Province and Country. During the address lookup, coordinates of address are provided as well so it's possible optionally bind Longitude and Latitude:
[[Images/AddressAutocomplete/AA_Configure.png]]
6. [Configure map provider settings](/AndrewButenko/ABControlsToolkit/wiki/Configure-Map-Provider-Settings).
7. It is required for the proper work of the control all of the fields bound to be present on the form (it doesn't matter if field is visible or not).
8. When all changes are done and published open the record form and start entering the address. If everything was configured the right way you should see the popup with list of the addresses and when address is chosen from the list correspond field have to be populated:
[[Images/AddressAutocomplete/AA_Demo.gif]]

# Extended Configuration
In order to enable extended configuration of the control create the JavaScript webresource with the function that returns the object of the following type:

```
{
    ParseAddress: Function
}
```
