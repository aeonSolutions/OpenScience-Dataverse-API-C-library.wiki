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

<br>
<br>

## Library API Implementation Progress

<br>

API | Endpoint | URL | Implemented ?| Notes 
------|----------|-----|--------------|-------
Native|Dataverses | POST 'api/dataverses/$id' | Y| - 
| -   | -         | GET `api/dataverses/$id` | Y | ✓ Wiki
| -   | -         | GET `api/dataverses/$id/contents` | Y | ✓ Wiki
| -   | -         | DELETE `api/dataverses/$id` | N | -
| -   | -         | POST `api/dataverses/$id/datasets` | N | -
| -   | -         | POST `api/dataverses/$identifier/actions/:publish` | N | -
Native|Datasets | GET `api/datasets/$id/versions` | Y| ✓ Wiki
| -   | -         | GET `/api/datasets/$id/locks` | Y | ✓ Wiki
| -   | -         | DELETE `api/datasets/$id` | N | -
| -   | -         | POST `api/dataverses/$id` | N | -
| -   | -         | GET `PUT api/datasets/$id/versions/:draft?` | Y | ✓ Wiki
| -   | -         | POST `PUT api/datasets/$id/actions/:publish?type=$type` | N | -
Native|MetadataBlocks | GET `api/metadatablocks` | Y| ✓ Wiki
| -   | -         | GET ` api/metadatablocks/$identifier` | Y| ✓ Wiki
Search | - | GET `api/search` | N | -
Native | Upload file | POST `/api/datasets/:persistentId/add?persistentId=` | Y | Add a file to a dataset


<br />

