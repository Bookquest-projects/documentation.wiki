The project architecture is based on a layered structure that combines a dynamic front-end, a robust back-end, and a database. This approach allows for a clear separation of responsibilities, facilitating maintenance, scalability, and integration of new features. The front-end, built with React, manages the user interface and interactions, while the back-end, developed in Python, handles the business logic and API requests. The database stores information about users, books, and the relationships between these entities.

![BookQuest_Architecture](https://github.com/Bookquest-projects/documentation/blob/main/img/BookQuest_Architecture_V1.1.png)

# Technologies

It is important to note that the technologies chosen may evolve as the project progresses. For this reason, the versions used will also be specified in this document, in order to maintain a consistent environment between contributors.

## Front-end

Stack

- [React v18.3.1](https://react.dev/)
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
- [Opencv-python-headless v4.10.0.84](https://pypi.org/project/opencv-python-headless/)
- [Pyzbar v0.1.8](https://pypi.org/project/pyzbar/)
- [Requests v2.32.3](https://pypi.org/project/requests/)
- [Flake8 v7.1.1](https://pypi.org/project/flake8/)
- [Flask-Cors v4.0.1](https://pypi.org/project/Flask-Cors/)
- [Numpy >= v1.23.5](https://pypi.org/project/numpy/)
- [Torch v2.4.0](https://pypi.org/project/torch/)
- [Torchvision v0.19.0](https://pypi.org/project/torchvision/)
- [Easyocr v1.7.1](https://pypi.org/project/easyocr/)
- [Flask-JWT-Extended v4.6.0](https://pypi.org/project/Flask-JWT-Extended/)
- [Python-Dotenv v1.0.1](https://pypi.org/project/python-dotenv/)
- [Mysqlclient v2.2.4](https://pypi.org/project/mysqlclient/)
- [Argon2-Cffi v23.1.0](https://pypi.org/project/argon2-cffi/)
- [SQLAlchemy ~= v2.0.7](https://pypi.org/project/SQLAlchemy/)
- [Sqlalchemy-Pytds v1.0.1](https://pypi.org/project/sqlalchemy-pytds/)
- [Werkzeug ~= v3.0.4](https://pypi.org/project/Werkzeug/)
- [Scikit-Learn v1.5.1](https://pypi.org/project/scikit-learn/)
- [Pandas v2.2.2](https://pypi.org/project/pandas/)
- [Langid v1.1.6](https://pypi.org/project/langid/)

Testing

- [pytest v8.3.2](https://pypi.org/project/pytest/)

Deployment

- To be determined



## Database

Stack

- [MSSQL](https://www.microsoft.com/en-us/sql-server/)

Motivation

We chose Microsoft SQL Server (MSSQL) as our database management system due to its robustness, performance, and compatibility with enterprise environments. MSSQL offers advanced transaction management and security features, making it a solid choice for our project’s needs.

Deployment

The database is deployed via Google Cloud SQL, a Platform as a Service (PaaS) solution that greatly simplifies the process of configuring and managing database instances. This cloud deployment approach allows us to leverage Google Cloud Platform’s (GCP) scalable and secure infrastructure while reducing maintenance overhead.

Database interaction

We use SQLAlchemy as the Object-Relational Mapping (ORM) tool to interact with the database. SQLAlchemy allows us to abstract SQL operations while maintaining maximum flexibility for executing complex queries. This abstraction layer also enhances code portability, ensuring that database changes are consistently reflected across the application.

Data model

More information about the database and its implementation can be found in the dedicated section, [Data model](https://github.com/Bookquest-projects/documentation/wiki/Data-model)



## External integrations

The project uses the Google Books API to automatically retrieve book information via the ISBN, reducing the amount of manual input required by users. 

For image-based ISBN scanning, an Optical Character Recognition (OCR) library, is integrated to extract ISBNs from images downloaded by users.