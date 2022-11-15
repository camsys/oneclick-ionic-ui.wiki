# Deploy Instructions
## For QA

Instructions correspond to deploy/qa.sh script.

1. Navigate to your local repo.

`cd oneclick-ionic-ui`

2. Configure AWS profile if not done previously. See [devops](https://github.com/camsys/oneclick-devops/tree/master/ieuw) for AWS credentials.

`aws configure --profile ieuw`

3. Ensure app/environment.ts file is changed to environment.qa.ts. This contains the environment-specific configuration variables used by the application.

4. Update translations from QA database. Languages are client-specific. For 211Ride:

`cd src/assets/i18n/`
`curl "http://occ-ieuw-qa.herokuapp.com/api/v1/translations/all?lang=en&format=json" -o en.json`
`curl "http://occ-ieuw-qa.herokuapp.com/api/v1/translations/all?lang=es&format=json" -o es.json`
`curl "http://occ-ieuw-qa.herokuapp.com/api/v1/translations/all?lang=pt&format=json" -o pt.json`
`curl "http://occ-ieuw-qa.herokuapp.com/api/v1/translations/all?lang=vi&format=json" -o vi.json`
`curl "http://occ-ieuw-qa.herokuapp.com/api/v1/translations/all?lang=ht&format=json" -o ht.json`
`curl "http://occ-ieuw-qa.herokuapp.com/api/v1/translations/all?lang=zh&format=json" -o zh.json`
`curl "http://occ-ieuw-qa.herokuapp.com/api/v1/translations/all?lang=fa&format=json" -o fa.json`
`cd ../../..`

5. Build.

`ionic build`

6. Deploy to S3.

`aws s3 sync ./www/ s3://ui-ieuw-qa --acl public-read --profile ieuw`

7. Navigate to [site](http://ui-ieuw-qa.s3-us-west-1.amazonaws.com/index.html#/home) and smoke test.

* Plan a trip.
* Check that back-end API calls are being made in Network tab.

## For Production

Instructions correspond to deploy/prod.sh script.

Repeat earlier steps for QA.

3. Ensure app environment.ts file is changed to environment.prod.ts. This contains the environment-specific configuration variables used by the application.

4. Update translations from Production database. Languages are client-specific. For 211Ride:

`cd src/assets/i18n/`
`curl "http://occ-ieuw-prod.herokuapp.com/api/v1/translations/all?lang=en&format=json" -o en.json`
`curl "http://occ-ieuw-prod.herokuapp.com/api/v1/translations/all?lang=es&format=json" -o es.json`
`curl "http://occ-ieuw-prod.herokuapp.com/api/v1/translations/all?lang=pt&format=json" -o pt.json`
`curl "http://occ-ieuw-prod.herokuapp.com/api/v1/translations/all?lang=vi&format=json" -o vi.json`
`curl "http://occ-ieuw-prod.herokuapp.com/api/v1/translations/all?lang=ht&format=json" -o ht.json`
`curl "http://occ-ieuw-prod.herokuapp.com/api/v1/translations/all?lang=zh&format=json" -o zh.json`
`curl "http://occ-ieuw-prod.herokuapp.com/api/v1/translations/all?lang=fa&format=json" -o fa.json`
`cd ../../..`

5. Build.

`ionic build`

6. Deploy to S3.

`aws s3 sync ./www/ s3://www.211ride.org --acl public-read --profile ieuw`

7. Navigate to [site](http://www.211ride.org/#/home) and smoke test.