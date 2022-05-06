# Branching
this page details how to utilize GitHub branches and outlines protections placed on branches in the repo.

## Branch Style:
```main``` and ```develop``` are the two branches used to organize all the commits and work done in the repo. 
- ```main``` is the branch reserved for final versions and managing releases. 
- ```develop``` is the branch reserved for staging commits and testing before moving them to ```main```.

Additional branches can and *should* be created. Please follow this guideline when creating branches:
- Use ```develop``` as a base branch. 
- Use a branch to implement a specific feature, this branch should be appropriately named as ```feature/<feature-name>```.
  - Please use hyphens as the preferred spacing character to conform to Git / GitHub guidelines. 
- When you're finished with the feature, create a pull request to ```develop```.
  - There is currently no branch protection on ```develop```. **Please use your best judgement and test any changes you've made before merging**.

## Branch Protection:
Branch protection is used to ensure the safety of our branch organization and to ensure that everyone involved in the project has the opportunity to view and be aware of changes being made. 

- There is branch protection on ```main```. 
  - It requires one review from a different person. 
  - This applies to project administrators as well.

- Due to the small team size for this project, there is currently no branch protection on ```develop```.
  - Should the team grow, it's likely that the protection for ```main``` will move to ```develop``` and ```main``` will acquire stronger protection.