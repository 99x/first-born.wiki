![](https://user-images.githubusercontent.com/24349997/55307073-f5018300-5473-11e9-8f34-7d41680783fe.png)

## Welcome to the Migration guidelines

Link to Ts-migration tasklist - [Ts-migration board](https://github.com/99xt/first-born/projects/1) 

following is the plan for the migration process

### Step 1
Replacing propTypes with types and interface for Props
* This should start by Variables -> utils 
* Each file can be treated as an independent component
* Only the types shall be changed, but shouldn’t change any properties in components


### Step 2
Replacing propTypes with types and interface for Props

* This should start by Atoms 
* End of each migration of components should test the component
* contributor shall take care of related unit test cases of the component


### Step 3
* This should start by molecules -> organisms
* Each sub-components within molecules and organism should treat as a single item and would be nice If 1 contributor can work on 1 item
* End of each migration of components should test the component

 
### Step 4
* Finalize the full product and running an integration testing.