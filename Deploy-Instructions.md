# Deploy Instructions
## For QA

Instructions correspond to deploy/CLIENTNAME/CLIENTNAME-qa.sh script.

1. **Navigate to your local repo**.

`cd oneclick-ionic-ui`

2. **Configure AWS profile** if not done previously. See [devops](https://github.com/camsys/oneclick-devops/tree/master/ieuw) for AWS credentials.

`aws configure --profile ieuw`

3. Update version in the deploy/version.ts file.

4. **TODO:** _add instructions about committing the version.ts change to git and also merging to qa branch._

5. **Update translations** from QA database. Languages are client-specific. For 211Ride:

```
cd deploy/211ride/assets/i18n/
curl "http://occ-ieuw-qa.herokuapp.com/api/v1/translations/all?lang=en&format=json" -o en.json
curl "http://occ-ieuw-qa.herokuapp.com/api/v1/translations/all?lang=es&format=json" -o es.json
curl "http://occ-ieuw-qa.herokuapp.com/api/v1/translations/all?lang=pt&format=json" -o pt.json
curl "http://occ-ieuw-qa.herokuapp.com/api/v1/translations/all?lang=vi&format=json" -o vi.json
curl "http://occ-ieuw-qa.herokuapp.com/api/v1/translations/all?lang=ht&format=json" -o ht.json
curl "http://occ-ieuw-qa.herokuapp.com/api/v1/translations/all?lang=zh&format=json" -o zh.json
curl "http://occ-ieuw-qa.herokuapp.com/api/v1/translations/all?lang=fa&format=json" -o fa.json
cd ../../..
``` 

6. Navigate to the client's deploy folder (for example `deploy/211ride`) and then **run the qa deploy** script:

`./211ride-qa.sh`

This script will **automatically** deploy to S3 as described here:

DO NOT RUN (included in script) `aws s3 sync ../../www/ s3://ui-ieuw-qa --acl public-read --profile ieuw`

7. Navigate to qa site (for 211Ride, [site](http://ui-ieuw-qa.s3-us-west-1.amazonaws.com/index.html#/home)) and smoke test.

* Plan a trip.
* Check that back-end API calls are being made in Network tab.

## For Production

**TODO** _Need to add better instructions about getting code from correct git branch. Probably need to improve translations steps as well_

Instructions correspond to deploy/CLIENTNAME/CLIENTNAME-prod.sh script.

Repeat earlier steps for QA.

3. **Update translations** from Production database. Languages are client-specific. For 211Ride:

```
cd src/assets/i18n/
curl "http://occ-ieuw-prod.herokuapp.com/api/v1/translations/all?lang=en&format=json" -o en.json
curl "http://occ-ieuw-prod.herokuapp.com/api/v1/translations/all?lang=es&format=json" -o es.json
curl "http://occ-ieuw-prod.herokuapp.com/api/v1/translations/all?lang=pt&format=json" -o pt.json
curl "http://occ-ieuw-prod.herokuapp.com/api/v1/translations/all?lang=vi&format=json" -o vi.json
curl "http://occ-ieuw-prod.herokuapp.com/api/v1/translations/all?lang=ht&format=json" -o ht.json
curl "http://occ-ieuw-prod.herokuapp.com/api/v1/translations/all?lang=zh&format=json" -o zh.json
curl "http://occ-ieuw-prod.herokuapp.com/api/v1/translations/all?lang=fa&format=json" -o fa.json
cd ../../..
```

4. Navigate to the client's deploy folder (for example `deploy/211ride`) and then **run the prod deploy** script:

`./211ride-prod.sh`

This script will **automatically** deploy to S3 as described here:

DO NOT RUN (included in script) `aws s3 sync ../../www/ s3://www.211ride.org --acl public-read --profile ieuw`

7. Navigate to production site (for 211Ride, [site](http://www.211ride.org/#/home)) and smoke test.