# Entity-Relationship Diagram (aka ER/ERA diagram)

This page depicts the ER diagram for the solution's database. It seems the old database broke some normal forms in its quest to be unnecessary complicated. The main focus on creating the new database's ER diagram is to make it dumb simple.

## Old (obsolete) diagram, leftover from the PHP days
![slika](https://github.com/foivz/pop-app-backend/assets/11699688/fd08fbf7-9406-450e-9d7c-288c3629cf16)

## New diagram, V1
![er_model_v1](https://github.com/foivz/pop-app-backend/assets/11699688/c5e9c033-bad6-4184-ba44-5327ae9a4a1b)

Please note two things:
- All IDs are INTs. It would be look a lot nicer to use UUIDs, but sequential integer autoincremented IDs are going to make setting up all things much faster and comfortable.
- All prices are INTs. That is to escape the precision error present in the previous application when dealing with these integer values. Double's shouldn't cause any trouble, but using integers is just 100% safe. Cents are the last two digits and the rest is euros/pop-app currency. So, a value stored as 1234 becomes 12.34 on the backend.