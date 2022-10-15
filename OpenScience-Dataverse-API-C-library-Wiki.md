### Index
- Library compatibility 

  This is a C-based cross-platform library compatible with all operating systems. 
- Library installation and initialization
  - [How to Install the Dataverse library](https://github.com/aeonSolutions/OpenScience-Dataverse-API-C-library/wiki/How-to-Install-the-Dataverse-library)
  - [Initialize the Dataverse Class Library](https://github.com/aeonSolutions/OpenScience-Dataverse-API-C-library/wiki/Initialize-the-Dataverse-Class-Library)


- HTTP GET Requests
  - [Make a GET request to a Dataverse](https://github.com/aeonSolutions/OpenScience-Dataverse-API-C-library/wiki/Make-a-GET-request-to-a-Dataverse)


- HTTP POST Requests

<br>
<br>

## Library API Implementation Progress

API | Endpoint | URL | Implemented ?| Notes 
------|----------|-----|--------------|-------
Native|Dataverses | POST 'api/dataverses/$id' | Y| - 
| -   | -         | GET `api/dataverses/$id` | Y | -
| -   | -         | GET `api/dataverses/$id/contents` | N | -
| -   | -         | DELETE `api/dataverses/$id` | N | -
| -   | -         | POST `api/dataverses/$id/datasets` | N | -
| -   | -         | POST `api/dataverses/$identifier/actions/:publish` | N | -
Native|Datasets | GET `api/datasets/$id/versions` | N| -
| -   | -         | GET `/api/datasets/$id/locks` | Y | -
| -   | -         | DELETE `api/datasets/$id` | N | -
| -   | -         | POST `api/dataverses/$id` | N | -
| -   | -         | GET `PUT api/datasets/$id/versions/:draft?` | N | -
| -   | -         | POST `PUT api/datasets/$id/actions/:publish?type=$type` | N | -
Native|MetadataBlocks | GET `api/metadatablocks` | N| -
| -   | -         | GET ` api/metadatablocks/$identifier` | N| -
Search | - | GET `api/search` | N | -
Native | Upload file | POST `/api/datasets/:persistentId/add?persistentId=` | Y | Add a file to a dataset


<br />
<br />

### Official API guide
The Official API Guide can be found [here](https://guides.dataverse.org/en/latest/api/index.html).

[![](https://github.com/aeonSolutions/OpenScience-Dataverse-API-C-library/blob/main/dataverseProject.png)](http://dataverse.org)

______________________________________________________________________________________________________________________________
### License
2022 Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International

https://creativecommons.org/licenses/by-nc-sa/4.0/

______________________________________________________________________________________________________________________________

<br />
<br />

### Be supportive of my dedication and work towards technology and buy me a cup of coffee
Buy me a cup of coffee, a slice of pizza, or a book to help me study, eat and think of new functionalities to this library.

[<img src="https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png" data-canonical-src="https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png" height="70" />](https://www.buymeacoffee.com/migueltomas)

<br />
<br />
