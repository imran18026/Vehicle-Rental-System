# Vehicle Rental System - SQL Queries

## Overview

This project demonstrates fundamental SQL query concepts using a Vehicle Rental System database. The database manages users, vehicles, and bookings for a rental service.

## SQL Queries

<!-- ### Query 1: JOIN -->
**Requirement:** Retrieve booking information along with Customer name and Vehicle name.

**Concepts Used:** INNER JOIN

This query joins three tables (Bookings, Users, Vehicles) to display comprehensive booking information including the customer's name and the vehicle they booked.

<!-- ### Query 2: EXISTS -->
**Requirement:** Find all vehicles that have never been booked.

**Concepts Used:** NOT EXISTS, Subquery

This query uses NOT EXISTS to find vehicles that don't have any corresponding entries in the Bookings table, effectively identifying vehicles that have never been rented.

<!-- ### Query 3: WHERE -->
**Requirement:** Retrieve all available vehicles of a specific type (cars).

**Concepts Used:** SELECT, WHERE, AND

This query filters vehicles based on multiple conditions - checking both the availability status and the vehicle type.

<!-- ### Query 4: GROUP BY and HAVING -->
**Requirement:** Find the total number of bookings for each vehicle and display only those vehicles that have more than 2 bookings.

**Concepts Used:** GROUP BY, HAVING, COUNT, INNER JOIN

This query aggregates booking data by vehicle, counts the total bookings, and filters to show only vehicles with more than 2 bookings.

## How to Run

1. Create the database and tables using your preferred SQL database system
2. Insert the sample data
3. Execute the queries from `queries.sql`
