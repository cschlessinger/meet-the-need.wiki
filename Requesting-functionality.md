1. There will be a "Request" button on each project
2. When a developer clicks it, a new Request object gets created using the current_developer id
3. Customers can see all requests in a new tab and can accept or reject it
4. When a request gets accepted, the Project object gets updated with the developer id and all requests for the same project_id get destroyed
5. Developers have a tab of all their requests

Request model:
customer_id
developer_id
project_id