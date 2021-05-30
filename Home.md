Analytics Documentation Demo
============================
## Purpose
For each component in Analytics, I want to create a Markdown file for documentation we can store on git in FS repo.\
My idea is that we will have a repo for all our UV project documentation.\
In this repo, as new features are added, individuals will be required to fill in a MD template with the associated information regarding their project and update any associated dependencies in the other documentation files.

**Goals, Ideas, and Questions to be Answered:**

-    Is there a way to link MD file from documentation repo to the source code directory and populate each directory with the associated documentation for those components.
-    Can I create a MD template for others to allow others to quickly and efficiently add new documentation for a feature.
-    What should the review process on documentation look like?
-    Can we enforce checks that confirm if the engineer has added/updated documentation via GitHub UI?
-    Is there a way we can reuse template variables for definitions in MD files. E.g. when writing documentation about Abandoned Calls Widget, one can easily just add in the definition {{ abandonedCalls }}. This will help for maintainability and consistency acroos the documentation if we have definitions in ONE common source location.
