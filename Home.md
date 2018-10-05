ALPRJS lets you use [ALPR](https://github.com/openalpr/openalpr) through javascript.

**Note: You MUST have ALPR CLI installed on your server/computer for this to work**
To install ALPR CLI run this set of commands

1. brew tap brewsci/science
1. brew install openalpr
1. brew install --HEAD openalpr

**How to use**
1. Copy file alpr.js to your project
1. Import alpr.js file to your javascript file
Ex:
`const alpr = require('./alpr.js');`

**Method**
To use ALPR call the function "alpr.decode()"
This methods returns a promise (see example below)

```alpr.decode("licensePlate.jpg").then((result) => {
  console.log("Found " + result.total + " license plate(s)");

  //loop through results
  // result.license.forEach(function(license, index){
  //   console.log("license [" + index + "] " + license);
  // });
  // result.licenseConfidence.forEach(function(license, index){
  //   console.log("license [" + index + "] Confidence: " + license);
  // });

  //check results by array index
  console.log(result.license[0]);
  console.log(result.licenseConfidence[0]);
}).catch((error) => {
  console.log(error);
});```

