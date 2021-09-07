We utilize a trunk based development process. Features are branched off the `staging` trunk.

## staging

This branch deploys to staging for QA review and testing

| Item      | Value |
| ----------- | ----------- |
| URL      | staging.domain.tld      |
| Database   | staging        |
| Password Protected | true |
| Required Reviewers | 2 |

## production 
This branch deploys to production. This environment points to the production database.


| Item      | Value |
| ----------- | ----------- |
| URL      | domain.tld      |
| Database   | production        |
| Password Protected | false |
| Required Reviewers | 3 |

## Feature Branch

When forking the trunk, utilize the Jira ticket as the label of your branch. For example, if you have ticket `AD-674` which is a feature to automatically select an image, the branch should be named `ad-674-automatic-image-selection` or similarly descriptive.

# Branch Flow
[[https://github.com/littlecinemadigital/SaturnV/blob/master/branch_flow.jpg]]