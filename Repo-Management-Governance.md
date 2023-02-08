# Initial Repo Creation

The IHE owners are responsible for assuring that a repo is needed. They get requests from IHE co-chairs. There are three kinds of repo in use today:

1. Committee business -- used for general committee business. Should not be used for publication authoring.
1. Implementation Guide -- used for publications that are using the IG Publisher. These will be interfaced with the HL7 managed IG continuous integration build infrastructure. Formal publications do not use the CI build infrastructure.
1. Basic Publication -- used for html publications that are not using the IG publisher. Usually using markdown.

There are other repositories for various functions.

# Pre-Publication

Prior to a formal publication, the repository will often be open to all of the committee members for the domain owning the repository. This enables full participation. Some domains may choose to be more restricted.

# Post-Publication

Once a publication has been published (on profiles.ihe.net) then IHE needs to track all changes. Any requested changes should have a github Issue explaining the problem being resolved. Requested changes must be done by a pull-request that is approved by a co-chair of the domain.

Thus when a publication is published, the repository must be protected in the following way:

## the collaboration settings are updated: 

  - the co-chair team is given Admin, 
  - the domain committee team is given Write access.

## the branch protection will be set to 

  - Require pull requests before merging, 
  - with one approval, and 
  - conversations must have resolution