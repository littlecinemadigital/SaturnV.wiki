We utilize branches for CI/CD deployment phases.

## develop

This branch is for ongoing feature development. Each branch is automatically deployed by CircleCi upon merge.

| Item      | Value |
| ----------- | ----------- |
| URL      | dev.domain.tld      |
| Database   | development        |
| Password Protected | true |
| Required Reviewers | 2 |

## staging

This branch deploys to staging for QA review and testing

| Item      | Value |
| ----------- | ----------- |
| URL      | staging.domain.tld      |
| Database   | staging        |
| Password Protected | true |
| Required Reviewers | 1 |

## uat

This branch deploys to UAT for customer review and testing. This environment points to the production database.


| Item      | Value |
| ----------- | ----------- |
| URL      | uat.domain.tld      |
| Database   | production        |
| Password Protected | false |
| Required Reviewers | 1 |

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