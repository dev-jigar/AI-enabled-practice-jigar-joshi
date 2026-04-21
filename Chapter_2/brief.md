# Brief

We need to design a compact feature in the repositories github general settings page, Were we want a small check box to enable this feature having title "Automatically delete stale branches" with description "Stale branches will be deleted whenever it transpires". Upon checking, User will select unit (days/months/year) and enter numeric value to delete branch. Whenever branch it comes to pass this branch owner must be notified, upon acknowledgement stale branches must be deleted. 

# Assumptions

- We have monitoring tool by which timely checks and evaluation is performed.
- When conditions satisfied an email will contain list of branches to be deleted.
- Upon conforming by owner listed branches and it's all commits with changes would be untraceable.
- This feature will by default unable.
