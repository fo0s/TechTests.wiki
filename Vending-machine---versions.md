**v0.3.2**
- Added ChangeConversion class. Returns how much change to give back 

**v0.3.1**  
A lot happened with this one
- New feature based on the third specification
  - Added a maintenance person (class) to look after the vending machines! Their name is alex... welcome alex!
  - alex takes a listing of products from the warehouse (json)
  - alex gets the prices for the items from the warehouse and adds it to the vending machine.Ad
   This has been done to allow for scalability

  - alex then deducts what has been taken from the warehouse
  - alex is due to get employee of the month

TODO: Vending machine product monitor. Right now assumes all is okie dokie

**v0.2.3**
- Refactored some code
- Added edge case feature test
- Added 2 more condition tests

**v0.2.2**
- Gives requested item with denominator if too high a number was inputted
- Friendly output

**v0.2.1**
- Added second specification as a feature test
- It checks amounted inputted amount verses item price
  - Throws an error if not enough
  - Tells you how much you need in order to get the item
  - Although item listed as London price it is not to scale

**v0.1.5**
- Added some edge case scenarios
- Refactored some of the main code and the test code

**v0.1.4**
- User can now compare amount inputted against item in json file
- First successful feature test pass

**v0.1.3**
- Added json reader and parser
- Added simple product finder
- That's it for now

**v0.1.2**
- Added first feature test based on the first set of specifications 
- Created VendingMachine class
  - When initialised it waits for a data_source
  - Has  a temporary output value
- First unit test
- Added `products_test.json` file in /data. Instead of storing values in arrays ad hashes I'm instead going to go down the storing all values in json file path.

**v0.1.1**  
- Project Setup  
- Set up Rspec with customised spec_helper.rb  
- Gemfile includes all testing gems that will be initially needed  

