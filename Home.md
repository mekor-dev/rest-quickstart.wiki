# Hello (EN)
[Hello FR](#user-content-hello-fr)

Hi and welcome on this wiki!   
On this page, I will describe my folders structure and some important classes. If you want information about the different systems in this project, check the right column !

## mekor/rest/quickstart/configuration
This package contains every configuration related classes. Here are some:

 - `AppConfig`: Holds environment dependent properties (see [Here](https://github.com/mekor-dev/rest-quickstart/wiki/Application-configuration) )
 - `RestAPI`: Configure the root URI of the API. General JAX-RS configuration is done in this class.
 - **exception handlers**: They handle exceptions and return a JSON `APIError` instead of the default HTML page.
 - **request filters**: They do some process before or after executing every endpoint method (getting locale, adding default headers...)

## mekor/rest/quickstart/api
This package contains all the class defining the endpoints of the application.

It also contains some pretty useful utils classes:
 - `APIUtils`: contains some utility methods used in the API (return an error, create a response with pagination header...)
 - `CurrentRequest`: Holds useful information fetched by RequestFilters (authenticated user, used locale...)
 - `APIError`: An object that encapsulate exceptions to parse them in a nice looking JSON.

## mekor/rest/quickstart/exceptions
This package contains every exceptions that I created. There is often an exception handler associated with these exceptions.

## mekor/rest/quickstart/model
This package contains every entities, DTOs and their associated mappers. You can see [Mapstruct documentation](https://mapstruct.org/documentation/stable/reference/html/) to know how the mapping is done.

There is also some utils or mother classes:
 - `LocalizedString`: Allow to persist localized strings in DB. **Format**: {"fr": "Texte français", "en: "English text"}
 - `GenericEntity` and `SingleIDEntity`: Mother classes of every entities (holds creation date, update date...)
 - `GenericDTO` and `SingleIDDTO`: Mother classes of every DTOs.
 - `/mekor/rest/quickstart/model/mappers/utils`: Used to ease the mappers writing.

## /mekor/rest/quickstart/repositories
This package contains every repositories. They allow easy writing of DB management methods. I'm using the Deltaspike Data Module and QueryDSL.   
- [Deltaspike Data Module](https://deltaspike.apache.org/documentation/data.html) is the documentation.
- [QueryDSL](http://www.querydsl.com/static/querydsl/4.1.3/reference/html_single/)

The `GenericRepository` class holds some default behavior for every repositories.

## /mekor/rest/quickstart/services
This package contains every business related classes.

## /mekor/rest/quickstart/security
This package contains the authentication system and the security system. More information [Here](https://github.com/mekor-dev/rest-quickstart/wiki/Security)

## /mekor/rest/quickstart/utils
Some utility classes. Here are some:

 - `GsonUtils`: Class for easy JSON parsing
 - `GsonIgnore`: Annotation for ignoring a field when using GsonUtils
 - `LocaleUtils`: Class for parsing locale and storing supported locales and default locale.
 - `ApplicationPage`: Holds front-end application URIs (for Notification or email building for exemple)


# Hello (FR)
[Hello EN](#user-content-hello-en)


