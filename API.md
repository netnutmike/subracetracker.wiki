## Overview

There are 2 parts to the API.  The first part is retrieving data from the database in a JSON format.  That is done by calling data/getjson.php with some parameters.

The second part requires authorization and will actually make changes in the form of updates, deletes, inserts, etc.

Below we will describe each of the 2 methods.  Both methods use POST so the data can be protected by using SSL.

****NOTE**** 

__This API is written to be on a private network with no internet access.  There is very very basic authentication and no authorization built into this API.  There is also no SQL injection protection, role based access, cross site scripting protection, etc.  It is the most basic of APIs.  These features can be added later if they are needed.__

## Getting Data Out

As mentioned above, there is no authentication for pulling data.  The data is delivered in a JSON format.  You access the data by calling /data/getjson.php and providing the dataset you are want to pull by adding ?dataset=<dsname>.  Most datasets have additional parameters that can be provided to pull specific data or sort the data differently than the default.

Below is the list of current datasets with links to more information about each dataset.

[[participants dataset]]

[[participantActivity]]

[[runs]]

[[stats]]

[[teams dataset]]