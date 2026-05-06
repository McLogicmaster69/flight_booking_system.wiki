# Draft versions

### V1
The first database diagram.

<img width="1004" height="501" alt="image" src="https://github.com/user-attachments/assets/2f83cdf8-b186-4843-b289-5c3f0665ec64" />

***

### V2
Added routes that a flight can take.

<img width="893" height="638" alt="image" src="https://github.com/user-attachments/assets/94e0e92f-7151-4955-a8fb-dc0e84cf5431" />

***

### V3
Added two types of booker: user and guest.

<img width="1055" height="723" alt="image" src="https://github.com/user-attachments/assets/f782d9f9-59fd-4135-80aa-117d6dbf57e8" />

***

# Production databases

### V4
This was the database design we started coding based on. Greatly expanded information included in the database to include a lot of details related to the flights and seats. Flight information includes the planes, plane models and manufacturers. Seat information includes a dedicated table for seats as well as relevant tables for storing seats that have been bought and not been bought, as well as class types for the seats. Also added staff and admins to the database, as well as a way to store staff that are assigned to a flight and their position, such as pilot or attendant. Also created a table for login info to reduce redundancy in table design as user, staff and admin all share the feature of logging in.

<img width="1334" height="465" alt="image" src="https://github.com/user-attachments/assets/e2655ca3-1324-42ca-9164-c7efef0595e8" />

***

### V5
Introduced ticket types

<img width="1376" height="677" alt="image" src="https://github.com/user-attachments/assets/1a67a0b4-ccbe-4579-9465-21d763a9d29f" />

***

### V6
Added the payment table to the database. This would hold information about user's payment methods. Research was done to find out how real websites store card information, such as using tokens.

<img width="1356" height="677" alt="image" src="https://github.com/user-attachments/assets/d63a564b-eec9-480f-be4f-1877c53eef87" />

***

### V7
Changed how the bookings table works so that instead of a booked seat referring to a booking, a booking can instead be used to refer to multiple booked seats.

<img width="1246" height="607" alt="image" src="https://github.com/user-attachments/assets/7f50af5f-d54a-4ccf-93f6-f039107493e3" />

***

### V8
Made slight changes to the payment table.

<img width="1220" height="594" alt="image" src="https://github.com/user-attachments/assets/9038e9fd-4246-4a26-87cc-e85cfda5cd37" />

***

### V9
Made more changes to the payment table

<img width="1217" height="595" alt="image" src="https://github.com/user-attachments/assets/fccba0ae-d8e4-42dd-92ed-d5d09beb19ec" />

***

### V10
Added timezones to countries

<img width="1209" height="588" alt="image" src="https://github.com/user-attachments/assets/0ea3b408-441a-4f8a-a91d-8698f73d4439" />

***

### V11
Added loyalty points to users

<img width="1252" height="609" alt="image" src="https://github.com/user-attachments/assets/27f87d24-796b-4fc9-892d-1309e89a6839" />

***

### V12
Added a sessions table that would be used to track sessions of users when they sign in. A session would have a token that the user would use to access their current session. Additionally, a cart items table was added to store a user's current items

<img width="1229" height="703" alt="image" src="https://github.com/user-attachments/assets/e7549bd3-f2df-4566-8d46-b857299de8e3" />

***

### V13
Separated timezones into a different table as many countries share the same timezone, each with the same offset from UTC

<img width="1217" height="721" alt="image" src="https://github.com/user-attachments/assets/79b71815-c4dd-4dd5-acd8-7e2e81ffb384" />

***

### V14
Added tables for a user to be able to search for flights and for the website to remember what they searched between pages and to store relevant information about the flight.

<img width="1060" height="735" alt="image" src="https://github.com/user-attachments/assets/c01cf394-7fee-4643-a59a-ed92e75e2f57" />

***

### V15
Added a table to store 2FA data. Furthermore, expanded the tables required for the cart and also added a table used to define how many of each type of seat is in a plane model. Also added table to store seats being processed.

<img width="1111" height="740" alt="image" src="https://github.com/user-attachments/assets/9cca23f3-d077-4185-addf-47cb1bbc7f94" />

***

### V16
Moved the plane to belong to a flight instead of a route it takes as a flight taking a route might use a different plane each time. Also changed the structure of how plane seats are stored to make it easier to define them.

<img width="1159" height="781" alt="image" src="https://github.com/user-attachments/assets/29cb14bd-1a85-4999-9c79-caf25c532d81" />

***

### V17
Added schedules to the database to store frequent flights. Expanded information about staff and also added sessions for both staff and admins. Plane models also now store the staff requirements for them.

<img width="1422" height="945" alt="image" src="https://github.com/user-attachments/assets/08e06cc9-78fc-40e7-9404-d76b352c369e" />

***

### V18
Removed unused tables. Cart was being handled externally. Available seats were redundant as if they were not in booked or processing, then they are available.

<img width="1693" height="949" alt="image" src="https://github.com/user-attachments/assets/4c4ab9d6-6792-4780-9180-5f0ac8a44ae6" />

***

### V19
Added registration for planes

<img width="1713" height="908" alt="image" src="https://github.com/user-attachments/assets/26f64e6a-3db8-4bf9-a4b8-d23641cfcfb1" />

***

### V20
Added a search token for staff flight assignments

<img width="1542" height="782" alt="image" src="https://github.com/user-attachments/assets/ea09231b-dc65-4637-857f-336b58354008" />
