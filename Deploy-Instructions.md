NOTE: The 1-click UI has diverged into two different versions so the traditional master, qa, develop branches are not being used.  The 2.X.X branches are for the version using Auth0 for authentication.  The 1.X.X branches are for the non-Auth0 authentication.  It is suggested that feature branches are used during development based on those production branches and then they can be merged in for the release.


Note, for 211Ride, we are currently deploying from the `211Ride` branch since they are behind the other clients.

## For QA or DEV

Instructions correspond to deploy/CLIENTNAME/CLIENTNAME-ENV.sh script.

1. **Configure AWS profile** if not done previously. See [devops](https://github.com/camsys/oneclick-devops/tree/master/CLIENTNAME) for AWS credentials.

`aws configure --profile ieuw`

2. **Navigate to your local repo**.

`cd oneclick-ionic-ui`

3. Checkout and update `develop` branch.

4. **Upload any translation key migration json files** to the target OCC server.  These files are found in `deploy/i18n-migrations`.  All files since the last deployment to your target should be uploaded.  They are uploaded on the admin console translations page.  Use the JSON import feature for 'EN' at the bottom of the page.  Once the new keys are imported, run the auto-translate function on the page for each of the new keys.  Check the migration file to get the name in order to find it easily.

5. **Update localization json files** from target OCC server database. Languages are client-specific. Navigate to the client's deploy folder at `deploy/CLIENTNAME` Run `./_locale-CLIENTNAME-ENV.sh`. Use the script for the environment to which you are deploying.

Here are some examples of the lines in that script for reference:
```
cd src/assets/i18n/
curl "http://occ-ieuw-qa.herokuapp.com/api/v1/translations/all?lang=en&format=json" -o en.json
curl "http://occ-ieuw-qa.herokuapp.com/api/v1/translations/all?lang=es&format=json" -o es.json
curl "http://occ-ieuw-qa.herokuapp.com/api/v1/translations/all?lang=pt&format=json" -o pt.json
curl "http://occ-ieuw-qa.herokuapp.com/api/v1/translations/all?lang=vi&format=json" -o vi.json
curl "http://occ-ieuw-qa.herokuapp.com/api/v1/translations/all?lang=ht&format=json" -o ht.json
curl "http://occ-ieuw-qa.herokuapp.com/api/v1/translations/all?lang=zh&format=json" -o zh.json
curl "http://occ-ieuw-qa.herokuapp.com/api/v1/translations/all?lang=fa&format=json" -o fa.json
cd ../../..
```

6. Update version number in oneclick-ionic-ui/deploy/version.ts on the release branch and commit.

6. Navigate to the client's deploy folder (all clients can be found at the oneclick-ui-devops repo) at `deploy/CLIENTNAME` and then **run the qa or dev deploy** script:

`./CLIENTNAME-ENV.sh`

This script will **automatically** deploy to S3 as described here:

DO NOT RUN (included in script) `aws s3 sync ../../www/ s3://ui-ieuw-qa --acl public-read --cache-control no-cache --profile ieuw`

7. Clear CloudFront on AWS.

* Click on CloudFront service (can access via the Services menu)
* Click on ID for the correct qa domain.  If CloudFront does not list one, then you are finished as CloudFront is not used for this deployment.
* Click on Invalidations tab
* Click on Create invalidation button
* Type: **/*** in the object path box and then click on Create invalidation.
* Wait for the invalidation to complete or you may inadvertently cancel it.

8. Navigate to qa or dev site (for 211Ride, [site](http://ui-ieuw-qa.s3-us-west-1.amazonaws.com/index.html#/home)) and smoke test.

* Plan a trip.
* Check that back-end API calls are being made in Network tab.

## For Production

Instructions correspond to deploy/CLIENTNAME/CLIENTNAME-prod.sh script.

1. **Configure AWS profile** if not done previously. See [devops](https://github.com/camsys/oneclick-devops/tree/master/CLIENTNAME) for AWS credentials.

`aws configure --profile ieuw`

2. **Navigate to your local repo**.

`cd oneclick-ionic-ui`

3. Checkout and update the `release/X.X.X` branch you are deploying.

4. Upload any translation key migration json files to the target OCC server.  These files are found in `deploy/i18n-migrations`.  All files since the last deployment to your target should be uploaded.  They are uploaded on the admin console translations page.  Use the JSON import feature for 'EN' at the bottom of the page.  Once the new keys are imported, run the auto-translate function on the page for each of the new keys.  Check the migration file to get the name in order to find it easily.

5. **Update localization json files** from Production database. Languages are client-specific. Navigate to the client's deploy folder at `deploy/CLIENTNAME` Run `./_locale-CLIENTNAME-prod.sh`

6. Merge `release/X.X.X` branch into `master` branch

7. Tag `master` branch with the X.X.X release number.  The best way to do this is to create a new release on GitHub and then create a new master branch tag as part of that.  You can enter release notes there as well.

8. Merge `master` back into `develop` (this step will not be necessary if no commits were made directly to the release branch)

8. Navigate to the client's deploy folder (for example `deploy/211ride`) and then **run the prod deploy** script:

`./211ride-prod.sh`

This script will **automatically** deploy to S3 as described here:

DO NOT RUN (included in script) `aws s3 cp --recursive ../../www/ s3://www.211ride.org --acl public-read --cache-control no-cache --profile ieuw`


9. Clear CloudFront on AWS.

* Click on CloudFront service (can access via the Services menu)
* Click on ID for the correct production domain.  If CloudFront does not list one, then you are finished as CloudFront is not used for this client.
* Click on Invalidations tab
* Click on Create invalidation button
* Type: **/*** in the object path box and then click on Create invalidation.
* Wait for the invalidation to complete or you may inadvertently cancel it.

10. Navigate to production site (for 211Ride, [site](http://www.211ride.org/#/home)) and smoke test.