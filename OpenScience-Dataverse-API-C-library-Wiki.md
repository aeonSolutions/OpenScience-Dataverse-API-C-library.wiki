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

[![](https://github.com/aeonSolutions/OpenScience-Dataverse-API-C-library/blob/main/dataverseProject.png)](http://dataverse.org)

### Official API guide
The Official API Guide can be found [here](https://guides.dataverse.org/en/latest/api/index.html). The Dataverse Software APIs allow users to accomplish many tasks such as…
- creating datasets
- uploading files
- publishing datasets
- and much, much more

… all without using the Dataverse installation’s web interface. APIs open the door for integrations between the Dataverse Software and other software. For a list, see the [Integrations](https://guides.dataverse.org/en/latest/admin/integrations.html) section of the Admin Guide.

Contents:
- [What is an API?](https://guides.dataverse.org/en/latest/api/intro.html#what-is-an-api)
- [Types of Dataverse Software API Users](https://guides.dataverse.org/en/latest/api/intro.html#types-of-dataverse-software-api-users)
- [API Users Within a Single Dataverse Installation](https://guides.dataverse.org/en/latest/api/intro.html#api-users-within-a-single-dataverse-installation)
  - [Users of Integrations and Apps](https://guides.dataverse.org/en/latest/api/intro.html#users-of-integrations-and-apps)
  - [Power Users](https://guides.dataverse.org/en/latest/api/intro.html#power-users)
  - [Support Teams and Superusers](https://guides.dataverse.org/en/latest/api/intro.html#support-teams-and-superusers)
  - [Sysadmins](https://guides.dataverse.org/en/latest/api/intro.html#sysadmins)
  - [In House Developers](https://guides.dataverse.org/en/latest/api/intro.html#in-house-developers)
- [API Users Across the Dataverse Project](https://guides.dataverse.org/en/latest/api/intro.html#api-users-across-the-dataverse-project)
  - [Developers of Integrations, External Tools, and Apps](https://guides.dataverse.org/en/latest/api/intro.html#developers-of-integrations-external-tools-and-apps)
  - [Developers of Dataverse Software API Client Libraries](https://guides.dataverse.org/en/latest/api/intro.html#developers-of-dataverse-software-api-client-libraries)
  - [Developers of The Dataverse Software Itself](https://guides.dataverse.org/en/latest/api/intro.html#developers-of-the-dataverse-software-itself)
- [How This Guide is Organized](https://guides.dataverse.org/en/latest/api/intro.html#how-this-guide-is-organized)
  - [Getting Started](https://guides.dataverse.org/en/latest/api/intro.html#getting-started)
  - [API Tokens and Authentication](https://guides.dataverse.org/en/latest/api/intro.html#api-tokens-and-authentication)
  - [Lists of Dataverse APIs](https://guides.dataverse.org/en/latest/api/intro.html#lists-of-dataverse-apis)
  - [Client Libraries](https://guides.dataverse.org/en/latest/api/intro.html#client-libraries)
  - [Examples](https://guides.dataverse.org/en/latest/api/intro.html#examples)
  - [Frequently Asked Questions](https://guides.dataverse.org/en/latest/api/intro.html#frequently-asked-questions)
  - [Getting Help](https://guides.dataverse.org/en/latest/api/intro.html#getting-help)

<br />
<br />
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
