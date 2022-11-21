### Index
- **Library compatibility** 

  This is a C-based cross-platform library compatible with all operating systems. 
- **Library installation and initialization**
  - [How to Install the Dataverse library](https://github.com/aeonSolutions/OpenScience-Dataverse-API-C-library/wiki/How-to-Install-the-Dataverse-library)
  - [Initialize the Dataverse Class Library](https://github.com/aeonSolutions/OpenScience-Dataverse-API-C-library/wiki/Initialize-the-Dataverse-Class-Library)


- **HTTP GET Requests**
  - [Make a GET request to a Dataverse](https://github.com/aeonSolutions/OpenScience-Dataverse-API-C-library/wiki/Make-a-GET-request-to-a-Dataverse)


- **HTTP POST Requests**
  - (soon...)

- **Oversampling-&-Decimation**
  - [Short resume](https://github.com/aeonSolutions/OpenScience-Dataverse-API-C-library/wiki/Oversampling-&-Decimation)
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

