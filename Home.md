### Index
- **Library compatibility** 

  This is a C-based cross-platform library compatible with all operating systems. 
- **Library installation and initialization**
  - [How to Install the Dataverse library](https://github.com/aeonSolutions/OpenScience-Dataverse-API-C-library/wiki/How-to-Install-the-Dataverse-library)
  - [Initialize the Dataverse Class Library](https://github.com/aeonSolutions/OpenScience-Dataverse-API-C-library/wiki/Initialize-the-Dataverse-Class-Library)


- **HTTP GET Requests**
  - [Make a GET request to a Dataverse](https://github.com/aeonSolutions/OpenScience-Dataverse-API-C-library/wiki/Make-a-GET-request-to-a-Dataverse)


- **HTTP POST Requests**
  - (soon: I start working on this again next month of June 2023)

<br>

There's an ongoing scientific project titled "[Validation of Experimental Data Origins: A Swarm of DAQ devices able to Deliver Unique Experimental Data using Blockchain-like Fingerprint ID to a Data Repository](https://github.com/aeonSolutions/openScience-Smart-DAQ-to-Upload-Live-Experimental-Data-to-a-Data-Repository)" that utilizes this library. Here's the [link for the documentation](https://github.com/aeonSolutions/openScience-Smart-DAQ-to-Upload-Live-Experimental-Data-to-a-Data-Repository/wiki). 

<br>
<br>

## Library API Implementation Progress

<br>

Wiki? | Endpoint | URL | Implemented?| Notes 
------|----------|-----|--------------|-------
| |Dataverses | POST 'api/dataverses/$id' | Y| - 
| ✓  | -         | GET `api/dataverses/$id` | Y | -
| ✓   | -         | GET `api/dataverses/$id/contents` | Y | -
| -   | -         | DELETE `api/dataverses/$id` | N | -
| -   | -         | POST `api/dataverses/$id/datasets` | N | -
| -   | -         | POST `api/dataverses/$identifier/actions/:publish` | N | -
| |Datasets | GET `api/datasets/$id/versions` | Y| - 
| ✓   | -         | GET `/api/datasets/$id/locks` | Y | -
| -   | -         | DELETE `api/datasets/$id` | N | -
| -   | -         | POST `api/dataverses/$id` | N | -
| ✓   | -         | GET `PUT api/datasets/$id/versions/:draft?` | Y | -
| -   | -         | POST `PUT api/datasets/$id/actions/:publish?type=$type` | N | -
| |MetadataBlocks | GET `api/metadatablocks` | Y| -
| ✓   | -         | GET ` api/metadatablocks/$identifier` | Y| -
| | Upload file | POST `/api/datasets/:persistentId/add?persistentId=` | Y | Add a file to a dataset


<br />
<br />

