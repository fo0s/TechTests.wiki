# Vending machine

## Specifications

The tech test involves making a vending machine capable of;

- Once an item is selected and the appropriate amount of money is inserted, the vending machine should return the correct product

- It should also return change if too much money is provided, or ask for more money if insufficient funds have been inserted

- The machine should take an initial load of products and change. The change will be of denominations 1p, 2p, 5p, 10p, 20p, 50p, £1, £2

- There should be a way of reloading either products or change at a later point

- The machine should keep track of the products and change that it contains

As well as the functional requirements on the previous slide we also want your
solution to:

- Be written in ruby
- Have tests
- Include a readme - think of it like the description you write on a github PR.
Consider: explaining any decisions you made, telling us how to run it if it’s not
obvious, signposting the best entry point for reviewing it, etc...

The bulk of our score comes from how you completed these functional and
non-functional requirements. We also evaluate:

- How idiomatic your ruby code is
- The OO design of your classes and methods
- The simplicity of your solution

### Method

All the vending machine settings are stored in json files contained in /data 

**products.json**  
`{ 'Water': [ 2, 1 ], 'Snickers': [ 1, 0 ] }`  
Product : [ price, how many there are ]

The program checks; **(inputted amount) vs (does the item exist)** against the json file.  
If all goes well you get your item, otherwise a error is returned.

### TDD/BDD

Using the above criteria as MVP's, I used [RSpec](https://rspec.info/) in a [Cucumber](https://en.wikipedia.org/wiki/Cucumber_(software)) kind of way to break the problem down to a more readable kind of way.

**CURRENT STATUS**

> [Coveralls] Set up the SimpleCov formatter.  
> [Coveralls] Using SimpleCov's default settings.  
> .......................  

> Finished in 0.04536 seconds (files took 0.75958 seconds to load)  
> 23 examples, 0 failures  

> [Coveralls] Outside the CI environment, not sending data.  

> COVERAGE: 100.00% -- 120/120 lines in 6 files  