                                            Requirements Documentation
A)	Functional requirements
1. Introduction
•	Purpose: To automate the train ticketing process, reducing manual errors.
•	Scope: User authentication, search, booking (including Tatkal), cancellation, and admin reporting. 
2. User Characteristics & Constraints
•	Users: Passengers (search/book), Admins (manage trains/schedules).
•	Operating Environment: Web browser (Chrome/Firefox) with internet connectivity.
•	Constraints: High security for payments, real-time data accuracy. 
3. Functional Requirements
•	User Registration/Login: Secure access for booking and viewing history.
•	Train Search: Find trains by source, destination, and date.
•	Seat Availability & Selection: Real-time view of seat availability across classes (1AC, 2AC, SL).
•	Ticket Booking: Enter passenger details, calculate fares, and process payments.
•	PNR Generation: Automatic generation of a unique Passenger Name Record (PNR) upon successful payment.
•	Cancellation & Refund: Ability to cancel tickets via PNR, with partial or full refunds. 
4. System Features
•	Waitlist Management: Handling of WL (Waitlist) and RAC (Reservation Against Cancellation) status.
•	Report Generation: Admins can generate reports on daily bookings and cancellations.
•	Database Management: Maintenance of train schedules, routes, and passenger records. 
5. Non-Functional Requirements
•	Performance: Fast response time, ideally under 1 second for local and 3 seconds for network transactions.
•	Availability: 24/7 system accessibility

