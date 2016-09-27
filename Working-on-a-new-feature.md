This page is aimed at defining how we should be working on the code base in order to follow correct code versioning practices

# Using SourceTree
SourceTree is the recommended tool to use to manage the branches that you are working on
To create a new branch, ensure that your current focus is on the **master** (double click on master, should be highlighted)

## Creating a branch
In SourceTree, in the top ribbon panel, click branch.
For the name **Use the UC ID**

## Lifetime of a branch
A branch should **ONLY** be used to implement the corresponding User Card. Once that user card has been implemented and tested, the code should be merged back into master. Then, to work on a new feature or fix an defect, you **must** create a new branch.