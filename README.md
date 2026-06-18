# Swift-Payment-Tracker-Database
A relational database system designed to simulate, track international SWIFT wire transfers using MT103 message standards. This project models core banking workflows including sender/receiver banks, customer accounts, transaction statu, and audit trails.Built with MySQL, it demonstrates foreign keys,joins, and real-world financial data structures.
CREATE DATABASE swift_payments;
USE swift_payments;

-- Banks involved in SWIFT network
CREATE TABLE banks (
    bank_id INT PRIMARY KEY AUTO_INCREMENT,
    swift_code CHAR(11) NOT NULL UNIQUE, -- e.g., SBININBBXXX
    bank_name VARCHAR(100) NOT NULL,
    country VARCHAR(50),
    city VARCHAR(50)
);

-- Customers sending/receiving money
CREATE TABLE customers (
    customer_id INT PRIMARY KEY AUTO_INCREMENT,
    account_number VARCHAR(34) NOT NULL, -- IBAN format
    customer_name VARCHAR(100) NOT NULL,
    bank_id INT,
    FOREIGN KEY (bank_id) REFERENCES banks(bank_id)
);

-- SWIFT MT103 payment messages
CREATE TABLE swift_transactions (
    txn_id INT PRIMARY KEY AUTO_INCREMENT,
    message_id VARCHAR(35) UNIQUE NOT NULL, -- UETR
    sender_bank_id INT,
    receiver_bank_id INT,
    sender_customer_id INT,
    receiver_customer_id INT,
    amount DECIMAL(15,2) NOT NULL,
    currency CHAR(3) NOT NULL, -- ISO 4217: USD, EUR, INR
    value_date DATE NOT NULL,
    status ENUM('pending','processing','completed','rejected','returned') DEFAULT 'pending',
    mt103_reference VARCHAR(16),
    purpose_code VARCHAR(4), -- e.g., CORT, INTC
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (sender_bank_id) REFERENCES banks(bank_id),
    FOREIGN KEY (receiver_bank_id) REFERENCES banks(bank_id),
    FOREIGN KEY (sender_customer_id) REFERENCES customers(customer_id),
    FOREIGN KEY (receiver_customer_id) REFERENCES customers(customer_id)
);

-- Audit trail for status changes
CREATE TABLE txn_status_log (
    log_id INT PRIMARY KEY AUTO_INCREMENT,
    txn_id INT,
    old_status VARCHAR(20),
    new_status VARCHAR(20),
    changed_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    remarks TEXT,
    FOREIGN KEY (txn_id) REFERENCES swift_transactions(txn_id)
);
