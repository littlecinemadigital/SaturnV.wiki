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

# Branch Flow
[[https://github.com/littlecinemadigital/SaturnV/blob/master/branch_flow.jpg]]