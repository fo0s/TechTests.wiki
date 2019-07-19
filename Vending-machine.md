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

All the vending machine settings are stored in json files contained in /data.
This was done so that multiple unique 'vending machines' can be created and
run at the same time. The classes are there to parse the data.

**warehouse.json**

`Pretty much the master file. When creating a new vending machine, the products`
`and settings are extracted from this file. Every time a vending machine is `
`'topped up', the values for the products decrease. Products don't grow on`
`trees after all.`

**vending_machine.rb**

`The main file. The user will interact directly with this class.`
`Checks if input matches what's on offer and acts accordingly.`
`Inputted amount is compared to product value and friendly`
`user prompts are triggered.`
`Pretty uncomplicated and straightforward.`

**maintance_person.rb**

`Every good machine needs a bit of TLC. Introducing alex our maintenance person.`
`Responsible for transferring products and currency from the warehouse.json file`
`and keeping track of quantities.`

**change.rb**

`The change converter. Changes whole values into pre assigned values that was given`
`to us from Cleo... like at the arcades. Works a treat.`

### TDD/BDD

Using the above criteria as MVP's, I used [RSpec](https://rspec.info/) in a [Cucumber](https://en.wikipedia.org/wiki/Cucumber_(software)) kind of way to break the problem 
down to a more readable scenarios. I find this helps to plan the project better giving me
an idea of where I should be headed several steps ahead. 

**CURRENT STATUS**

> [Coveralls] Set up the SimpleCov formatter.  
> [Coveralls] Using SimpleCov's default settings.  
> .......................  

> Finished in 0.04536 seconds (files took 0.75958 seconds to load)  
> 23 examples, 0 failures  

> [Coveralls] Outside the CI environment, not sending data.  

> COVERAGE: 100.00% -- 120/120 lines in 6 files  

# TODO

1. Everything works as asked. Needs to be tweaked   
2. Make it interactive. I plan on implementing a simple CSS based Sinatra run
ERB page. Will make it more usable than the terminal  
3. Rework some method names to make it more idiomatic
4. Maybe break up the classes... they are a bit too big at the moment
5. Maybe put it in a module to make it easier to run

