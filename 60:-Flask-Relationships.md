# Enhancing Flask Application with Post Ability

In the previous tutorial, we fortified our Flask application with Flask-Login for user authentication and Flask-Bcrypt for secure password hashing. Now, let's take it a step further by adding the ability for users to create posts. Additionally, we'll delve a bit into Flask relationships to understand how to structure our database.

## Understanding Flask Relationships

In Flask, when you're dealing with relational databases using SQLAlchemy, you'll often come across the concept of relationships between different models. Relationships define how different tables are related to each other. There are primarily three types of relationships:

One-to-Many: A single record in one table is related to multiple records in another table.
Many-to-One: Multiple records in one table are related to a single record in another table.
Many-to-Many: Many records in one table are related to many records in another table.
These relationships are established using foreign keys. In SQLAlchemy, you can define relationships using relationship function.