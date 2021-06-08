### For development, branches are organized as follows:
 * The **main** branch is for final releases and major versions, and should not be pushed to directly
 * The **dev** branch is for development, and collects changes from feature branches together
 * **Feature** branches (or side branches) are individually-created branches for specific features, and are merged to dev when complete (Ex: "professor-dashboard" could be a branch for adding a dashboard accessible by professors)

### Merge/pull request flow:
**feature branch** _--(merged when finished)-->_ **dev** _--(merged when a release is complete)-->_ **main**

### When you want to make a new feature:
Please switch to the **dev** branch first, then create a **feature branch** from there.  When you're done developing on the feature branch, create a pull request to merge from the **feature branch** back to **dev**.


Questions or suggestions to change this process are always welcome.