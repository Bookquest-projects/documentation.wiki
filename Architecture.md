# Architecture

The project architecture is based on a layered structure that combines a dynamic front-end, a robust back-end, and a database. This approach allows for a clear separation of responsibilities, facilitating maintenance, scalability, and integration of new features. The front-end, built with React, manages the user interface and interactions, while the back-end, developed in Python, handles the business logic and API requests. The database stores information about users, books, and the relationships between these entities.

![BookQuest_Architecture](https://github.com/Bookquest-projects/documentation/blob/main/img/BookQuest_Architecture_v1.0.png)

# Technologies

It is important to note that the technologies chosen may evolve as the project progresses. For this reason, the versions used will also be specified in this document, in order to maintain a consistent environment between contributors.

## Front-end

Stack

- [React v18.3.1](https://react.dev/
- [Vite 5.2.0](https://vitejs.dev/)
- [NextUI v2.4.6](https://nextui.org/)
- [Tailwind v3.4.3](https://tailwindcss.com/)

Testing

- [vitest v2.0.5](https://vitest.dev/)

Deployment

- To be determined



## Back-end

Stack

- [Flask v3.0.3](https://flask.palletsprojects.com/en/3.0.x/)

Testing

- To be determined

Deployment

- To be determined



## Database

Stack

- To be determined

More information about the database and its implementation can be found in the dedicated section, [Data model](https://github.com/Bookquest-projects/documentation/wiki/Data-model)



## External integrations

The project uses the Google Books API to automatically retrieve book information via the ISBN, reducing the amount of manual input required by users. 

For image-based ISBN scanning, an Optical Character Recognition (OCR) library, is integrated to extract ISBNs from images downloaded by users.