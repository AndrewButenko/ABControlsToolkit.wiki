To use this control you have to download and install the latest version of AB Controls Toolkit on your CDS instance that is available in [Releases](/AndrewButenko/ABControlsToolkit/releases).

You have to create the JS webresource with the function that accepts text string and returns promise with an array of strings that are shown as autocomplete list before configurating the control. Here is an example of such function:

```javascript
function getAutocompleteItems(searchText){
    !searchText && searchText = "";

    var fruits = ["apple", "orange", "lemon", "peach"];

    return new Promise(function(resolve, reject) {
        if (searchText === "") {
            resolve([]);
            return;
        }

        var result = fruits.filter(function(fruit){
            return (fruit.toLowerCase().indexOf(searchText.toLowerCase()) !== -1);
        });
        
        resolve(result.slice(0, 10));
    });
}
```

Once the code is written, deployed to the CDS as a webresource and published, control can be configured.
Configure control the way shown in the following animated image:

[[Images/TextAutocomplete_0001_ConfigureControl.gif]]

Save and publish the form.