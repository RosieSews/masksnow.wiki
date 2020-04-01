## Problem Statement

Right now, our volunteer process is clunky.  We have broken our volunteer effort up geographically by state, however we are quickly outgrowing that and have started splitting up into regions.  And I suspect we will end up further dividing as the effort grows.

Our current volunteer onboarding form is hosted by Airtable, and links to the Location table in airtable.  This puts the onus on the user to correctly find and choose an accurate location.

## Proposed Solution

I would like us to build our own form that abstracts this away.  We would ask the user for their zip code when signing up, and then we would make an API call to the Locations table in airtable to look up the most accurate region based on the zip code.  To avoid having to populate every location entry with every zip code (and manage that going forward), if a location record is not returned for the provided zip code, we map them to their state.

Upon submit, we use the airtable API to create the new record.

## Technical Considerations

The airtable API requires an api key that requires a user be given access to the airtable instance.  That means we will need to create our own netlify lambda function to proxy requests to airtable and store an API key server-side.  We will also need to store the airtable api key in an environment variable to avoid storing the API key in the publicly available repo.

## Extra Information

I have purchased an up-to-date zip code dataset in CSV and SQL formats.
