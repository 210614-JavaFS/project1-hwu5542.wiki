Welcome to the project1-hwu5542 wiki!
All employees in the company can login and submit requests for reimbursement
view their past tickets and pending requests
Finance managers can log in and view all reimbursement requests and past history for all employees in the company
Finance managers are authorized to approve and deny requests for expense reimbursement.
Employees must select the type of reimbursement as: LODGING, TRAVEL, FOOD, or OTHER.

back-end system use JDBC to connect to an AWS RDS PostgreSQL database
Passwords encrypted in Java and securely stored in the database
have reasonable (~70%) test coverage of the service layer
implement Logback for appropriate logging

The middle tier use Servlet technology
middle tier follow proper layered architecture

The front-end view use HTML/JavaScript can call server-side components
Create a single page application.

deploy onto a Tomcat Server



Extend
Replace HTML/JavaScript with a React application.
Users can upload a document or image of their receipt when submitting reimbursements which can stored in the database and reviewed by a financial manager
Static files (webpages) shall be hosted on an S3 bucket.